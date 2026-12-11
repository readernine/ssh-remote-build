# 01 部署闭环

```bash
#!/usr/bin/env bash
set -euo pipefail

HOST="${1:-${TARGET_HOST}}"
USER="${TARGET_USER:-user}"
DEST="${TARGET_DEST:-/home/$USER/app}"
SUDO_PW="${SUDO_PW:-}"          # 环境传入。默认空。不写死口令

echo "==> 目标: $USER@$HOST:$DEST"

echo "==> [1/4] 上传（tar 流式，过滤本地产物）"
tar --exclude='*.o' --exclude='app' --exclude='tests/test_*' \
    --exclude='*.pyc' --exclude='__pycache__' \
    -cf - src web Makefile app.conf | \
    ssh "$USER@$HOST" "mkdir -p '$DEST' && tar -xf - -C '$DEST'"

echo "==> [2/4] 目标机原生编译"
ssh "$USER@$HOST" "cd '$DEST' && make clean >/dev/null 2>&1; make"

echo "==> [3/4] 重启服务"
ssh "$USER@$HOST" "printf '%s\n' '$SUDO_PW' | sudo -S systemctl restart <service>"
sleep 1

echo "==> [4/4] 冒烟"
ssh "$USER@$HOST" "curl -s http://127.0.0.1:8080/api/state | head -14"
```

## 上传用 tar

`scp -r src/` 带本地 `.o`。时间戳不比 `.c` 旧时，make 判定已编译，直接链接。跨平台目标文件进入程序，结构体布局、对齐、字节序与目标编译器预期不符。症状：遥测静默出错，服务无预警崩溃。

tar 打包到 stdout，经 ssh 流式解包。不留中间文件，路径保留。

## 编译放目标机

x86 小主机自带 gcc。本地 make。无交叉工具链配置成本。产物匹配目标环境。

## 每次 make clean

项目小，clean 成本近零。消除“改 `.h` 忘记全量重编”一类事故。见 [02 构建陷阱](02-build-traps.md)。

## 静态网页

`web/` 运行时读盘：

```bash
scp web/* "$USER@$HOST:$DEST/web/"
```

即生效。不编译，不重启。HTML 引用的 `app.js?v=N`、`style.css?v=N` 需递增。缓存会让部署看似无效。

## 目录结构

`scp` 多文件传到同一目标目录会平铺，丢掉目录结构。分目录分别传：

```bash
scp src/drivers/foo.c "$USER@$HOST:$DEST/src/drivers/"
scp src/comm/bar.c    "$USER@$HOST:$DEST/src/comm/"
```

统一用 tar 方案更稳。

## 排除中间产物

视觉目录常含大图、CSV、缓存。tar 逐项排除：

```bash
--exclude='vision/*.csv' --exclude='vision/*.png' --exclude='vision/*.jpg'
```

只传需要的 `.py`。

## 离线依赖

目标机无外网、无 pip、Python 被 PEP 668 标记 externally-managed：

1. 开发机联网 `pip download`，备好目标平台 wheel。
2. tar 传至目标机。
3. 目标机离线安装：

```bash
python3 -m pip install --no-index --find-links . --user --break-system-packages \
    numpy opencv-python-headless
```

wheel 即 zip。必要时用 `PYTHONPATH="$PWD/pip-*.whl"` 引导 pip 自身。大版本须匹配，opencv 用 4.x。5.x API 行为变更会导致运行期报错。此步失败不阻断主部署，用 `|| echo "warning"` 兜住。

## 口令

```bash
SUDO_PW="${SUDO_PW:?请先设置 SUDO_PW 环境变量}"
```

口令从外部传入。脚本、仓库不留痕迹。
