# 嵌入式 Linux / OpenHarmony 六周学习

个人嵌入式 Linux / OpenHarmony 设备侧开发学习项目（私有仓库）。

## 目录说明

| 文件/目录 | 作用 |
|---|---|
| `学习计划.md` | 六周学习路线、每日执行机制、任务输出结构（唯一事实来源） |
| `learning-log.md` | 每日学习日志与进度（唯一进度载体，每天更新） |
| `device-parser/` | 贯穿前两周的练习项目：Linux C 设备数据解析器 |
| `source-analysis.md` | 源码分析记录（第 5 周起维护） |

## 双机同步（每天）

```bash
# 开始学习前：拉取最新
git pull

# 学习完成后：提交并上传
git add -A
git commit -m "第X天：做了什么"
git push
```

> 另注意：`learning-log.md` 是进度唯一载体，每天学完务必提交推送，另一台电脑才能看到最新进度。
