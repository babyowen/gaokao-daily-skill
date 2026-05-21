# 高考每日情报（gaokao-daily）🎓

一个 OpenClaw agent skill，每日自动采集高考相关新闻，为江苏2026考生生成信息日报和深度分析。

## 功能

- **多维度搜索**：按固定关键词、关注高校、中外合办、专业方向、月份动态等多个维度搜索
- **搜索关键词自优化**：每次运行后评估关键词效果，自动调整搜索策略
- **录取数据追踪**：逐校对比去年录取位次、招生人数、专业组变化
- **多源交叉验证**：官方源优先，自媒体信息必须多源核实
- **高考天气查询**：距离高考不同天数采用不同精度的天气查询

## 使用方式

将此目录复制到目标 OpenClaw agent 的 skills 目录下，配置 cron 定时触发即可。

### 文件结构

```
gaokao-daily/
├── SKILL.md                       # 主技能文件
├── README.md                      # 本文件
├── .gitignore                     # Git 忽略规则
├── search-optimization-log.md     # 搜索关键词优化日志
├── watchlist.md                   # 关注高校名单（可编辑）
├── knowledge/
│   └── student-profile.md         # 考生档案
└── memory/
    ├── YYYY-MM-DD.md              # 每日日报存档
    ├── YYYY-MM-DD-analysis.md     # 深度分析存档
    └── admission-data.md          # 录取数据积累
```

## 前置依赖

- 搜索能力（Brave Search 或类似后端）
- web_fetch 能力（或 jina-reader 备用）
- OpenClaw cron 定时任务系统
- message 工具（飞书发送）

## 自定义配置

- **关注学校**：编辑 `watchlist.md`
- **考生档案**：编辑 `knowledge/student-profile.md`
