# 2026-11-13 · Git、SSH 与 Linux C 工具链 —— 嵌入式开发的通用底座

| 项 | 内容 |
|---|---|
| 类型 | 每日学习复盘（对话 → 知识沉淀） |
| 来源 | 仅基于当日与 AI 教练的对话整理，未引入对话外资料 |
| 服务目标 | 六周内独立完成一个 Linux C 工程；练「大工程源码阅读 / 模块理解 / 调试 / 定位」 |
| 复盘用法 | 明天先做文末自测题 → 答不上的回看对应卡片 → 从待办清单挑一项动手 |

## 0. 一句话总览

今天装的是**通用开发底座**：Git 管版本同步、SSH 管身份认证、GCC/Make 管构建、GDB 管调试。之后做 Hi3861 / STM32 / ESP32 不是另起一套体系，而是在这底座上**换交叉编译器、加链接脚本、转固件、接硬件调试**——真正的新知识集中在链接脚本和硬件调试两块，其余都是旧知识换名字。

---

## 一、被纠正的认知（本次复盘价值最高，先看这里）

> 判定依据：对话中明确以「为什么失败 / 分别代表什么 / 是什么关系」提出并被解决的问题。

### 纠正 1 ｜ `~` 不是万能路径，Windows 命令行不展开它（实操报错）

- **原以为**：Linux 教程里的 `ssh-keygen -f ~/.ssh/id_ed25519` 抄到 Windows 直接能跑。
- **实际**：`~` 是 bash 的 home 目录展开语法，CMD / PowerShell 不解析；而且 `.ssh` 目录可能根本不存在——两个坑叠加才报错。
- **正确姿势（PowerShell）**：

  ```powershell
  New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.ssh"
  ssh-keygen -t ed25519 -C "2861988016@qq.com" -f "$env:USERPROFILE\.ssh\id_ed25519" -N '""'
  ```

  `-N '""'` = 空密码（PowerShell 下双层引号的传参写法，照抄即可）。

- **迁移到嵌入式**：日常横跨 Windows（烧录 / 串口）和 Linux（编译）两侧，**同一条命令在两侧行为不同是常态**。抄命令前先问一句：这条命令现在跑在哪个 shell 里？进了 WSL，`~` 又恢复有效。

### 纠正 2 ｜ WSL ≠ Ubuntu，且 WSL 有 USB / 串口边界（概念澄清）

- **原状态**：把 WSL 和 Ubuntu 当成一回事，没分清谁是「技术」、谁是「系统」。
- **实际**：WSL 是让 Windows 跑 Linux 的**机制**，Ubuntu 是跑在里面的**发行版**，准确说法是「在 WSL 中运行 Ubuntu」。WSL2 里的 Ubuntu 能装 GCC/Make/GDB、下 SDK、编译出 Hi3861 的 `.bin`；但**访问 USB 设备和串口不如原生 Ubuntu 直接**。
- **正确姿势（双工位分工）**：

  ```text
  WSL Ubuntu：负责编译 → 产出 OHOS_Image.bin
  Windows  ：HiBurn / DevEco Device Tool 烧录 + 串口监视
  ```

- **迁移到嵌入式**：以后遇到「烧录失败 / 找不到串口」，第一反应是确认自己是不是在错误的一侧操作硬件。

### 纠正 3 ｜ 两类 SSH 报错方向相反，修的东西完全不同（概念澄清）

- **原状态**：`Host key verification failed` 和 `Permission denied (publickey)` 都长得像「连不上」，分不清差别。
- **实际**：这是**两道方向相反的信任关**——

| 报错 | 信任断在哪侧 | 含义 | 修哪里 |
|---|---|---|---|
| `Host key verification failed` | 我 → 服务器 | 本机还不信任 gitee.com 这台主机 | 把主机公钥写进本机 `known_hosts` |
| `Permission denied (publickey)` | 服务器 → 我 | Gitee 没有认可本机提交的公钥 | 把 `id_ed25519.pub` 贴进 Gitee 账号的公钥设置 |

