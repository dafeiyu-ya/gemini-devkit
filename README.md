# gemini-devkit

为自定义共存版 **Gemini**（包名 `ai.geminia`，基于官方 [Buddy-Further/hachimia](https://github.com/Buddy-Further/hachimia)）构建并托管配套的 Android 开发工具包（`devkit`）Release。

Public toolchain releases for the custom **Gemini** (`ai.geminia`) Android build based on [Buddy-Further/hachimia](https://github.com/Buddy-Further/hachimia).

## 说明 / Overview

- **目标包名 / Target Package**：`ai.geminia`（10 字符等长前缀改写 `com.termux` → `ai.geminia`）
- **工具包来源 / Upstream Packages**：官方 [Termux](https://termux.dev) 仓库（构建脚本与上游 [Buddy-Further/hachimia](https://github.com/Buddy-Further/hachimia/tree/main/devkit) 同步）
- **最新 Release / Latest Release**：[devkit-2026.12.07](https://github.com/dafeiyu-ya/gemini-devkit/releases/tag/devkit-2026.12.07)
- **Ed25519 验签公钥 / Public Key**：`NBfL8MAgOn8QjKt8ez1LowyMa5To/je+0CMtyQCDEhE=`
- **构建方式 / Build**：通过本仓库 GitHub Actions（[.github/workflows/devkit.yml](.github/workflows/devkit.yml)）在云端自动打包整包、模块化分块、`modules.json.sig`、`devkit.lock.json.sig`、`gwpin-ai.geminia.json` 与 `ld.so` 并发布 Release。

## 触发新版本构建 / Trigger a New Build

在 GitHub Actions 页面手动运行 `devkit` 工作流，填写：
- `target`: `ai.geminia`
- `tag`: `devkit-YYYY.MM.DD`

## 致谢 / Credits

- 上游项目：[Buddy-Further/hachimia](https://github.com/Buddy-Further/hachimia)
- 底层开源软件包：[Termux](https://termux.dev) / [termux-packages](https://github.com/termux/termux-packages)
