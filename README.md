# OpenClaw 任务记录

本目录用于记录 OpenClaw 项目的待完成任务和开发计划。

## 目录结构

```
.
├── README.md          # 本文件 - 项目概览
├── TODO.md            # 待完成任务列表
├── IN_PROGRESS.md     # 进行中任务
├── COMPLETED.md       # 已完成任务记录
├── tasks/             # 任务详情文件夹
│   └── TASK-XXX-*.md
└── templates/         # 任务模板
    └── task-template.md
```

## 快速导航

- [📋 查看待办任务](./TODO.md)
- [🚧 查看进行中任务](./IN_PROGRESS.md)
- [✅ 查看已完成任务](./COMPLETED.md)

## 任务状态说明

| 状态 | 说明 |
|------|------|
| 🔴 高优先级 | 需要优先处理的重要任务 |
| 🟡 中优先级 | 常规开发任务 |
| 🟢 低优先级 | 可以延后处理的任务 |
| ⏸️ 阻塞中 | 依赖其他任务完成 |

## 使用方式

1. **新增任务**: 从 [任务模板](./templates/task-template.md) 创建新任务文件
2. **更新状态**: 将任务在 TODO → IN_PROGRESS → COMPLETED 之间移动
3. **记录详情**: 在 `tasks/` 文件夹下的任务文件中记录实现细节

---

*最后更新: 2026-03-17*
