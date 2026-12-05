# FFmpeg-Mirror

FFmpeg 官方（ffmpeg.org）**只发布源码，不发布 Windows 二进制**。Windows 上的 `ffmpeg.exe` 都来自第三方构建。
本仓库只做一件事：**把 gyan.dev 的 FFmpeg Windows x64 正式版镜像/转存到本仓库的 Release**，
方便国内在不翻墙、不直连 gyan 的情况下，通过 GitHub + 多线程代理稳定下载。

**本仓库不编译、不修改 FFmpeg**，只下载官方构建产物、校验后转发。

## 发布物

| 文件 | 说明 |
|---|---|
| `ffmpeg-win-x64.7z` | 解压得到 `ffmpeg-<版本>-full_build\`（`bin/` `doc/` `presets/`），内含 `ffmpeg` / `ffplay` / `ffprobe`（静态 GPL 构建） |
| `ffmpeg-win-x64.7z.sha256` | 对应的 SHA-256 |

固定文件名 → 稳定直链（永远是“最新那版”）：

```
https://github.com/<owner>/FFmpeg-Mirror/releases/latest/download/ffmpeg-win-x64.7z
```

要某个具体版本，看 tag：`v<版本>`（如 `v9.1`），或
`https://github.com/<owner>/FFmpeg-Mirror/releases/download/v9.1/ffmpeg-win-x64.7z`。

## 跟随上游

| 触发 | 行为 |
|---|---|
| `schedule`（`0 0 * * *`，00:00 UTC = **每天北京时间 08:00**） | 查 gyan `release-version` 拿到最新正式版号；本仓库没有对应 release 才下载并发布 |
| `workflow_dispatch` | 可手填版本（如 `9.1`）重跑 |

- 只跟**正式版**（如 9.1、9.2…），不跟 nightly，版本号干净、可复现。
- 每次发布都会用 gyan 公布的 `ffmpeg-<版本>-full_build.7z.sha256` 校验，再生成**本仓库自己的** SHA-256。

## 目录

| 路径 | 作用 |
|---|---|
| `.github/workflows/build.yml` | resolve（查版本）→ mirror（下载+校验）→ publish（发 release） |
| `README.md` | 本文件 |

除此之外不需要任何文件——没有源码、没有编译脚本、没有资源。

## 许可与来源（重要）

- 二进制来自 **gyan.dev** 的 FFmpeg Windows 构建，按 **GPLv3** 分发；版权归 FFmpeg 项目。
- 每个 Release 的说明里都附了 **GPL 对应源码**链接（`https://ffmpeg.org/releases/ffmpeg-<版本>.tar.xz`）与构建来源页，
  以满足再分发时的源码可得性要求。
- 本仓库自身的 `build.yml` / `README.md` 属于配置与说明文件，不构成对 FFmpeg 的再授权。
