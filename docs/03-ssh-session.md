# 03 SSH 会话

## sudo 口令

非交互 SSH 会话里 sudo 会从终端读口令，卡住。用 `-S` 从 stdin 读：

```bash
ssh "$USER@$HOST" "printf '%s\n' '$SUDO_PW' | sudo -S systemctl restart <service>"
```

口令走环境变量。脚本不写死。目标机配 NOPASSWD sudoers 时无需传口令。

## 免密登录

```bash
ssh-keygen -t ed25519
ssh-copy-id "$USER@$HOST"
```

免密突然失效：先查目标机是否被重装。重装清掉 `authorized_keys`。密钥算法问题排在后面。

无 sshpass、无 paramiko 时，密码式自动化困难。配免密。

## 远程命令引号

本地 bash 先解释一层。ssh 把剩余部分交给远程 shell。

- 远程命令串用单引号包住。本地不展开其中的 `$`。
- 需展开本地变量时改用双引号，远程变量写作 `\$`。
- 路径含空格，在远程命令串内部再加一层引号。

```bash
# 本地 DEST 展开，远程 $PWD 不展开
ssh "$USER@$HOST" "cd '$DEST' && echo \$PWD"
```

## 循环

实测：单个 ssh 内跑循环 restart 加看日志，第一次成功，后续 exit 1。循环放本地，每次独立 ssh：

```bash
for i in 1 2 3; do
  ssh "$USER@$HOST" "systemctl restart svc && sleep 1 && journalctl -u svc -n 5 --no-pager"
done
```

`nohup` 任务在 SSH 断连时被 SIGHUP 杀掉。需真后台运行，用 systemd 服务。

## 长连接

`/mjpeg` 一类长连接在服务重启时断开。前端无半开连接检测会停在黑屏。

对策二选一：前端加断线重连；部署后用浏览器实测，必要时刷新。

## 重启抖动

目标机重启过程中出现：

- `Connection closed by ... port 22`
- ping 不通，22/8080 端口显示开放

ICMP 未就绪，sshd 正在起。等 30 s。不立即判故障。

## 工具目录

`/tmp` 在重启后清空。排障脚本放持久化目录，如 `~/app/tools/`。
