# 重建历史版本的 Release 产物

上游主仓库停更后，本镜像仓库自行重建了全部历史版本的构建产物。本文件记录做法，便于再次执行。

## 机制

`.github/workflows/release.yml` 由 `release: types: [published]` 触发：为该 tag 构建 Chrome / Firefox / Edge / Safari 扩展包并作为 release 附件上传。
0.15.0 起另有一个 macOS 复用工作流产出 `Safari-macOS-universal.zip`。

因此「重建」= 为每个 tag 创建一个已发布（published）的 release，而不是手动跑 job。`release` 事件由个人 OAuth token（`gh release create`）触发才会真正唤醒工作流，用 `GITHUB_TOKEN` 创建不会触发。

## 前置条件

1. **工作流权限**：仓库 `Settings → Actions → General` 的默认工作流权限需为 read-write（0.1.0–0.1.3 的旧版工作流没写 `permissions`，只能依赖默认值）。
2. **`PEM_KEY` secret**：0.3.5–0.14.x 的 release 工作流含「Create Chrome CRX」步骤，需要 RSA 私钥（PEM）。缺失时步骤报 `Input required and not supplied: privateKey`，job 失败，其后的 Firefox/Edge/Safari 步骤不再执行。

## 操作

对 `git tag --sort=creatordate` 的每个 tag 顺序执行：

```bash
gh release create "$tag" --verify-tag --title "$tag" --generate-notes
```

含 `rc`/`beta`/`alpha` 的 tag 追加 `--prerelease`。并发 3 个即可，`ubuntu-latest` 上单版本约 2–4 分钟。

失败后修复成因，`gh release delete <tag> --yes` 再重跑 `gh release create`；release 删除不会删 tag。

## 校验

- `git tag` 与 release 必须一一对应（当前 85 个 tag / 85 个 release）。
- 每个 release 至少含 3 个平台包；0.15.0 起的 4 个版本还应含 `Safari-macOS-universal.zip`；0.1.x 含 `SourceCodeUseThisOne.zip`，0.3.5–0.14.x 含 `Chrome`（.crx）。
- 最新版本标记 `--latest`。

## 已知差异

重建产物按当前工具链编译，大小与原始附件不会逐字节一致；`Chrome`（.crx）使用本仓库自行生成的签名密钥，扩展 ID 与原商店包不同。
