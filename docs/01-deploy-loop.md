# 01 · 部署闭环：上传 → 编译 → 重启 → 冒烟

## 全流程

```bash
#!/usr/bin/env bash
set -euo pipefail

HOST="${1:-${TARGET_HOST}}"
USER="${TARGET_USER:-user}"
DEST="${TARGET_DEST:-/home/$USER/app}"
SUDO_PW="${SUDO_PW:-}"          # 从环境传入，默认值留空，绝不写死口令

HERE="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
ROOT="$(cd "$HERE/.." && pwd)"

echo "==> 目标: $USER@$HOST:$DEST"

echo "==> [1/4] 上传源码与网页（tar 流式，过滤本地产物）"
tar --exclude='*.o' --exclude='app' --exclude='tests/test_*' \
    --exclude='*.pyc' --exclude='__pycache__' \
    -cf - src web Makefile app.conf | \
    ssh "$USER@$HOST" "mkdir -p '$DEST' && tar -xf - -C '$DEST'"

echo "==> [2/4] 远程原生编译"
ssh "$USER@$HOST" "cd '$DEST' && make clean >/dev/null 2>&1; make"

echo "==> [3/4] 重启服务"
ssh "$USER@$HOST" "printf '%s\n' '$SUDO_PW' | sudo -S systemctl restart <service>"
sleep 1

echo "==> [4/4] 冒烟验证"
ssh "$USER@$HOST" "curl -s http://127.0.0.1:8080/api/state | head -14"
```

## 每一步为什么这么做

### 上传用 tar，不用 scp -r

`scp -r src/` 会把开发机编译的 `.o` 一起传上去。如果 `.o` 的时间戳不比 `.c` 旧，
目标机的 `make` 会认为"已经编译过了"而跳过，直接拿这些目标文件链接。
跨平台的 `.o` 链接进目标程序后，结构体布局、对齐、字节序可能与目标机编译器预期不符，
运行期表现为**静默的错误读数**或**服务无预警崩溃**——最难查的那类问题。

tar 过滤从源头杜绝：
```bash
tar --exclude='*.o' --exclude='app' ... -cf - <dirs> | ssh ... tar -xf -
```
"先打包到 stdout 再经 ssh 流式解包"，不留中间文件。

### 编译放在目标机，不交叉编译

x86 小工控机本机就有 gcc，直接在目标机 `make`：
- 避免交叉编译工具链的配置成本
- 编译产物天然匹配目标机环境
- 符合"最少依赖"原则

### `make clean` 每次都做

即使这次只改了 `.c`，`clean` 也几乎没有成本（项目小），却能把"改了 `.h` 忘记全量重编"
这类事故的概率降到零。详见 [02 构建陷阱](02-build-traps.md)。

### 静态网页单独处理

`web/` 是运行时读盘的静态文件：
```bash
scp web/* "$USER@$HOST:$DEST/web/"
```
**不用编译、不用重启服务**，改完立即生效。唯一要记得的是把 HTML 引用的
`app.js?v=N`、`style.css?v=N` 的版本号递增，否则浏览器缓存会让人以为"部署没生效"。

## 分目录传，别平铺

需要传多个子目录里的指定文件时，`scp` 多文件到同一目标目录会**平铺**，
丢掉目录结构。要么分别传：
```bash
scp src/drivers/foo.c "$USER@$HOST:$DEST/src/drivers/"
scp src/comm/bar.c    "$USER@$HOST:$DEST/src/comm/"
```
要么统一用上面的 tar 流式方案（保留路径）。

## 大文件/子产物排除

视觉类目录通常有测试大图、CSV、中间产物，别一起传。tar 里逐个排除：
```bash
--exclude='vision/*.csv' --exclude='vision/*.png' --exclude='vision/*.jpg'
```
只传真正需要的 `.py` 脚本。

## 离线依赖（可选步骤）

目标机若无外网、无 pip、且 Python 被 PEP 668 标记为 externally-managed：
1. 在开发机联网 `pip download` 备好对应平台/版本的 wheel
2. tar 传到目标机
3. 目标机离线安装到用户级：
```bash
python3 -m pip install --no-index --find-links . --user --break-system-packages \
    numpy opencv-python-headless
```
"wheel 即 zip"，必要时可用 `PYTHONPATH="$PWD/pip-*.whl"` 引导 pip 自身。
**注意选对大版本**（如 opencv 必须 4.x，5.x 有 API 行为变更会导致运行期报错）。
这一步失败不应阻断主部署——用 `|| echo "warning"` 兜住。

## 口令安全

真实部署脚本里最容易犯的错是把 sudo 口令写成默认值。正确做法：
```bash
SUDO_PW="${SUDO_PW:?请先设置 SUDO_PW 环境变量}"
```
口令从外部传入，脚本和仓库里都不留痕迹。