- **最小修复（第一类）**：

  ```powershell
  ssh-keyscan -t ed25519,rsa gitee.com | Add-Content "$env:USERPROFILE\.ssh\known_hosts"
  ```

- **迁移到嵌入式**：认证 / 通信类故障先分清「哪个方向的信任断了」——和排查 I2C、RS485 先分主侧从侧是同一种思维。

---

## 二、知识点卡片

### K1 · Git：新电脑接入 + 多机同步环

**一句话结论**：新机器接入现有仓库 = 配身份 → 挂公钥 → clone；之后靠 `pull / push` 循环保持多机一致。

**为什么重要**：六周工程从第一天就该活在 Git 里；代码在多台电脑间流转时，Git 是唯一不乱的同步方式，改坏了能回退——这是「独立完成工程」的保险绳。

**最小例子**：

```bash
git config --global user.name "Ely"
git config --global user.email "2861988016@qq.com"
git clone git@gitee.com:skarkk/SHARK_ddd-Rainbow_sea.git
# 日常环：git status → git add . → git commit -m "..." → git push
# 换机第一件事：git pull
```

### K2 · SSH：公私钥认证模型（印章比喻）

**一句话结论**：私钥 = 自己保管的印章（永不出本机），公钥 = 交给平台的验章模板（可公开）；平台只拿模板验章，永远拿不到印章本体。

**为什么重要**：同一套模型贯穿 Gitee 认证、SSH 连局域网 Ubuntu 编译机、以后连远程目标板——学一次到处用；私钥一旦泄漏，别人就能冒充你推代码。

**最小例子**：

```text
id_ed25519      私钥 → 留在本机 ~/.ssh/，不外传
id_ed25519.pub  公钥 → 复制内容，贴到 Gitee「SSH 公钥」设置
之后 git clone git@gitee.com:... 不再输账号密码
```

### K3 · C 源码 → 可执行文件：四个阶段

**一句话结论**：`.c` 经预处理（`.i`）→ 编译（`.s`）→ 汇编（`.o`）→ 链接（可执行文件），gcc 用 `-E / -S / -c` 能在任一阶段停下来查看中间产物。

**为什么重要**：读大工程排错的基本功就是「看中间产物」——宏展开对不对看 `.i`，编译器生成了什么代码看 `.s`，符号和段布局看 `.o`；这是六周后读懂别人源码的门票。

**最小例子**：

```bash
gcc -E hello.c -o hello.i   # 头文件展开、宏替换后的纯 C
gcc -S hello.i -o hello.s   # 汇编代码
gcc -c hello.s -o hello.o   # 目标文件
gcc    hello.o -o hello     # 链接：合并代码和库
./hello
```

### K4 · Makefile：三要素最小骨架

**一句话结论**：一条规则 = `目标: 依赖` + **Tab** 缩进的命令；`$@` 代表目标本身、`$<` 代表第一个依赖；make 只重编「过期」的部分。

**为什么重要**：OpenHarmony、芯片 SDK 的构建出问题，最后都要落到三问——哪个目标、依赖谁、跑了什么命令；工程从单文件长到十几个模块后，`make -j$(nproc)` 是刚需。

**最小例子**：

```makefile
CC = gcc
CFLAGS = -Wall -Wextra -g -O0 -std=c11

hello: hello.c
	$(CC) $(CFLAGS) -o $@ $<
```

```bash
make             # 构建
make -n          # 只打印将执行的命令、不真跑（排查构建逻辑用）
make clean       # 清理编译产物
make -j$(nproc)  # 多核并行
```

参数速记：`-g` 生成调试信息（GDB 靠它）、`-O0` 关闭优化（单步执行才和源码对得上）、`-Wall -Wextra` 开全警告、`-std=c11` 按 C11 标准编译。

踩坑位：命令行行首**必须是 Tab**，写成空格直接报错。

