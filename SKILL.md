---
name: ssh-remote-build
description: Use when developing on a local machine and repeatedly deploying C/C++ code to a remote x86 embedded target over SSH, building there with make, restarting a systemd service, and smoke-testing via HTTP. Trigger words - 远程编译, ssh 部署, scp make, 工控机部署, systemd restart, 头文件 make clean, 冒烟验证, deploy.sh, 结构体错位.
---

# SSH 远程编译部署

## 适用条件

- 开发机改码，目标机 x86 小主机原地 `make`。无交叉编译。
- 目标机跑 systemd，HTTP 暴露状态接口。
- 循环：改码、传输、编译、重启、验证。

## 标准闭环

```bash
# 0. 参数化
HOST="${1:-${TARGET_HOST}}"
USER="${TARGET_USER:-user}"
DEST="${TARGET_DEST:-/home/$USER/app}"

# 1. 上传。tar 流式，过滤本地产物
tar --exclude='*.o' --exclude='app' --exclude='tests/test_*' \
    -cf - src web Makefile app.conf | \
    ssh "$USER@$HOST" "mkdir -p '$DEST' && tar -xf - -C '$DEST'"

# 2. 目标机原生编译
ssh "$USER@$HOST" "cd '$DEST' && make clean >/dev/null 2>&1; make"

# 3. 重启服务。口令走环境变量，不写进脚本
ssh "$USER@$HOST" "printf '%s\n' '$SUDO_PW' | sudo -S systemctl restart <service>"

# 4. 冒烟
ssh "$USER@$HOST" "curl -s http://127.0.0.1:8080/api/state | head -14"

# 5. 浏览器
echo "http://$HOST:8080/"
```

tar 与 `scp -r` 的差别：`scp` 带本地 `.o`。时间戳不旧则 make 跳过编译。异构目标文件链接进程序，运行期结构体布局错乱。遥测变天文数字，服务 ABRT。tar 过滤从源头排除。

## 关键规则

### 改头文件等于全量重编

公共 `.h` 里的结构体字段变更，必须 `make clean && make`。旧 `.o` 用旧布局。新代码按新尺寸写，旧代码按旧偏移读。越界写踩坏相邻静态变量。

实例：状态结构体从 1560B 增至 3528B。仅改动的 `.c` 重编，装配文件 `.o` 未重编。越界写砸坏相邻配置，心跳周期变垃圾值。`FD_SET` 触发 glibc fortify 断言。服务 ABRT 重启循环。`-O0` 不复现，`-O2` 必崩。

根治：Makefile 加头文件依赖。

```makefile
CFLAGS += -MMD -MP
-include $(SRCS:.c=.d)
clean:
	rm -f *.o *.d app
```

### 静态网页抬版本号

只改 `web/` 下 HTML、JS、CSS：scp 过去读盘即生效。不编译，不重启。浏览器缓存需靠 `app.js?v=N`、`style.css?v=N` 递增破除。

### SSH 与 shell

- sudo：`printf '%s\n' "$PW" | sudo -S systemctl restart svc`。口令走环境变量。
- 远程引号：本地 bash 先解释一层。远程命令串用单引号包住。需展开本地变量时用双引号，远程 `$` 转义为 `\$`。
- POST body：`curl -d $'cmd=x\narg=y'`，或用 `--data-binary @file`。空格分隔会被“值读到行尾”规则吞掉。
- 循环放本地。每次循环体一次独立 ssh 调用。单个 ssh 内跑长循环，断连风险高。`nohup` 任务在 SSH 断连时收到 SIGHUP。

## 冒烟清单

HTTP 200 只说明服务活着。

- [ ] 新字段出现。跑的是新二进制。
- [ ] 心跳、时间戳在刷新。
- [ ] 各模块在线状态正常。
- [ ] 前端版本号已抬。
- [ ] 关键指令 POST 返回预期。body 用真换行。

## 假故障

- 视频流首帧 4~5 s。高负载。停掉吃 CPU 的任务即恢复。不判相机掉线。
- 重启中 `Connection closed by port 22`。启动抖动。等 30 s。

## 回读核对

```bash
md5sum local/src/foo.c
ssh "$USER@$HOST" "md5sum '$DEST/src/foo.c'"
```
