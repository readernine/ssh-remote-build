# 03 · SSH 会话与远程命令的坑

## sudo 口令

远程重启服务需要 sudo，但 sudo 默认从终端读口令，SSH 非交互会话里会卡住或失败。
用 `-S` 从 stdin 读：

```bash
ssh "$USER@$HOST" "printf '%s\n' '$SUDO_PW' | sudo -S systemctl restart <service>"
```

口令从环境变量传入，**绝不写死在脚本里**（仓库要能公开）。若目标机配了
NOPASSWD 的 sudoers 规则，则连口令都不用传，更省事。

## 免密登录先配好

反复部署的前提是 SSH 免密：
```bash
ssh-keygen -t ed25519
ssh-copy-id "$USER@$HOST"
```
否则每次部署都要输密码，自动化无从谈起。

**重装系统会清掉 `authorized_keys`**：免密突然失效时，先怀疑目标机被重装/换过，
而不是密钥算法问题。此时改用一次性粘公钥，或临时用口令登录。

本机没有 `sshpass` / paramiko 时，做密码式自动化会很麻烦——配免密才是最省事的路。

## 远程命令的引号地狱

本地 bash 会先解释一层，ssh 再把剩下的交给远程 shell。规则：

- **整个远程命令串用单引号包住**（本地不展开其中的 `$`）
- 远程命令里需要本地变量时，改用双引号并转义 `\$`
- 路径含空格时，在远程命令串内部再加一层引号

```bash
# 本地变量 DEST 要展开，远程 $PWD 不要展开
ssh "$USER@$HOST" "cd '$DEST' && echo \$PWD"
```

## 循环操作的可靠性

在 SSH 里跑"循环 restart + 看日志"这类脚本，实测可能**第一次成功、后续 exit 1**。
更稳的做法：把循环放在**本地**，每次循环体是一次独立的 ssh 调用。

```bash
# ✅ 本地循环，每次独立 ssh
for i in 1 2 3; do
  ssh "$USER@$HOST" "systemctl restart svc && sleep 1 && journalctl -u svc -n 5 --no-pager"
done

# ❌ 一个 ssh 里跑长循环，断连风险高
ssh "$USER@$HOST" "for i in 1 2 3; do ...; done"
```

后台 `nohup` 的任务在 SSH 断连时会被 SIGHUP 杀掉；需要真正后台运行就用 systemd 服务，
别依赖 SSH 会话保活。

## 长连接被服务重启掐断

视频流 `/mjpeg` 之类的长连接，会在每次服务重启时被掐断。前端若没有半开连接检测，
会停在一张黑屏上不重连。

对策二选一：
- 前端加"连接断开自动重连"逻辑
- 部署后用浏览器实测一次，必要时刷新

## 重启后的连接抖动

目标机重启过程中会出现：
- `Connection closed by ... port 22`
- ping 不通，但 22/8080 端口却"开放"

这是启动瞬间的正常抖动（ICMP 未就绪、sshd 正在起）。**等 30 秒再连**，不要立刻判定故障。

## 排障工具别放 /tmp

`/tmp` 在目标机重启后会被清空。排障脚本要放到持久化目录（如 `~/app/tools/`），
否则重启一次全部丢失。
