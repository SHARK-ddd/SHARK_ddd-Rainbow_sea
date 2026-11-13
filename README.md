# 嵌入式 Linux / OpenHarmony 六周学习

个人嵌入式 Linux / OpenHarmony 设备侧开发学习项目（私有仓库）。

## 目录说明

| 文件/目录 | 作用 |
|---|---|
| `学习计划.md` | 六周学习路线、每日执行机制、任务输出结构（唯一事实来源） |
| `learning-log.md` | 每日学习日志与进度（唯一进度载体，每天更新） |
| `device-parser/` | 贯穿前两周的练习项目：Linux C 设备数据解析器 |
| `source-analysis.md` | 源码分析记录（第 5 周起维护） |

## 新电脑首次配置（只需一次）

```bash
# 1. 配置 git 身份（用你自己的名字和邮箱）
git config --global user.name "Ely"
git config --global user.email "2861988016@qq.com"

# 2. 生成这台电脑的 SSH 密钥
ssh-keygen -t ed25519 -C "2861988016@qq.com" -f ~/.ssh/id_ed25519 -N ""
cat ~/.ssh/id_ed25519.pub

# 3. 把上面输出的公钥添加到 Gitee：设置 → 安全设置 → SSH 公钥

# 4. 克隆仓库
git clone git@gitee.com:skarkk/SHARK_ddd-Rainbow_sea.git
```

## 双机同步（每天）

```bash
# 开始学习前：先拉最新
git pull

# 学习完成后：提交并上传
git add -A
git commit -m "第X天：做了什么"
git push
```

> 铁律：**离开一台电脑前一定先 `git push`，换到另一台先 `git pull`**，永远先 pull 后 push，就不会冲突。
> `learning-log.md` 是进度唯一载体，每天学完务必 push，另一台电脑才能读到最新进度。
