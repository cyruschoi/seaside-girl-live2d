# Seaside Girl Live2D · 海邊少女

![Preview](preview.png)

Original AI-generated photorealistic Live2D character for [LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio): black turtleneck, pleated skirt and purple-white striped knee socks, split into **51 parts** with blink, lip-sync, hair and skirt physics.

原創 AI 生成真人寫實 Live2D 角色：黑色高領、百褶裙、紫白條紋及膝襪，拆成 **51 件部件**，支援眨眼、口型、髮絲同裙襬物理。

## Play · 開嚟玩

https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=cyruschoi/seaside-girl-live2d

Open the link, then use the expression panel, drag the Head Yaw / Eye Open / Mouth Open sliders, or start webcam face tracking.

開上面條 link，之後用表情面板、拉 Head Yaw／Eye Open／Mouth Open 參數，或者開 webcam 面捕。

## Run locally · 本地跑

This repo is a zero-deploy character package (`langcore.json` + `characters/seaside-girl/`), loaded remotely by the Studio via jsDelivr / GitHub Raw. To preview the files locally:

```bash
python3 -m http.server
# then open http://localhost:8000/langcore.json to check the manifest
```

呢個 repo 係 zero-deploy 角色包，Studio 會經 jsDelivr／GitHub Raw 遠端載入。

## License · 授權

All Rights Reserved. Original AI-generated character created for Cyrus; not for redistribution. See [LICENSE.md](LICENSE.md).
