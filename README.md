# muse-skills — 共享技能库

001特工主控体系的共享技能库：所有 Muse 和子任务装同一套技能，做法统一，不各写各的。

## 安装

```bash
npx skills add <owner>/<repo>@<技能名>
```

仓库：`zzy912/muse-skills`（公开库，所有 Muse 和子任务共用）。

## 技能

| 技能 | 一句话 | 安装命令 |
|---|---|---|
| browser_environment_choice | 登录或人机验证前先选对浏览器环境（云端 Env 2 还是用户电脑 Chrome），别让被标记的 IP 烧掉重试。 | `npx skills add zzy912/muse-skills@browser_environment_choice` |
| editor-brain | 剪辑师大脑：做片子前先读判断原则，做完把验证过的经验写回去。 | `npx skills add zzy912/muse-skills@editor-brain` |
| free_quota_registration | 批量注册领免费模型额度，先在控制台核实额度再记，登录不重复要密码。 | `npx skills add zzy912/muse-skills@free_quota_registration` |
| short-drama-master | AI 短剧创作全流程：先锁资产再批量出片，少返工。 | `npx skills add zzy912/muse-skills@short-drama-master` |
| storyboard_delivery | 多镜分镜按 JSON 交付，锁定人物场景、复用已有资产，只做到授权的那一步。 | `npx skills add zzy912/muse-skills@storyboard_delivery` |

## 注意

- editor-brain 的 SKILL.md 引用 `~/workspace/editor-brain/` 下的 BRAIN.md、CURRICULUM.md、EVOLUTION-LOG.md，那些文件在仓库外面，装完技能后须保证这些路径存在，否则按实际路径改引用。
- 加技能：新技能一个目录，里面放 SKILL.md，改这份 README 加一行。
