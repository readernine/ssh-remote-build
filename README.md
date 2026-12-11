# ssh-remote-build

在开发机上改完代码，通过 SSH 部署到一台远程目标机、原地编译、重启服务、冒烟验证的
完整工作流。针对这类场景：**目标机是 x86 小工控机（能在本地编译，无需交叉编译）、
运行 systemd 服务、通过 HTTP 暴露状态接口**。

A repeatable SSH build-deploy-verify loop for a remote x86 embedded target running a
systemd service — with the traps that cost hours when done wrong (stale object files,
header struct-size mismatches, flat `scp`, shell quoting, and headless curl timeouts).

---

## 目录

| 文档 | 主题 | 一句话结论 |
| --- | --- | --- |
| [01 部署闭环](docs/01-deploy-loop.md) | 上传→编译→重启→冒烟四步 | 用 tar 流式传输+远程原生 make，别传本地 .o |
| [02 头文件与构建陷阱](docs/02-build-traps.md) | 改了 .h 却没全量重编 | 结构体尺寸错位会静默踩内存，必须 `make clean` |
| [03 SSH 会话陷阱](docs/03-ssh-session.md) | 密码、长连接、循环脚本 | sudo 用 `-S` 从 stdin 读；长任务用后台或会话复用 |
| [04 冒烟验证](docs/04-smoke-test.md) | 部署完怎么确认真的好了 | HTTP 200 不够，要看状态字段和新鲜度 |

---

## 最值得先记的五条

1. **绝不把开发机的 `.o` 传到目标机**。mtime 相同会让 `make` 跳过编译，
   直接链接异构目标文件 → 结构体布局错乱 → 读数变垃圾、服务崩溃。用 tar 过滤后流式传输。
2. **改了公共头文件的结构体，必须 `make clean && make`**。否则引用该头的 `.c`
   没重编，旧布局当新布局用，越界写会踩坏相邻静态变量——而且 `-O0` 不复现、
   `-O2` 才崩，极难查。最好给 Makefile 加 `-MMD -MP` 头文件依赖。
3. **`web/` 是静态文件，scp 过去读盘即生效**，无需重编译、无需重启服务。
   但要给引用的 JS/CSS 抬版本号（`?v=N`）破浏览器缓存。
4. **HTTP POST 的 body 用换行分隔 `key=value`，curl 测试要用真换行**
   （`$'cmd=x\narg=y'` 或文件），不能用空格代替。
5. **冒烟要看"新鲜度"，不是只看 HTTP 200**。状态值在刷新、心跳 age 在跳、
   各模块在线，才算真的部署成功。

---

## 可复用脚本

`deploy.sh` 是一个参数化的模板：目标地址、用户、目录、sudo 口令都走环境变量/参数。
**口令不要写死进脚本**，用 `ROV_SUDO_PW` 之类的环境变量从外部传入。

🚫 本仓库不含任何真实 IP、主机名、口令。示例统一用 `user@target`。

---

## 许可

MIT。
