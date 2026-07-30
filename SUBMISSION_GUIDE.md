# Pollinations 应用提交指南

本文档指导如何将 Video Translator Agent 提交到 Pollinations 社区展示目录，以完成 Quest 任务并赚取 Pollen。

## 前置要求

1. **GitHub 账号**（已注册）
2. **Pollinations 账号**（使用 GitHub 登录 [enter.pollinations.ai](https://enter.pollinations.ai/)）
3. **达到 Seed Tier** 或更高等级
4. **应用可公开访问**（有 live demo URL）

## 提交步骤

### 第一步：部署应用

确保应用有一个可公开访问的 URL。推荐方案：

**方案 A：Cloudflare Pages（免费）**
```bash
npm run build
# 将 dist/ 目录部署到 Cloudflare Pages
```

**方案 B：Vercel（免费）**
```bash
npm i -g vercel
vercel --prod
```

**方案 C：GitHub Pages**
```bash
# 修改 vite.config.js 中的 base 为 '/your-repo-name/'
npm run build
# 推送 dist 到 gh-pages 分支
```

**方案 D：Pollinations 自动部署（如果合并到主仓库）**
按照 [apps/README.md](https://github.com/pollinations/pollinations/blob/main/apps/README.md) 的规范，将应用放入 `apps/video-translator-agent/` 目录并提交 PR。

### 第二步：创建 App Key（用于 BYOP 和收益）

1. 访问 [enter.pollinations.ai/keys](https://enter.pollinations.ai/keys)
2. 点击 **Create New App Key**
3. 填写：
   - **Name**: `Video Translator Agent`
   - **Redirect URI**: 你的应用回调地址（如 `https://your-domain.com/` 或 `http://localhost/callback`）
   - **开启 Earnings**: 勾选收益选项
4. 保存得到的 `pk_...` 密钥

### 第三步：更新应用中的默认 App Key

在 `src/App.jsx` 中，将默认的 App Key 替换为你自己的：

```javascript
const [appKey, setAppKey] = useState('pk_your_actual_key_here')
```

或者保持用户输入模式，在 README 中说明如何配置。

### 第四步：提交到展示目录

1. 访问 [Submit App Issue 模板](https://github.com/pollinations/pollinations/issues/new?template=app-submission.yml)
2. 填写表单：

| 字段 | 填写内容 |
|------|----------|
| **App Name** | Video Translator Agent |
| **App Description** | AI-powered short video voice and subtitle auto-translation. Extract audio, transcribe with Whisper, translate subtitles with LLM, and synthesize translated voice using Pollinations API. Supports 16 languages. |
| **App URL** | 你的 live demo URL |
| **GitHub Repository** | 你的公开仓库 URL |
| **App Category** | `Tool` 或 `Media` |
| **App Language** | `zh` |
| **Discord Username** | （可选）你的 Discord 用户名 |

3. 确保仓库包含清晰的 README.md，说明应用功能、使用的 Pollinations API、以及如何本地运行
4. 确保应用中有 "Powered by Pollinations" 标识（已在 footer 添加）

### 第五步：等待审核

- 自动机器人会检查基本要求（已注册、非重复、有 Pollinations 标识）
- 维护者会进行人工审核
- 审核通过后，应用会出现在 [pollinations.ai/apps](https://pollinations.ai/apps)
- 你的账户等级会自动提升到 **Flower Tier**

## 赚取 Pollen 的方式

### 1. App Listed Quest
应用被批准列入目录后，自动完成此 Quest，获得 Pollen 奖励并升级到 Flower Tier。

### 2. BYOP 使用收益
用户通过你的应用使用 Pollinations API 时：
- 基础费用：1.00 Pollen
- 用户支付：1.25 Pollen
- 你获得：0.25 Pollen（25% 分成）

### 3. 活跃应用奖励
保持应用活跃可获得额外 Pollen 奖励（根据平台 Quest 更新）。

### 4. 参与社区
- 在 Discord 分享你的应用
- 参与 Quest 任务
- 为 Pollinations 开源项目贡献代码

## 提交检查清单

- [ ] 应用可正常访问，无 404 或错误
- [ ] 明确使用了 Pollinations API（转录、翻译、TTS）
- [ ] 包含 "Powered by Pollinations" 或 "Built with Pollinations" 标识
- [ ] 开源仓库包含 README.md
- [ ] 已在 enter.pollinations.ai 注册
- [ ] 达到 Seed Tier 或以上
- [ ] 应用有明确的单一用途（视频翻译）
- [ ] UI 简洁可用
- [ ] 无恶意内容或误导性声明

## 常见问题

**Q: 应用必须开源吗？**
A: 是的，社区应用提交需要有公开的 GitHub 仓库。

**Q: 必须使用 BYOP 吗？**
A: 不是强制的，但使用 BYOP 可以让用户支付他们自己的 Pollen，同时你获得收益分成。

**Q: 可以同时使用 dev key 和 BYOP 吗？**
A: 可以。本应用优先使用用户授权的 BYOP key，如果没有则 fallback 到开发者配置的 dev key。

**Q: 审核需要多久？**
A: 通常几天到一周，取决于维护者的时间安排。

## 参考链接

- [Pollinations App Submission Criteria](https://github.com/pollinations/pollinations/blob/main/apps/README.md#submission-criteria)
- [BYOP Guide](https://github.com/pollinations/pollinations/blob/main/BRING_YOUR_OWN_POLLEN.md)
- [Pollinations API Docs](https://gen.pollinations.ai/docs)
- [Community Showcase](https://pollinations.ai/apps)