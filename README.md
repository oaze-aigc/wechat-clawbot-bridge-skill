<div align="center">

<img src="assets/banner.png" alt="微信 ClawBot 桥接 Skill — wechat_clawbot_bridge by oaze-aigc 小羊" width="100%" />

# 💬 微信 ClawBot 桥接 Skill

**通过官方 ClawBot 把 Muse 接进个人微信：能聊天、能推送、只认号主。**

![触发词](https://img.shields.io/badge/触发词-帮我接微信%20ClawBot-1f6feb?style=for-the-badge)
![Muse](https://img.shields.io/badge/Muse-Skill-8957e5?style=for-the-badge)
![License](https://img.shields.io/github/license/oaze-aigc/wechat-clawbot-bridge-skill?style=for-the-badge&color=07c160)
![Stars](https://img.shields.io/github/stars/oaze-aigc/wechat-clawbot-bridge-skill?style=for-the-badge&color=f0b429)

</div>

---

## 这是什么

- 架构一图说清：桥接守护进程 + 入站 hook + 出站回执
- owner-only 白名单，他人消息不当指令
- 文本/图片/视频/文件双向，语音走 mp3
- context 过期、掉线、慢回复的已知限制与对策

完整流程、边界与验收清单见 [`SKILL.md`](SKILL.md)，模板见 [`examples/acceptance-checklist.md`](examples/acceptance-checklist.md)。

## 安装

把仓库链接发给你的 Muse，说一句：

> 学这个 skill：https://github.com/oaze-aigc/wechat-clawbot-bridge-skill

或手动安装：

```bash
git clone https://github.com/oaze-aigc/wechat-clawbot-bridge-skill.git
cp -r wechat-clawbot-bridge-skill ~/workspace/custom-skills/wechat_clawbot_bridge
```

## 使用

装好后直接说触发词：

> **帮我接微信 ClawBot**

## 边界（实话版）

- 只走官方 ClawBot/iLink，不用逆向协议或外挂
- 凭据进安全存储，不进聊天和文件
- 没拿到发送回执不宣称送达

## 作者

小羊（[@oaze-aigc](https://github.com/oaze-aigc)）· 武汉 AIGC 创作者 · 慢慢做，认真做 🐑

MIT License，欢迎 Star / Fork / 提 Issue。
