# 04 冒烟验证

首页返回 200，只说明进程活着。部署生效需确认三件事：新字段、新行为、数据新鲜度。

## 第 1 层：字段

```bash
ssh "$USER@$HOST" "curl -s http://127.0.0.1:8080/api/state | head -20"
```

- 新字段出现。跑的是新二进制。
- 字段未出现。编译未更新，服务未重启，或页面缓存。

## 第 2 层：新鲜度

```bash
for i in 1 2; do
  ssh "$USER@$HOST" "curl -s .../api/state | grep -E 'hb|seq|age_ms'"
  sleep 1
done
```

值在变：采集线程在跑。值卡死：模块暂停，设备晚插或打开失败。

## 第 3 层：指令

```bash
curl -s -X POST http://127.0.0.1:8080/api/cmd \
     --data-binary $'cmd=home\naxis=0'
```

协议为“每行一个 key=value，值读到行尾”时，空格分隔会把第二个参数吞进第一个值。响应看似成功，实际错误。

## 第 4 层：浏览器

- 新按钮、新面板出现。前端版本号已抬，`app.js?v=N` 递增。
- 视频流能播放。
- 控制台无 JS 报错。

## 假故障

| 现象 | 原因 | 判据 |
| --- | --- | --- |
| `/mjpeg` 首帧 4~5 s，`timeout 6 curl` 失败 | 目标机 CPU 限频跑满 | 停掉吃 CPU 任务后恢复，`lsusb` 设备仍在 |
| 偶发坏 JPEG、画面横条 | 采集帧损坏 | 与部署无关 |
| 重启中 `Connection closed`、ping 不通 | 启动抖动 | 等 30 s |
| 样式未变 | 浏览器缓存 | 抬 `?v=`，强制刷新 |
| 某模块一直重试 | 设备未接或晚插 | 看模块心跳与重启计数 |

## 基线对比

部署前取一次状态。部署后取一次。只对比本次改动的字段。未改字段也变化，属环境波动。

## 回滚

保留上一版可执行文件与配置副本 `app.bak.<date>`。冒烟失败时：

```bash
ssh "$USER@$HOST" "cd '$DEST' && cp app.bak.<date> app && \
    printf '%s\n' '$SUDO_PW' | sudo -S systemctl restart <service>"
```

先恢复服务。再查原因。
