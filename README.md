# growbuddy-media

GrowBuddy 诗词素材仓：插画场景图（webp）、逐句朗读音频（mp3）、图标（png）与音效，共约 4600 个文件、390 MB。
主仓 `growbuddy` 以 submodule 挂在 `src/renderer/public/poetry`。

- 主仓（Gitee，源）：<https://gitee.com/growbuddy/growbuddy-media>
- 本仓（GitHub，镜像）：内容在 `main` 分支
- 同步方式：`ci` 分支上的 `Mirror from Gitee` 工作流，runner 从 Gitee 全量镜像后覆盖推送。定时任务不可用（GitHub 的 cron 只读默认分支），需要时在 Actions 页面手动 Run workflow 并选择 `ci` 分支。
- 默认分支目前是 `ci`：改默认分支需要仓库管理权限，当前 Token 没有该权限，可在 Settings → General 手动改为 `main`。