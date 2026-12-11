# ssh-remote-build

开发机改码。SSH 传至目标机。目标机原生 make。重启 systemd 服务。HTTP 冒烟。

目标机条件：x86 小主机，本地 gcc，systemd，HTTP 状态接口。无交叉编译。

| 文档 | 主题 | 结论 |
| --- | --- | --- |
| [01 部署闭环](docs/01-deploy-loop.md) | 上传、编译、重启、冒烟 | tar 流式传输。远程编译。本地 `.o` 不上传 |
| [02 构建陷阱](docs/02-build-traps.md) | 改 `.h` 未全量重编 | 结构体尺寸错位会踩内存。必须 `make clean` |
| [03 SSH 会话](docs/03-ssh-session.md) | 口令、长连接、循环脚本 | sudo 用 `-S`。长循环放本地 |
| [04 冒烟验证](docs/04-smoke-test.md) | 部署后确认 | HTTP 200 不够。看字段与新鲜度 |

## 规则

1. 本地 `.o` 不上传。mtime 相同会让 make 跳过编译。异构目标文件链接后结构体布局错乱。遥测值异常，服务 ABRT。用 tar 过滤。
2. 公共 `.h` 结构体改动，须 `make clean && make`。旧 `.o` 按旧偏移读写，越界写踩坏相邻静态变量。`-O0` 不复现，`-O2` 崩溃。Makefile 加 `-MMD -MP`。
3. `web/` 为运行时读盘静态文件。scp 即生效。不编译，不重启。HTML 引用抬 `?v=N`，破浏览器缓存。
4. POST body 每行一个 `key=value`。curl 用真换行。`$'cmd=x\naxis=0'` 或文件。空格会被并入前一个值。
5. 冒烟看新字段、心跳刷新、模块在线。HTTP 200 不代表部署成功。

## 脚本

`deploy.sh` 为参数化模板。主机、用户、目录、口令走环境变量。口令不写死。示例统一用 `user@target`。仓库不含真实 IP、主机名、口令。

## 许可

MIT。
