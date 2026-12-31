# 模型开发团队 · TeamAI 团队仓库

本仓库保存模型开发团队的 TeamAI 共享资源，由 [teamai-cli](https://github.com/Tencent/teamai-cli) 同步到成员的 AI 工具与平台。

## 目录结构

| 路径 | 说明 |
|---|---|
| `teamai.yaml` | 团队配置（团队标识、仓库地址、共享策略） |
| `manifest/roles.yaml` | 角色定义与资源命名空间（dev / tester / ops） |
| `manifest/projects.yaml` | 项目定义与资源命名空间（model-dev） |
| `skills/<命名空间>/<技能>/SKILL.md` | 团队技能 |
| `rules/<命名空间>/*.md` | 团队规范与检查清单 |
| `docs/<命名空间>/*.md` | 团队文档 |
| `members/` | 成员档案（由 teamai 维护） |

## 常用命令

```bash
teamai pull                        # 拉取团队资源并投递到本地 AI 工具
teamai list                        # 查看团队资源清单
teamai roles list                  # 查看角色与当前角色
teamai projects list               # 查看项目
```