### K5 · ELF 与 .bin：调试视角 vs 烧录视角

**一句话结论**：ELF 带符号表 / 调试信息 / 段布局，是给人和 GDB 看的；`.bin` 是剥掉这些、可直接写进 Flash 的裸数据；`objcopy` 负责转换。

**为什么重要**：GDB 按函数名打断点、崩溃地址反查代码，靠的全是 ELF 里的符号；烧录工具只认 `.bin` / `.hex`。两个文件一个不能少，且必须来自同一次链接。

**最小例子**：

```bash
riscv32-unknown-elf-objcopy -O binary firmware.elf firmware.bin
```

同一角色、不同名字：OpenHarmony SDK 构建产出的 `OHOS_Image.bin` 和这里的 `firmware.bin` 本质一样——文件名由构建系统定，都是最终烧进 Flash 的裸固件。

### K6 · 二进制分析六件套

**一句话结论**：`file / size / nm / objdump / strings / ldd` 分别回答——这是什么文件、占多少 Flash 和 RAM、符号在哪个地址、机器码长什么样、里面藏了什么字符串、依赖哪些动态库。

**为什么重要**：嵌入式 Flash / RAM 是硬预算，`size` 直接判死刑；`nm` + `objdump` 是把崩溃地址翻译回函数的唯一路径——不上板就能先审一遍固件。

**最小例子**：

```bash
file hello               # ELF 还是脚本？什么架构？
size hello               # text / data / bss 各占多少
nm hello                 # 符号表：函数、变量对应地址
objdump -d hello | less  # 反汇编
strings hello            # 提取可打印字符串（看固件里藏了什么）
ldd hello                # 动态库依赖
```

### K7 · 局域网 SSH 连 Ubuntu + 虚拟机网络模式

**一句话结论**：Ubuntu 装好 `openssh-server` 后，同网段任何机器 `ssh 用户@IP` 直连；虚拟机必须**桥接模式**才能被局域网其他机器直接访问。

**为什么重要**：这是「编译放 Linux、编辑和烧录放 Windows」双工位布局的前提；连不上编译机时，第一排查点是虚拟机网络模式，而不是 SSH 本身。

**最小例子**：

```bash
# Ubuntu 侧
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
hostname -I              # 拿到 IP
```

```powershell
# Windows 侧
ssh ely@192.168.x.x
```

| 网络模式 | 其他机器能否直连 |
|---|---|
| 桥接 | 能 |
| NAT | 通常不能，需端口转发 |
| 仅主机 | 只有宿主机能连 |

注：此表针对传统虚拟机（VMware / VirtualBox 一类）；WSL2 的网络是另一套机制，今日对话未展开，先不要套用此表判断 WSL。

### K8 · 通用底座 → 嵌入式的映射（今天的元认知）

**一句话结论**：嵌入式开发 = 这套底座 + 芯片架构 + 链接脚本 + 固件转换 + 烧录 + 硬件调试；每样工具只是换个名字继续用。

**为什么重要**：心里有这张映射，学 Hi3861 / STM32 / ESP32 时就能分清哪些是旧知识迁移（低成本）、哪些是真新知识（链接脚本、硬件调试——要重点投入）。

**映射表**：

| 通用工具 | 嵌入式对应 |
|---|---|
| `gcc` | `arm-none-eabi-gcc` / `riscv32-unknown-elf-gcc`：在 x86_64 电脑上编译给 ARM / RISC-V 芯片跑 |
| `make` | SDK 构建：`make` / `hb build` / `python build.py` |
| `gdb` | GDB + OpenOCD + JTAG/SWD：断点、单步、看寄存器和内存、定位 HardFault |
| ELF 可执行 | `firmware.elf`（调试用）→ objcopy 转换 → `firmware.bin`（烧录用） |

