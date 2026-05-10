# video-transcribe-summarize

把 B 站 / YouTube 视频转成中文摘要的一键脚本。请只处理你有权处理的视频内容，并遵守对应平台条款。

```
URL → yt-dlp 抓元数据 + 字幕 → 没字幕走 Whisper → OpenAI 兼容 API 总结 → markdown 落盘
```

## 安装

```bash
apt install ffmpeg                          # macOS: brew install ffmpeg
pip install -r requirements.txt             # yt-dlp + openai + faster-whisper

cp .env.example .env                        # 填 OPENAI_API_KEY
set -a; source .env; set +a
```

## 用

```bash
# B 站(直连)
python transcribe.py "https://www.bilibili.com/video/BV1xxxxxxxxx/"

# YouTube(国内/国内 VPS 必须挂代理)
python transcribe.py "https://www.youtube.com/watch?v=xxx" --proxy http://127.0.0.1:7890

# 跳过 LLM 总结,只要 transcript
python transcribe.py "<url>" --no-summary

# 即使有字幕也强制走 Whisper
python transcribe.py "<url>" --force-whisper --whisper-lang zh
```

输出在 `./out/<id>/` 下：`*.info.json` + `<id>.txt`(转录) + `summary.md`(LLM 总结) + 原始 `*.vtt` 字幕(如果有)。

## 文档

- [SKILL.md](SKILL.md) — 完整流程、平台差异速查、踩坑总结。也可作为 [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) 直接放到 `~/.claude/skills/video-transcribe-summarize/` 让 Claude Code 自动调用。
- [examples/](examples/) — 脱敏样例输出(转录 + 总结)。

## LLM 端点

只要是 OpenAI Chat Completions 协议的端点都能用,把 `OPENAI_BASE_URL` / `MODEL` 改掉即可:

| 提供商 | OPENAI_BASE_URL | MODEL 例 |
|---|---|---|
| OpenAI | `https://api.openai.com/v1` | `gpt-4o-mini` |
| DeepSeek | `https://api.deepseek.com/v1` | `deepseek-chat` |
| OpenRouter | `https://openrouter.ai/api/v1` | `anthropic/claude-3.5-sonnet` |
| 自建 OneAPI / vLLM | `http://your-host:port/v1` | 视部署而定 |

## License

MIT
