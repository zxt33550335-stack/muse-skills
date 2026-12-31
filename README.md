# muse-skills

存放和分享 Muse skill 的仓库，由 Chow 和小缪一起维护。

A collection of skills for Muse, maintained by Chow and 小缪.

## 目录结构

每个 skill 一个文件夹，放在 `skills/` 下：

```text
skills/
  <skill-name>/
    SKILL.md      # skill 说明与使用方法
    ...           # 脚本、参考资料等
```

## Skill 列表

- [muse-xkit](skills/muse-xkit/) — 免登录只读 X（推特）：读帖、评论、时间线、五语搜索、趋势榜与中文平台热榜（来自 Jonnyhlkw/muse-xkit，MIT 许可证；查询发往第三方公开通道，付费通道默认关闭）
- [colab-operator](skills/colab-operator/) — 用 `colab` CLI 操作 Google Colab：开 CPU/GPU/TPU 会话、远程跑 Python/notebook、传文件（来自 Google 官方 googlecolab/google-colab-cli，Apache-2.0 许可证；`colab` CLI 需另行安装，使用前需 Google 账号授权，开会话消耗 Colab 计算单元）
- [ui-ux-pro-max](skills/ui-ux-pro-max/) — UI/UX 设计知识库：风格、配色、字体、UX 指南与多技术栈规范，可本地搜索生成设计系统（来自 nextlevelbuilder/ui-ux-pro-max-skill，仅收录核心 skill，MIT 许可证）
- [lieflat-less-ai-tone](skills/lieflat-less-ai-tone/) — 中文成稿去 AI 味：检测报告、确认后小幅改写、复测对比（来自 larashero3-dotcom/lieflat-less-ai-tone，CC BY-NC 4.0，非商用）
- [muse-active-learning](skills/muse-active-learning/) — 卡住时先查记忆、再主动搜索学习，验收后沉淀为方法（来自 shuo4476-ship-it/muse-active-learning，想法源自 @HoneyBiu，MIT 许可证）
- [find-skills](skills/find-skills/) — 发现、评估和安装 agent skill（改编自 Vercel 官方同名 skill，MIT 许可证，见文件夹内说明）

## 正在使用的第三方 Skill

以下 skill 不是本仓库作者的作品，列在这里仅作记录和致谢，代码请到原仓库获取：

- [muse-wechat-ilink-skill](https://github.com/samirlindskog538-web/muse-wechat-ilink-skill) — 把 Muse 接入微信（iLink 桥）

## 安装方法

把某个 skill 文件夹复制到 Muse 的自定义 skill 目录（`~/workspace/custom-skills/`），
然后让 Muse 读取其中的 `SKILL.md` 并按说明完成安装即可。
安装前请先审查 skill 的内容，确认它只做它声称的事情。

## 许可证

除非单个 skill 文件夹内另有说明，本仓库内容采用 MIT 许可证。