> 补注（对话外补充，非今日所学）：Hi3861 是 RISC-V 32 位内核，工具链走 `riscv32-unknown-elf-` 这一列——对话示例里 objcopy 用的正是 riscv32 前缀；OpenHarmony 工程的构建入口是 `hb build`。两个名词：OpenOCD 是把 GDB 和硬件调试器连起来的桥，JTAG/SWD 是开发板上的硬件调试接口。

**最小例子（传感器采集项目全流程）**：

```text
main.c / uart.c / gpio.c / sensor.c / i2c.c + Makefile + linker.ld
→ 交叉编译各 .c 成 .o
→ 按 linker.ld 分配 Flash / RAM 布局，链接出 firmware.elf
→ objcopy 转出 firmware.bin → HiBurn 烧录
→ 串口看传感器数据；死机则 GDB + 反汇编定位（空指针 / 越界 / 死锁）
```

---

## 三、掌握度盘点

### 已掌握（今天实际跑通，或能完整复述）

- Git 新机三步接入 + push / pull 同步环（今天配置并跑通）
- Windows 生成 SSH 密钥、公钥挂 Gitee、两类报错各自的修法（实际报错被解决）
- 四阶段编译流程 + 每阶段「停下来看」的命令（能完整复述）
- Hello World 全警告编译并运行（实际执行，输出正常）
- Makefile 最小骨架 + `make / clean / -n / -j` 用法
- WSL 与 Ubuntu 的关系、「WSL 编译 + Windows 烧录」分工
- 交叉编译、固件转换的**概念**映射

### 还没完全懂 → 待办（按优先级排）

| # | 缺口 | 判据（为什么算没懂） | 下一步动作 |
|---|---|---|---|
| 1 | GDB 实操 | 只知道概念（断点 / 单步 / 看变量 / 调用栈），今天没实际调试过任何程序 | 用 `gcc -g` 编译 hello，跑一轮断点、单步、看变量、看调用栈 |
| 2 | 分析六件套实战 | 命令都认识，但没对真实的 `.o` / ELF 跑过并看懂输出 | 对 `hello` 和 `hello.o` 各跑一遍，重点看懂 `size` 的 text / data / bss |
| 3 | 链接脚本 linker.ld | 只知道「规定 Flash / RAM 布局」，没读过没写过 | 找一份 Hi3861 或 STM32 的 `.ld`，读懂 MEMORY（定义有哪些内存区）和 SECTIONS（决定各段放哪）两段 |
| 4 | 交叉编译实操 | 映射清楚，但没用交叉编译器真编过东西 | WSL 里装 riscv32 交叉工具链（Hi3861 对应），把 hello 编成 RISC-V ELF，用 `file` 验证架构变了 |
| 5 | 虚拟机 NAT 端口转发（低优先） | 只知道「通常不行」，没配过 | 遇到再学 |

---

## 四、自测题（明天复盘先答题，再回看正文）

1. **SSH 两道信任关**（考：纠正 1、纠正 3、K2）：A 机 `git clone git@gitee.com:...` 报 `Host key verification failed`，B 机报 `Permission denied (publickey)`——两台机器各断在信任的哪一侧？分别要改哪个文件 / 哪处配置？顺带一问：在 PowerShell 里照抄 `ssh-keygen -f ~/.ssh/id_ed25519` 为什么会翻车，正确写法是什么？
2. **编译链 + 构建**（考：K3、K4）：不查资料说出 hello.c → 可执行文件的四个阶段、每阶段产物后缀和对应 gcc 参数；其中哪一步处理 `#include` 和宏？Makefile 一条规则由什么构成、`$@` 和 `$<` 各指什么、命令行行首必须是什么缩进、`make -n` 用来干什么？
3. **底座迁移**（考：K5、K8、纠正 2）：拿到一个 Hi3861 传感器工程，`gcc` / `make` / `gdb` 分别要换成什么？调试用哪个文件、烧录用哪个文件、用什么命令转换？为什么「WSL 编译 + Windows 烧录」是推荐分工？

> AI生成
