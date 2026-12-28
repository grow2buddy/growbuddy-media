# growbuddy-media

GrowBuddy 运行时大素材：古诗词插画、逐句场景图、整首与逐句朗读音频、音效与图标。

主仓 `growbuddy` 通过 git submodule 把本仓挂在 `src/renderer/public/poetry`，
打包时随 `public/` 一起进安装包。素材由 `scripts/copy-poetry-assets.mjs` 从「故事猫」生成。

- 代码仓：<https://gitee.com/growbuddy/growbuddy>
- 文档仓：<https://gitee.com/growbuddy/growbuddy-docs>
