# 嵌入式 Linux / OpenHarmony 学习

个人嵌入式 Linux / OpenHarmony 设备侧开发学习项目（私有仓库）。
**推进方式：用户主动发起、按次或按章节学习，不按日历、不每日打卡。**

## 目录说明

| 文件/目录 | 作用 |
|---|---|
| `学习计划.md` | 阶段路线、按次执行机制、会话协议、任务输出结构（唯一事实来源） |
| `learning-log.md` | 按「次」记录的学习日志与当前状态（唯一进度载体） |
| `device-parser/` | 贯穿主线练习项目：Linux C 设备数据解析器 |
| `source-analysis.md` | 源码分析记录（阶段 E 起维护） |
| `knowledge-base/` | 用户自行维护的技术知识条目，教练默认不读写 |

## 怎么开始一次学习

直接对 WorkBuddy 说：「开始学习」「继续」「第 N 次」「学 Makefile 这章」「复盘」。
教练会先读 `learning-log.md` 判断进度，再给本次唯一任务。

> **没发学习进度 = 本次没结束**：无论间隔多少天，下次仍接着同一任务，不自动推进。
> 复盘只在明确提出「复盘 / 总结」时进行。

## 新电脑首次配置（只需一次）

```bash
# 1. 配置 git 身份（用你自己的名字和邮箱）
git config --global user.name "Ely"
git config --global user.email "2861988016@qq.com"

# 2. 生成这台电脑的 SSH 密钥
ssh-keygen -t ed25519 -C "2861988016@qq.com" -f ~/.ssh/id_ed25519 -N ""
cat ~/.ssh/id_ed25519.pub

# 3. 把上面输出的公钥添加到 Gitee：设置 → 安全设置 → SSH 公钥

# 4. 克隆仓库（建议放在 D:\RainbowSeaLearning，两台电脑路径一致）
git clone git@gitee.com:skarkk/SHARK_ddd-Rainbow_sea.git
```

## 双机同步（每次学习）

```bash
# 开始学习前：先拉最新
git pull

# 学习完成、教练写回日志后：提交并上传
git add -A
git commit -m "第N次：做了什么"
git push
```

> 铁律：**离开一台电脑前一定先 `git push`，换到另一台先 `git pull`**，永远先 pull 后 push，就不会冲突。
> `learning-log.md` 是进度唯一载体，每次学完务必 push，另一台电脑才能读到最新进度。
