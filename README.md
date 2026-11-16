# 思畅 AI Agent Skills

让 Claude Code、OpenCode 等编码 Agent 直接调用[思畅 AI 开发者 API](https://sichang.xyz/docs?utm_source=github&utm_medium=skills_repo)：生成图片、视频，以及 OpenAI / Anthropic 兼容的文本对话。

| Skill | 说明 |
|---|---|
| [`sichang-api`](skills/sichang-api/SKILL.md) | 鉴权、各端点、任务轮询、上传与错误处理 |

## 安装

**Claude Code 插件市场**

```text
/plugin marketplace add sichang-ai/skills
/plugin install sichang@sichang-ai
```

**skills CLI**

```bash
npx skills add sichang-ai/skills
```

**手动**：把 [`skills/sichang-api/SKILL.md`](skills/sichang-api/SKILL.md) 存成 `~/.claude/skills/sichang-api/SKILL.md`（项目内放 `.claude/skills/` 也可）。

装好后对 Agent 说「用思畅 API 生成…」即可。

## API Key

在 [sichang.xyz/settings?tab=api](https://sichang.xyz/settings?tab=api&utm_source=github&utm_medium=skills_repo) 创建，`sc_` 开头，只在创建时展示一次。不要把它写进代码仓库或日志。

## 其他文件

- [`openapi.yaml`](openapi.yaml)：OpenAPI 3.1 规范，可导入 ChatGPT 自定义 GPT 的 Actions 等工具
- 线上原址：[sichang.xyz/docs/skill.md](https://sichang.xyz/docs/skill.md) · [sichang.xyz/docs/openapi.yaml](https://sichang.xyz/docs/openapi.yaml)

使用 API 须遵守[开发者条款](https://sichang.xyz/docs/terms?utm_source=github&utm_medium=skills_repo)。

---

本仓库由思畅主仓库自动同步生成，请勿直接提交修改；问题与建议欢迎开 issue。
