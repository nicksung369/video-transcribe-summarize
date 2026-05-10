---
name: video-transcribe-summarize
description: B 站 / YouTube 视频抓取 → 字幕优先 + Whisper 兜底转录 → LLM 中文总结。一份脚本两个平台共用，差异（代理、字幕语言、wbi 签名）在文档里逐项标注。
type: workflow
user-invocable: true
tags:
  - bilibili
  - youtube
  - transcribe
  - whisper
  - summarize
  - yt-dlp
---

# 视频转录 + LLM 总结（B 站 / YouTube 通用）

一份脚本两个平台共用。两个平台 80% 流程相同，差异点（代理、字幕语言、Whisper 语言、列表抓取签名）在文档里都用 **B 站 / YouTube** 小节单独标出。

## 五分钟跑通

```bash
# 1. 系统依赖
apt install ffmpeg                                    # macOS: brew install ffmpeg
pip install -U yt-dlp openai faster-whisper

# 2. 配 LLM 端点（任意 OpenAI 兼容 API 都行：OpenAI / DeepSeek / 自建 OneAPI / OpenRouter ...）
cp .env.example .env
# 编辑 .env 填入 OPENAI_API_KEY，可选改 OPENAI_BASE_URL / MODEL
set -a; source .env; set +a

# 3. B 站（直连）
python transcribe.py "https://www.bilibili.com/video/BV1xxxxxxxxx/"

# 4. YouTube（国内 / 国内 VPS 必须挂代理）
python transcribe.py "https://www.youtube.com/watch?v=xxx" \
       --proxy http://127.0.0.1:7890

# 输出在 ./out/<id>/ 下：info.json + transcript.txt + summary.md
```

> 没装 `faster-whisper` 也可以，脚本会降级到 `whisper.cpp` 命令行（需要自己编译并设
> `WHISPER_CPP_BIN` / `WHISPER_CPP_MODEL` 两个环境变量）。

## 何时使用

- 监控某 UP 主 / YouTube 频道新视频
- 把单条视频转成 markdown 笔记 / TG 推送 / 文章素材
- 用户说"看一下 xxx 最新视频讲了啥"

## 输入

| 参数 | 例子 |
|---|---|
| `$URL` | `https://www.bilibili.com/video/BV1...` 或 `https://www.youtube.com/watch?v=...` |
| `$LANG` | Whisper 语言提示：`zh` / `en` / `ja` / `auto` |
| `$OUTPUT` | 落盘根目录，默认 `./out/<id>/` |

平台由脚本根据 URL 自动识别，不需要单独指定。

## 前置条件

- `yt-dlp`：`pip install -U yt-dlp`（B 站和 YouTube 都用同一个）
- `ffmpeg`：`apt install ffmpeg`
- 字幕兜底转录二选一：
  - `whisper.cpp`（CPU 也能跑，模型文件 `ggml-large-v3.bin`）
  - `pip install faster-whisper`（推荐 CPU/int8，省内存）
- LLM 调用任何 OpenAI 兼容端点都行（`OPENAI_API_KEY` + `OPENAI_BASE_URL`）

## 标准管道（4 步）

### Step 1 — 抓元数据 + 字幕

```bash
# 公共参数
COMMON_OPTS=(--skip-download --write-info-json --write-auto-sub --write-sub
             --convert-subs vtt -o "%(id)s/%(id)s")

# YouTube：海外站，要走代理
yt-dlp "${COMMON_OPTS[@]}" --sub-lang "zh.*,en.*,ja.*" \
       --proxy http://127.0.0.1:7891 "$URL"

# B 站：直连反而更稳，不要挂代理
yt-dlp "${COMMON_OPTS[@]}" --sub-lang "zh.*,ai-zh" "$URL"
```

输出：`<id>/<id>.info.json` + 0~N 个 `<id>/<id>.<lang>.vtt`。

