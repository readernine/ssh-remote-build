---
name: ssh-remote-build
description: Use when developing on a local machine and repeatedly deploying C/C++ code to a remote x86 embedded target over SSH, building there with make, restarting a systemd service, and smoke-testing via HTTP. Trigger words - 远程编译, ssh 部署, scp make, 工控机部署, systemd restart, 头文件 make clean, 冒烟验证, deploy.sh, 结构体错位.
---

# SSH 远程编译部署调试

## 适用场景

- 开发机改代码，目标机（x86 小主机/工控机）上原地 `make`，无交叉编译
- 目标机跑 systemd 服务，通过本地 HTTP 暴露 `/api/state` 之类的状态接口
- 需要反复"改→传→编译→重启→验证"的循环

## 标准闭环（五步）

```bash
# 0. 参数化，别写死
HOST="${1:-${TARGET_HOST}}"
USER="${TARGET_USER:-user}"
DEST="${TARGET_DEST:-/home/$USER/app}"

# 1. 上传：tar 流式传输，过滤本地产物
tar --exclude='*.o' --exclude='app' --exclude='tests/test_*' \
    -cf - src web Makefile app.conf | \
    ssh "$USER@$HOST" "mkdir -p '$DEST' && tar -xf - -C '$DEST'"

# 2. 远程原生编译（先 clean）
ssh "$USER@$HOST" "cd '$DEST' && make clean >/dev/null 2>&1; make"

# 3. 重启服务（sudo 从 stdin 读口令，口令走环境变量，不写进脚本）
ssh "$USER@$HOST" "printf '%s\n' '$SUDO_PW' | sudo -S systemctl restart <service>"

# 4. 冒烟：看状态接口的实际字段
ssh "$USER@$HOST" "curl -s http://127.0.0.1:8080/api/state | head -14"

# 5. 浏览器验证 UI
echo "http://$HOST:8080/"
```

**为什么用 tar 而不是 `scp -r`**：`scp` 会把开发机上的 `.o` 一起传过去。若 `.o` 的
mtime 不比 `.c` 旧，`make` 会跳过编译，直接链接异构平台的目标文件，导致运行期
结构体布局错乱（典型症状：遥测值变成天文数字、服务 ABRT 崩溃）。tar 过滤从源头杜绝。

## 关键规则

### 改头文件 = 全量重编

只要改了公共 `.h` 里的**结构体字段**，就必须 `make clean && make`。
老 `.o` 用的还是旧布局：新代码按新尺寸写、旧代码按旧偏移读 → 越界写踩相邻静态变量。

真实案例：某状态结构体从 1560B 涨到 3528B，只有改动的那个 `.c` 重编了，
装配文件的 `.o` 没重编。结果越界写砸坏相邻配置 → 心跳周期从 100 ms 变成天文数字 →
`FD_SET` 触发 glibc fortify 断言 → 服务 ABRT 重启循环。`-O0` 不复现、`-O2` 必崩。

**一劳永逸**：给 Makefile 加头文件依赖，改 `.h` 自动触发相关 `.o` 重编：
```makefile
CFLAGS += -MMD -MP
-include $(SRCS:.c=.d)
clean:
	rm -f *.o *.d app
```

### 静态网页抬版本号

只改 `web/` 下的 HTML/JS/CSS：scp 过去读盘即生效，**不用编译、不用重启**。
但浏览器会缓存，必须把 HTML 里引用的 `app.js?v=N` / `style.css?v=N` 的 N 递增，
否则用户看到旧页面，误以为部署没生效。

### SSH / shell 陷阱

- **sudo 口令**：`printf '%s\n' "$PW" | sudo -S systemctl restart svc`；口令从环境变量来。
- **远程命令里的引号**：本地 bash 会先解释一层。含空格/变量的远程路径用单引号包住
  整个远程命令串，路径在里面再加引号。
- **POST 多行 body**：`curl -d $'cmd=x\narg=y'` 用 ANSI-C quoting 产生真换行；
  或写进文件用 `curl --data-binary @file`。用空格分隔会被服务端按"值读到行尾"的规则吃掉。
- **长任务/循环**：SSH 里跑"循环 restart + 看日志"可能第一次成功、后续失败；
  更稳的是把循环放在**本地**，每次独立 ssh 调用。后台 `nohup` 在 SSH 断连时会被杀。

## 冒烟验证清单

HTTP 200 只说明服务活着，不代表部署成功。要逐项确认：

- [ ] `/api/state` 里新加的字段出现了（确认跑的是新二进制）
- [ ] 心跳/时间戳在刷新（确认不是卡住的旧值）
- [ ] 各模块在线状态正常
- [ ] 改了前端，浏览器里看到的是新版本（版本号已抬）
- [ ] 关键指令 POST 返回预期结果（用真换行 body）

## 冒烟时的假故障

- **首帧慢**：高负载下视频流首帧可能要 4~5 s，`timeout 6 curl` 直接超时，
  别误判成"相机掉线"——停掉吃 CPU 的任务通常立刻恢复。
- **重启抖动**：目标机重启过程中会出现 `Connection closed by port 22`、
  ping 不通但端口开放——等 30 s 再连即可。

## 逆向操作

需要把目标机上的文件拉回开发机核对时，用 md5 确认一致：
```bash
md5sum local/src/foo.c
ssh "$USER@$HOST" "md5sum '$DEST/src/foo.c'"
```
