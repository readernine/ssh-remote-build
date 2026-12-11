# 02 构建陷阱

## 改 `.h`，只重编改动的 `.c`

### 现象

公共结构体加字段或改尺寸。部署后出现无关症状：

- 遥测心跳从 100 变成 1751933285。
- 串口读超时触发 glibc fortify 断言：`bit out of range 0 - FD_SETSIZE`。
- 服务 ABRT，systemd 反复重启。

### 根因

Makefile 缺 `-MMD -MP`。改 `.h` 后 make 只重编直接编辑的 `.c`。其他引用该头的 `.c` 沿用旧 `.o`。

同一块静态内存，新代码按新尺寸写，旧代码按旧偏移读。越界写踩坏相邻配置。超时字段变垃圾值。`FD_SET` 拿垃圾值当 fd，触发断言。

### 难查原因

- `-O0` 不复现，`-O2` 崩溃。
- 崩溃点在 fd_set，根因在结构体尺寸。
- 症状像随机内存错误。

### 定位

```bash
curl -s .../api/state | grep heartbeat    # 1751933285ms，不可能的真值
nm -S app | grep cfg
# 旧 vis_cfg: 0x618 (1560B)
# 新 vis_cfg: 0xdc8 (3528B)
make clean && make                        # 症状消失
```

### 根治

每次部署 `make clean && make`。Makefile 加自动依赖：

```makefile
CFLAGS += -MMD -MP
OBJS = $(SRCS:.c=.o)
DEPS = $(OBJS:.o=.d)
-include $(DEPS)

clean:
	rm -f $(OBJS) $(DEPS) app
```

改任何 `.h`，引用它的 `.c` 自动重编。

## 其他

### 本地 `.o` 上传

见 [01 部署闭环](01-deploy-loop.md)。tar 用 `--exclude='*.o'`。

### 宏名与枚举名撞车

`#define FOO_FILE "..."` 与 `enum { FOO_FILE, ... }` 同名。宏替换枚举。赋值、比较全变指针运算。`-Wall -Wextra` 报 `comparison between pointer and integer`。

C 代码改完须真编译。`-fsyntax-only` 不够。

### 整数溢出进日志

纳秒时间戳当秒用。倒计时打印 `-432345564227567` 秒。只影响可读性，会干扰诊断。顺手修。

## 纪律

公共头文件的结构体或宏变更，部署时无条件 `make clean && make`。
