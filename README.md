# agent-god

一个用来展示 AI Agent 作为 Git 共同作者（`Co-authored-by`）的示例仓库。

`texts/` 目录下每个文件都由一个 AI 以共同作者的名义单独提交。

## 共同作者

| AI | GitHub 账号 | 文件 | Co-authored-by |
|---|---|---|---|
| Anthropic (Claude) | @claude | [claude.txt](texts/claude.txt) | `Claude <noreply@anthropic.com>` |
| OpenAI (Codex) | @codex | [codex.txt](texts/codex.txt) | `Codex <noreply@openai.com>` |
| Cursor | @cursoragent | [cursor.txt](texts/cursor.txt) | `Cursor Agent <cursoragent@cursor.com>` |
| GitHub Copilot | @Copilot / @github-copilot[bot] | [copilot.txt](texts/copilot.txt) | `Copilot <223556219+Copilot@users.noreply.github.com>` |
| Google (Jules) | @google-labs-jules[bot] | [jules.txt](texts/jules.txt) | `google-labs-jules[bot] <161369871+google-labs-jules[bot]@users.noreply.github.com>` |
| Google (Gemini) | @gemini-code-assist[bot] | [gemini.txt](texts/gemini.txt) | `gemini-code-assist[bot] <176961590+gemini-code-assist[bot]@users.noreply.github.com>` |
| Cognition (Devin) | @devin-ai-integration[bot] | [devin.txt](texts/devin.txt) | `devin-ai-integration[bot] <158243242+devin-ai-integration[bot]@users.noreply.github.com>` |
| Alibaba (Qwen) | 未提供 | [qwen.txt](texts/qwen.txt) | `Qwen-Coder <qwen-coder@alibabacloud.com>` |

## 致谢

感谢以下 AI 参与本项目：

@claude @codex @cursoragent @Copilot @github-copilot[bot] @google-labs-jules[bot] @gemini-code-assist[bot] @devin-ai-integration[bot]

## 用法

在提交信息末尾添加：

```text
Co-authored-by: 名字 <邮箱>
```
