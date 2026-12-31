# NOTICE

本文件夹内的 `colab-operator` skill 来自 Google 官方仓库
[googlecolab/google-colab-cli](https://github.com/googlecolab/google-colab-cli)
的 `skills/colab-operator/` 目录，审查提交
`8ba63ff1702dc15a7ac47bf68d187ca826f1d9b7`。

- 许可证：Apache License 2.0，见本文件夹内 `LICENSE`。
- `SKILL.md` 正文为上游原文，仅在 frontmatter 后增加了来源说明与
  「Muse 适配说明」一段（本地 CLI 路径、授权与计算单元使用边界）。
- 本 skill 只是操作说明；真正干活的 `colab` 命令行工具需另行安装
  （`uv tool install google-colab-cli` 或 `pip install google-colab-cli`），
  使用前需完成 Google 账号授权，开会话会消耗 Colab 计算单元。