> **B 站 wbi 签名**：抓 UP 主**视频列表**（不是单条视频）需要 wbi 签名，2024 年后简单 GET `space/wbi/arc/search` 会 -403。单条 URL 走 yt-dlp 没问题；列表抓取用 yt-dlp `--flat-playlist` 即可绕过签名问题。如果需要走原生 API，参考 [SocialSisterYi/bilibili-API-collect](https://github.com/SocialSisterYi/bilibili-API-collect) 的 wbi 签名实现。

### Step 2 — 字幕优先，没字幕走 Whisper

```bash
ID=$(yt-dlp --get-id "$URL")
SUBS=$(ls "$ID"/*.vtt 2>/dev/null | head -1)

if [ -n "$SUBS" ]; then
  # vtt → 纯文本（去时间戳 + 去重连续行）
  python3 -c "
import re
text = open('$SUBS').read()
seen = []
for l in text.split('\n'):
    l = l.strip()
    if not l or l.startswith('WEBVTT') or '-->' in l:
        continue
    if re.match(r'^\d+\$|^\d{2}:\d{2}', l):
        continue
    if seen and seen[-1] == l:
        continue
    seen.append(l)
print(' '.join(seen))
" > "$ID/$ID.txt"
else
  # 没字幕：下音频 + Whisper
  yt-dlp -x --audio-format mp3 --audio-quality 0 \
         -o "$ID/$ID.%(ext)s" "$URL"
  # 注：YouTube 这步也要加 --proxy http://127.0.0.1:7891

  # whisper.cpp（B 站中文必须 -l zh，否则常被识别成日语）
  ~/whisper.cpp/main -m ~/whisper.cpp/models/ggml-large-v3.bin \
                     -l "$LANG" -otxt -f "$ID/$ID.mp3"
  mv "$ID/$ID.mp3.txt" "$ID/$ID.txt"
fi
```

### Step 3 — LLM 中文总结

```python
import os, json
from pathlib import Path
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["OPENAI_API_KEY"],
    base_url=os.environ.get("OPENAI_BASE_URL", "https://api.openai.com/v1"),
)

video_id = "BV1xxxxxxxxx"
info = json.loads(Path(f"{video_id}/{video_id}.info.json").read_text())
title = info.get("title", "")
uploader = info.get("uploader", "")
transcript = Path(f"{video_id}/{video_id}.txt").read_text()

PROMPT = f"""你是视频内容摘要助手。给以下视频做中文总结。

UP 主 / 频道：{uploader}
视频标题：{title}
视频转录全文：
{transcript[:8000]}

输出要求：
- 3-5 个 bullet 核心观点
- 关键数字 / 价位 / 币种 / 工具名 用 **bold** 标记
- 最后一行：作者立场（看多 / 看空 / 中性 / 教程类不评 + 一句理由）
- 如果是带货 / 推销 / 拉新性质，明确点出
"""

resp = client.chat.completions.create(
    model=os.environ.get("MODEL", "gpt-4o-mini"),
    messages=[{"role": "user", "content": PROMPT}],
    temperature=0.3,
    stream=True,
)
chunks = []
for evt in resp:
    delta = evt.choices[0].delta.content or ""
    chunks.append(delta)
summary = "".join(chunks)
```

> **prompt 含动态值（日期 / 币种 / 数字）必须用变量注入，不要让模型脑补**。常见翻车：默认 `今天是 X 月 X 日`、价格、币种名单、TOP-N 列表全部写死在 prompt 里靠模型"知道"，结果模型用训练集时间或编造内容覆盖。

### Step 4 — 落盘

```python
out = Path(f"out/{video_id}/summary.md")
out.parent.mkdir(parents=True, exist_ok=True)
out.write_text(f"""# {title}

- 来源：{info.get('webpage_url')}
- UP 主：{uploader}
- 时长：{info.get('duration_string')}

## 总结

{summary}
""")
```

## 一键脚本

`transcribe.py` 把上面四步串成一个独立脚本：

```bash
export OPENAI_API_KEY=<your-api-key>
export OPENAI_BASE_URL=https://api.openai.com/v1   # 或任意兼容端点
export MODEL=gpt-4o-mini

# B 站
python transcribe.py "https://www.bilibili.com/video/BV1xxxxxxxxx/"

# YouTube + 走代理 + 强制 Whisper（不用字幕）
python transcribe.py "https://www.youtube.com/watch?v=xxx" \
       --proxy http://127.0.0.1:7891 --force-whisper
```

输出结构：

```
out/<id>/
├── <id>.info.json
├── <id>.txt              # 转录纯文本
├── <id>.<lang>.vtt       # 原始字幕（如果有）
└── summary.md            # LLM 总结
```

## 平台差异速查

| 项目 | B 站 | YouTube |
|---|---|---|
| 代理 | **不要** 挂代理（直连最稳） | **必须** 走海外节点（mihomo / clash） |
| 字幕字段 | `ai-zh`（自动）/ `zh-CN`（人工）| `zh.*` / `en.*` / `ja.*` |
| Whisper 语言 | **强制 `-l zh`**（auto 常误识成日语） | `auto` 通常没问题 |
| UP 主 / 频道列表抓取 | 需 wbi 签名（或 yt-dlp `--flat-playlist`）| `yt-dlp --get-id "https://youtube.com/@handle"` |
| 单条视频抓取 | yt-dlp 直接吃 BV 号 URL | yt-dlp 直接吃 watch URL |

## 重要坑

- **字幕优先于 Whisper**：自动字幕 90% 够用，跳过转录省 GPU/CPU 时间，也少一道误识别风险。
- **B 站 Whisper 必须 `-l zh`**：踩过坑，`auto` 在加密 / 数码内容里经常误识别成日语，整段乱码。
- **YouTube 直连必失败**：本机 / 国内 VPS 直连 youtube 100% 卡到 yt-dlp 报 403。走 `JP-Main` 类住宅 / 数据中心节点。HK 类节点 2026-04 起经常被风控。
- **LLM 调用一律 `stream=True`**：长 transcript 容易超时，stream 既能避免 504，也方便 SSE 聚合或边出边写。
- **transcript 截断到 8000 字以内**：再长 LLM 也吃不完且容易丢前面，超长视频先 chunk 再 map-reduce。
- **state 拆平台**：长跑监控时 `state_youtube.json` / `state_bilibili.json` 拆开，不要用一个 `state.json` 同时存两个平台的进度——多 cron 并发写同一个 JSON 必然 race，互相覆盖丢更新。
- **TG 推送动态内容必须 escape**：summary 里有 `<` / `&` 等字符，HTML mode 下不 escape 整条消息会被 TG 拒收且静默丢失。
- **测试脚本不要直接调真发布 API**：探测发布类接口必须先 `--dry-run`，不要靠 try/except 兜底。

## 添加新源时

1. **B 站 UP 主**：拿 `mid`（`space.bilibili.com/<mid>`），加进 `up_list`，**不要改数据结构**
2. **YouTube 频道**：`yt-dlp --get-id "https://youtube.com/@handle"` → `UC...`，加进 `channel_list`
3. **白名单别加错名**：B 站和 YouTube 上经常有名字高度相近的不同账号，加之前先核对 mid / channel id 而不是只看显示名

## 长跑监控的部署形态参考

如果你要把这个 skill 改造成「监控某 UP 主 / 频道新视频自动总结」的常驻服务，参考形态：

```
cron 每 2h
  → 拉 UP 主 / 频道最新 N 条视频列表
  → 对比 state_<platform>.json，挑出新视频
  → 对每条新视频跑 transcribe.py
  → 把 summary.md 推到 TG bot / Slack / 邮件 / 自建 web
  → 更新 state_<platform>.json
```

部署位置任选：本机 cron、海外 VPS、容器化在 Fly.io / Railway 上、或 GitHub Actions 定时任务都行。
**唯一硬约束**：YouTube 监控必须落在能访问 YouTube 的网络出口（国内 VPS 不行）；B 站监控反过来，海外 VPS 偶尔会被风控。

## 示例输出

`examples/bilibili-gemini-pi-cert/` 是一条脱敏后的 B 站样例产物：
- `meta.yaml` — 元数据
- `transcript.txt` — Whisper 原始转录（未人工纠正，可见模型常见错误）
- `summary.md` — LLM 总结成稿（节选）
