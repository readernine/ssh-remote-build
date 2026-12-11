# 02 · 头文件与构建陷阱：为什么必须 clean build

## 最贵的一个坑：改了 `.h`，只重编了改动的 `.c`

### 现象

改完一个公共结构体（加字段、改尺寸），部署后服务出现**完全不相干的症状**：
- 遥测里某个心跳值变成天文数字（本该是 100，读成 1751933285）
- 串口读超时函数触发 glibc fortify 断言：`bit out of range 0 - FD_SETSIZE`
- 服务 ABRT、systemd 反复重启

### 根因

Makefile 没有头文件依赖（缺 `-MMD -MP`），改 `.h` 后 `make` 只重编了**直接编辑的 `.c`**，
其他 `#include` 了这个头的 `.c` 用的是旧 `.o`。

于是同一块静态内存：
- 新代码按**新尺寸**往里写
- 旧代码按**旧偏移**往外读

越界写踩坏了相邻的其他配置结构体，配置里的超时字段变成垃圾值，最终在 `FD_SET`
用这个垃圾当 fd 时触发 fortify 断言。

### 为什么难查

- `-O0` 编译不复现，`-O2` 才崩（fortify 检查只在优化级别开启）
- 崩溃点（fd_set）和根因（结构体尺寸不匹配）相隔十万八千里
- 症状看起来像"随机内存错误"

### 定位手法

```bash
# 1. 从异常遥测值反推"某配置被踩坏"
curl -s .../api/state | grep heartbeat    # 1751933285ms ← 不可能是真值

# 2. 用 nm 看目标文件里符号的真实尺寸
nm -S app | grep cfg
# 旧版 vis_cfg: 0x618 (1560B)  ← 和期望的新尺寸不符
# 新版 vis_cfg: 0xdc8 (3528B)

# 3. 一锤定音：make clean && make 后症状消失
```

### 根治

每次部署都 `make clean && make`，并给 Makefile 加自动依赖：
```makefile
CFLAGS += -MMD -MP
OBJS = $(SRCS:.c=.o)
DEPS = $(OBJS:.o=.d)
-include $(DEPS)

clean:
	rm -f $(OBJS) $(DEPS) app
```
这样以后改任何 `.h`，所有引用它的 `.c` 都会自动重编。

## 次要但常见的坑

### 本地 `.o` 上传导致链接异构目标文件

见 [01 部署闭环](01-deploy-loop.md)。用 tar 过滤 `--exclude='*.o'`。

### 宏名与枚举名撞车

`#define FOO_FILE "..."` 和 `enum { FOO_FILE, ... }` 同名 → 宏把枚举替换掉，
赋值/比较全变成指针运算。gcc `-Wall -Wextra` 会报 `comparison between pointer and integer`。
**教训：C 代码改完必须真编译，不能只靠 `-fsyntax-only` 过一遍就算数。**

### 整数溢出装进日志

纳秒时间戳当秒用、倒计时打印 `-432345564227567` 秒——只影响可读性，
但会让人怀疑服务状态。这类小 bug 值得顺手修，免得干扰诊断。

## 一条纪律

> 只要改了公共头文件的结构体或宏，部署时**无条件** `make clean && make`。
> 这一条能消掉一大类"部署后行为诡异"的问题。
