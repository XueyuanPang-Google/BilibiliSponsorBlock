# 在本仓库发布到 Firefox / Edge 商店

本仓库是上游 `hanydd/BilibiliSponsorBlock` 的镜像。上游停更后，商店条目（Chrome / AMO / Edge）仍归属原作者的开发者账号，本仓库没有、也不应该获取那些账号的凭据。因此这里的发布流程是**以自己的开发者账号新建条目**，与上游条目相互独立。

Chrome 暂不启用（需 $5 一次性注册费），工作流里默认已关闭。

## 已就绪

- `browser-stores` 环境已创建。
- `FIREFOX_ADDON_ID` 环境变量已设为 `{9260df38-5129-4dd7-bc1a-a00a04c7f764}`。
- `EDGE_PRODUCT_ID` 环境变量已设为 `88d4cf35-58fb-475f-839a-b370785aa3cb`。
- Firefox 清单已改用该新 ID（`manifest/firefox-manifest-extra.json`）。**必须换 ID**：AMO 中 addon ID 全局唯一，沿用上游 ID 会因「已被占用」拒绝提交。
- `publish-stores.yml` 的 Chrome 开关默认值改为 `false`，避免默认运行时报凭据缺失。

## 当前条目

| 商店 | 标识 |
| --- | --- |
| Firefox (AMO) | addon ID `{9260df38-5129-4dd7-bc1a-a00a04c7f764}` |
| Edge | Product ID `88d4cf35-58fb-475f-839a-b370785aa3cb`、Store ID `0RDCKF0P5BMP`、CRX ID `iadflbjfggbkdcacbcfphcgkamjaceip` |
| Chrome | 未发布 |

首版 0.17.2 于 2026-12-06 提交两个商店，Edge 状态为 In review（7 个工作日内答复），AMO 等待人工审核。

## 一、Firefox（AMO）

1. 注册 / 登录 <https://addons.mozilla.org/>，进入 Developer Hub。
2. 首次提交需要先上传一个包来创建条目：Developer Hub → **Submit a New Add-on** → 选择 `firefox-extension.zip` → 渠道选 **On this site**（对应 `listed`）。
   - 包内 `manifest.json` 的 `browser_specific_settings.gecko.id` 就是 `{9260df38-5129-4dd7-bc1a-a00a04c7f764}`，AMO 会用它作为 addon ID。
   - 因为已换过 ID，不会与上游冲突。
3. 生成 API 凭据：<https://addons.mozilla.org/developers/addon/api/key/> → 记录 **JWT issuer** 与 **JWT secret**。
4. 把凭据写入仓库环境（本地执行，不要贴到聊天或 Issue 里）：

   ```bash
   gh secret set FIREFOX_API_KEY    --env browser-stores --repo XueyuanPang-Google/BilibiliSponsorBlock
   gh secret set FIREFOX_API_SECRET --env browser-stores --repo XueyuanPang-Google/BilibiliSponsorBlock
   ```

   两条命令都会提示交互式输入，避免进 shell 历史。

## 二、Edge（Partner Center）

1. 用微软账号登录 <https://partner.microsoft.com/dashboard/microsoftedge/>。
2. **New extension** → 上传 `edge-extension.zip` 建立产品；审核信息按需填写。
3. 产品创建后，在产品的 **Publish API** 页获取：
   - **Product ID**（GUID）
   - **Client ID** 与 **API Key**（新生成的凭据只显示一次）
4. 写入仓库：

   ```bash
   gh variable set EDGE_PRODUCT_ID --env browser-stores --repo XueyuanPang-Google/BilibiliSponsorBlock --body '<你的 Product ID>'
   gh secret   set EDGE_CLIENT_ID   --env browser-stores --repo XueyuanPang-Google/BilibiliSponsorBlock
   gh secret   set EDGE_API_KEY     --env browser-stores --repo XueyuanPang-Google/BilibiliSponsorBlock
   ```

## 三、发布

1. `manifest/manifest.json` 的 `version` 递增并提交（商店不接受重复或降低的版本号）。
2. Actions → **Publish extension stores** → Run workflow：
   - 选 `master` 分支或对应 tag；
   - Firefox、Edge 勾选，Chrome 保持不勾。
3. 工作流先跑 lint、测试、三平台构建，校验三个 ZIP 版本号一致；然后提交两个商店。
   - Firefox：`listed` 渠道，附带 `git archive` 源码包。
   - Edge：上传后提交认证，附版本、commit 与提交说明。

构建产物（含 `chrome-extension.zip`、`firefox-extension.zip`、`firefox-source.zip`、`edge-extension.zip`、`certification-notes.txt`）保留 14 天。

## 四、校验清单

```bash
gh variable list --env browser-stores --repo XueyuanPang-Google/BilibiliSponsorBlock
gh secret   list --env browser-stores --repo XueyuanPang-Google/BilibiliSponsorBlock
```

期望：变量 `FIREFOX_ADDON_ID`、`EDGE_PRODUCT_ID`；密钥 `FIREFOX_API_KEY`、`FIREFOX_API_SECRET`、`EDGE_CLIENT_ID`、`EDGE_API_KEY`。

## 注意

- 先建条目拿到凭据，再跑工作流；工作流只更新已有条目，不会创建新条目。
- 换 ID 后新条目的用户群与上游相互独立，扩展 ID 不同，无法从上游条目平滑升级。
- 审核结果与上线时间由各商店决定。
