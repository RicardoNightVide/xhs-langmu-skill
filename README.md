# xhs-langmu-skill

小红书专用朗姆风图片策划与生成 Skill。适用于脑科学、心理学、学习力、家庭教育等科普笔记的封面和正文图。

## 与公众号 Skill 的边界

- 本仓库只负责小红书视觉策划与图片生成，不负责公众号文章研究、写作、HTML 排版或公众号草稿箱。
- 公众号生产流程位于 [wechat-remix-pipeline](https://github.com/RicardoNightVide/wechat-remix-pipeline)。
- 公众号 Skill 不应依赖、安装或读取本仓库；两个仓库独立维护。

## 目录

```
xhs-langmu-skill/
├── SKILL.md
└── references/
    ├── style-guide.md
    └── reference-images/
        └── README.md
```

## 安装

将整个仓库目录放入豆包/Agent 可识别的 Skill 目录，并确保目录名为 `xhs-langmu-skill`。启动新任务时先读取根目录 `SKILL.md`。

## 使用

明确说明要制作小红书封面、笔记配图或图文卡片。Skill 会先规划图片组，生成一张样稿供检查，再逐张制作正文图。它不会自动发布内容。

## 参考图

历史规则提及 `ref1.png` 至 `ref5.png`，但源仓库没有实际图像文件。本仓库不会伪造或重绘原始参考图。请把你持有的原图放进 `references/reference-images/`，具体见该目录 README。

## 版权边界

只学习抽象视觉语言，不复制第三方账号的品牌标识、文案、水印、二维码或成图；不逐张复刻他人作品。
