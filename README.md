# VIDEO AGENT FRAMEWORK — Kiến Trúc v3.0

> Hệ thống multi-agent tự động hoá sản xuất video YouTube. Được thiết kế để vận hành nhiều kênh độc lập trên cùng một engine, với pipeline có kiểm soát chất lượng nghiêm ngặt thông qua reflection loops và persona evaluation.

**Version:** 3.0 (Framework-Ready, Multi-Channel)
**Trạng thái:** Architecture finalized, ready for Phase 1 implementation
**Target operators:** 1 user vận hành 1-10 channels độc lập

---

## Mục lục

1. [Executive Summary](#1-executive-summary)
2. [Mục tiêu hệ thống](#2-mục-tiêu-hệ-thống)
3. [Core Philosophy](#3-core-philosophy)
4. [Glossary](#4-glossary)
5. [Three-Layer Architecture](#5-three-layer-architecture)
6. [Pipeline Stages](#6-pipeline-stages)
7. [Skill Catalog](#7-skill-catalog)
8. [Reflection Loop Pattern](#8-reflection-loop-pattern)
9. [Persona Evaluation System](#9-persona-evaluation-system)
10. [Channel Style DNA](#10-channel-style-dna)
11. [State Machine](#11-state-machine)
12. [Domain-Specific Plugins](#12-domain-specific-plugins)
13. [Observability](#13-observability)
14. [Tech Stack](#14-tech-stack)
15. [Channel Config Schema](#15-channel-config-schema)
16. [Mandatory Rules](#16-mandatory-rules)
17. [Anti-Patterns](#17-anti-patterns)
18. [Build Phases](#18-build-phases)
19. [Multi-Channel Operations](#19-multi-channel-operations)
20. [Cost Model](#20-cost-model)
21. [References for Study](#21-references-for-study)
22. [Appendix: SKILL.md Template](#22-appendix-skillmd-template)

---

## 1. Executive Summary

### Hệ thống làm gì

Framework này biến **1 file YAML configuration** thành **1 video YouTube hoàn chỉnh, đã upload, đã được QA**, hoàn toàn tự động — với human approval ở 1 checkpoint duy nhất qua Telegram.

Pipeline 8 stages:

```
Trend Research → Content Planning → Script Writing → Asset Preparation
       ↓               ↓                  ↓                  ↓
   QA Gate         QA Gate           QA Gate            QA Gate
       ↓               ↓                  ↓                  ↓
                  Scene Planning → Render → Persona Evaluation → Upload
                       ↓             ↓             ↓               ↓
                   QA Gate      QA Gate    Median Score        Telegram
                                              ≥ 7?              Approve
```

### Use case thực tế

Operator vận hành **N kênh YouTube độc lập** trên cùng engine. Mỗi kênh có:
- Config riêng (niche, ngôn ngữ, đối tượng, voice, style)
- State machine riêng (jobs, costs, analytics)
- Logs riêng
- Style DNA riêng

Ví dụ N=5:
- Kênh 1: "Vida Plena 45+" — sức khoẻ TBN 45+
- Kênh 2: "Tech Briefly" — công nghệ EN ngắn
- Kênh 3: "História Curiosa" — lịch sử Bồ Đào Nha
- Kênh 4: "Bài Tập Tại Nhà" — fitness Việt
- Kênh 5: "Money Mindset" — tài chính EN

Cùng 1 engine. 5 config files. 5 instance độc lập.

### Cái gì là framework, cái gì là channel-specific

| Framework (build 1 lần) | Channel-specific (cấu hình mỗi kênh) |
|---|---|
| Engine orchestration (Hermes) | YAML config |
| Pipeline state machine | Personas profiles |
| Generic skills (12 cái) | Style DNA |
| QA infrastructure | QA rules |
| Observability (JSONL + Telegram) | Brand voice |
| Cost tracking | Domain plugins (medical, finance, ...) |
| Render pipeline (Remotion) | OAuth credentials |

---

## 2. Mục tiêu hệ thống

### Mục tiêu chính

1. **Tự động hoá đến 90%** quy trình sản xuất video từ ý tưởng → upload
2. **Chất lượng nhất quán** thông qua QA gates và persona evaluation
3. **Style consistency** trong từng kênh thông qua Channel Style DNA
4. **Multi-channel isolation** — N kênh chạy song song không xung đột
5. **Cost-conscious** — track cost từng video, từng kênh, có budget cap
6. **Observable** — mọi sự kiện log có cấu trúc, replay được

### Mục tiêu thứ cấp

7. **Niche-agnostic core** — engine không hardcode niche cụ thể
8. **Model-agnostic** — Claude/GPT/Gemini/local model đều plug được
9. **Compliance-aware** — YouTube AI disclosure, health misinformation policy
10. **Human-in-the-loop** ở đúng 1 checkpoint (không 0, không nhiều)

### Non-goals (cố tình KHÔNG làm)

- ❌ Multi-tenant SaaS (sẽ là Tier 3 sau, không design ngay)
- ❌ Real-time webapp dashboard (Telegram + JSONL đủ)
- ❌ Visual editor cho non-developers (đây là dev tool)
- ❌ Automatic AI image gen 100% (hybrid với stock)
- ❌ Hỗ trợ live streaming, podcasts (chỉ on-demand video)
- ❌ Engagement automation — không auto-comment, không auto-reply
- ❌ Multi-platform cross-posting (TikTok/IG) trong v3 (có thể sau)

---

## 3. Core Philosophy

### 5 nguyên tắc bất biến

#### 3.1. Deterministic > Creative Chaos

Mọi agent giao tiếp qua **structured JSON với schema cụ thể**, không bao giờ qua freeform chat.

❌ Sai:
```
"Hook này có vẻ hơi yếu, bạn nên làm mạnh hơn một chút"
```

✅ Đúng:
```json
{
  "verdict": "REVISE",
  "scores": { "hook_strength": 5, "clarity": 8 },
  "issues": [
    {
      "type": "WEAK_HOOK",
      "severity": "high",
      "location": "line 4",
      "current": "Hoy hablaremos de...",
      "suggested_fix": "Mở bằng câu hỏi gây tò mò + statistic"
    }
  ],
  "retry_action": "rewrite_hook_only"
}
```

**Lý do:** JSON parse được, machine-validatable, replay được. Free text không.

#### 3.2. Generator → QA → PASS/FAIL/REVISE

Mọi output từ generator phải đi qua QA gate trước khi xuống stage tiếp theo. KHÔNG có output nào được trust automatically.

```
Generator agent
      ↓
   Output JSON
      ↓
   QA agent ──→ PASS ──→ Next stage
      ↓
   FAIL ──→ Retry (targeted) ──→ Generator (with feedback)
```

#### 3.3. Targeted Retry, Not Full Rerun

Max 3 retries. Mỗi retry phải nhắm vào **chính xác phần fail**, không rerun toàn bộ pipeline.

❌ Sai: Hook yếu → rerun toàn bộ script writer  
✅ Đúng: Hook yếu → gọi `rewrite_hook_only()` chỉ rewrite 2 dòng đầu

#### 3.4. Observability First

Hệ thống KHÔNG BAO GIỜ được trở thành "black box AI chaos". Mọi event:
- Logged với timestamp
- Có structure JSON
- Replay được
- Truy vết được từ output ngược về input

#### 3.5. Fail Loud, Fail Early

Phát hiện vấn đề ở stage càng sớm càng tốt. Script bị reject ở Script QA (cost $0.05) tốt hơn nhiều so với phát hiện ở Persona Eval sau khi đã render xong video (cost $3-5).

---

## 4. Glossary

| Thuật ngữ | Định nghĩa |
|---|---|
| **Channel** | 1 YouTube channel mà framework đang vận hành |
| **Channel Config** | File YAML định nghĩa toàn bộ thông số của 1 channel |
| **Skill** | 1 đơn vị logic có thể tái sử dụng, có SKILL.md description + scripts |
| **Agent** | Instance của 1 skill đang chạy, có context cụ thể của 1 job |
| **Job** | 1 lần chạy pipeline từ trend → upload cho 1 video |
| **Stage** | 1 bước trong pipeline (Trend Research, Script Writing, ...) |
| **QA Gate** | Checkpoint validate output giữa các stages |
| **Reflection Loop** | Pattern Generator ↔ Critic với retry |
| **Persona** | AI agent đóng vai target audience để đánh giá video |
| **Style DNA** | File định nghĩa aesthetic consistency của 1 channel |
| **Production Scene Contract** | Schema 13-field cho mỗi scene |
| **Domain Plugin** | Niche-specific QA agent (medical, financial, ...) |
| **State Machine** | Các trạng thái 1 job đi qua, lưu trong DB |
| **Hermes** | Hermes Agent — runtime chạy skills (https://hermes-agent.nousresearch.com) |

---

## 5. Three-Layer Architecture

### Tổng quan

```
┌──────────────────────────────────────────────────────────┐
│  Layer 1: Channel Config (per-channel YAML/JSON files)   │
│  niche, language, personas, style_dna, qa_rules, ...     │
└──────────────────────────────────────────────────────────┘
                          ↓ feeds config into
┌──────────────────────────────────────────────────────────┐
│  Layer 2: Generic Skills (config-driven, niche-agnostic) │
│  12 skills không hardcode niche/language/persona         │
└──────────────────────────────────────────────────────────┘
                          ↓ runs on
┌──────────────────────────────────────────────────────────┐
│  Layer 3: Engine Core (channel-agnostic infrastructure)  │
│  Hermes, state machine, queues, retry, logging, telegram │
└──────────────────────────────────────────────────────────┘
```

### 5.1 Layer 1 — Channel Config

**Mục đích:** Định nghĩa MỌI thứ channel-specific. Khi muốn thêm channel mới, chỉ tạo file mới ở layer này.

**Nội dung:**
- Channel metadata (id, name, YouTube channel ID)
- Audience (language, age, markets)
- Niche & sub-niches
- Brand voice
- Style DNA reference
- Personas (3 profiles)
- QA rules
- Domain plugins enabled/disabled
- Model preferences (per skill)
- TTS provider + voice
- Upload credentials reference
- Budget caps
- Telegram bot configuration

**Cấu trúc thư mục:**

```
configs/
├── vida-plena-45/
│   ├── channel.yaml          # main config
│   ├── style-dna.json        # aesthetic constraints
│   ├── personas/
│   │   ├── maria.md
│   │   ├── carlos.md
│   │   └── rosa.md
│   ├── qa-rules/
│   │   ├── script.yaml
│   │   ├── asset.yaml
│   │   └── final.yaml
│   ├── brand-voice.md        # detailed voice guidelines
│   └── .oauth.json           # encrypted, gitignored
├── tech-briefly/
│   └── ... (cùng structure)
└── historia-curiosa/
    └── ...
```

**Quy tắc bất biến:**
- 1 channel = 1 thư mục
- Mỗi thư mục **self-contained** — không reference channel khác
- Sensitive data (OAuth, API keys) gitignored, encrypted at rest
- Schema YAML phải validate được qua JSON Schema

### 5.2 Layer 2 — Generic Skills

**Mục đích:** Implement logic pipeline mà KHÔNG BIẾT về channel cụ thể nào.

**Quy tắc:**
- Skill nhận `channel_config` object làm input
- Skill đọc rules/personas/style từ config, không hardcode
- Skill output phải có `channel_id` để trace
- Không có string "Spanish", "health", "María" trong code skill

**Danh sách 12 skills:** xem Section 7.

### 5.3 Layer 3 — Engine Core

**Mục đích:** Infrastructure layer. Channel-agnostic. Build 1 lần, dùng cho mọi channel.

**Thành phần:**
- **Orchestrator** (Hermes Agent) — gọi skills theo pipeline
- **State machine** — track jobs qua các states
- **Queue** — schedule jobs theo cron, parallel cho multi-channel
- **Retry manager** — implement targeted retry logic
- **Logger** — append-only JSONL files per job
- **Telegram bridge** — alerts + approval
- **Model abstraction layer** — Claude/GPT/Gemini swappable
- **Cost tracker** — accumulate tokens/dollars per channel
- **Filesystem manager** — per-channel storage isolation

---

## 6. Pipeline Stages

### 8 stages chính, với QA gates xen kẽ

```
[INPUT: Channel Config]
        ↓
┌─────────────────────────────────────┐
│ Stage 1: Trend Research             │ ← optional, có thể manual feed
│ Skill: trend-scraper                │
│ Output: trends.json (10-20 keywords)│
└─────────────────────────────────────┘
        ↓ (no QA — programmatic filter)
┌─────────────────────────────────────┐
│ Stage 2: Content Planning           │
│ Skill: content-planner              │
│ Output: ideas.json (5-10 ideas)     │
└─────────────────────────────────────┘
        ↓
┌─────────────────────────────────────┐
│ QA 1: Idea Editor                   │ ← LLM QA
│ Skill: idea-editor                  │
│ Decides: which idea to develop      │
└─────────────────────────────────────┘
        ↓ PASS
┌─────────────────────────────────────┐
│ Stage 3: Script Writing             │
│ Skill: script-writer                │
│ Output: script.json (full draft)    │
└─────────────────────────────────────┘
        ↓
┌─────────────────────────────────────┐
│ QA 2: Script Editor                 │ ← LLM QA (critical)
│ Skill: script-editor                │
│ Checks: hook, pacing, medical safety│
│ Max 3 retries with targeted fix     │
└─────────────────────────────────────┘
        ↓ PASS
┌─────────────────────────────────────┐
│ Stage 4: Scene Planning             │ ← AI Director
│ Skill: scene-planner                │
│ Output: scenes.json                 │
│ (Production Scene Contract per scene)│
└─────────────────────────────────────┘
        ↓
┌─────────────────────────────────────┐
│ QA 3: Scene Editor                  │ ← LLM QA
│ Skill: scene-editor                 │
│ Checks: pacing, motion variety,     │
│   visual continuity                 │
└─────────────────────────────────────┘
        ↓ PASS
┌─────────────────────────────────────┐
│ Stage 5: Asset Preparation          │
│ Sub-pipelines parallel:             │
│ - TTS generation (script → audio)   │
│ - Visual fetching (stock-first)     │
│ - Thumbnail generation (3 variants) │
│ - SEO pack (title/desc/tags)        │
└─────────────────────────────────────┘
        ↓
┌─────────────────────────────────────┐
│ QA 4: Asset Editor                  │ ← LLM QA
│ Skill: asset-editor                 │
│ Checks: thumbnail click intent,     │
│   title formula, SEO keywords,      │
│   visual-script alignment           │
└─────────────────────────────────────┘
        ↓ PASS
┌─────────────────────────────────────┐
│ Programmatic Validators (no LLM):   │
│ - Audio: LUFS, peaks, duration      │
│ - Subtitle: chars/sec, line length  │
│ - Timeline: overlaps, gaps          │
│ - Schema: all required fields       │
└─────────────────────────────────────┘
        ↓
┌─────────────────────────────────────┐
│ Stage 6: Render                     │
│ Skill: remotion-renderer            │
│ Tool: Remotion CLI                  │
│ Output: video.mp4 (1080p)           │
└─────────────────────────────────────┘
        ↓
┌─────────────────────────────────────┐
│ Stage 7: Persona Evaluation         │ ← 3 personas parallel
│ Skill: persona-evaluator            │
│ Output: 3 score objects             │
│ Aggregator: median score            │
└─────────────────────────────────────┘
        ↓ median ≥ 7
┌─────────────────────────────────────┐
│ Stage 8: Upload                     │
│ Skill: youtube-uploader             │
│ Telegram: notify with preview link  │
│ Wait for human approval             │
│ On approval: upload with schedule   │
└─────────────────────────────────────┘
        ↓
[OUTPUT: Published video + metrics tracking]
```

### Decision points

| Stage | LLM QA? | Programmatic check? | Notes |
|---|---|---|---|
| 1. Trend Research | No | Yes (filter rules) | Score by volume × competition |
| 2. Content Planning | Yes (Idea Editor) | No | LLM decides quality |
| 3. Script Writing | Yes (Script Editor) | No | Most critical QA |
| 4. Scene Planning | Yes (Scene Editor) | Yes (schema) | Dual check |
| 5. Asset Preparation | Yes (Asset Editor) | Yes (LUFS, schema) | Hybrid |
| 6. Render | No | Yes (technical) | Black box render |
| 7. Persona Eval | Yes (3 personas) | No | The audience proxy |
| 8. Upload | No | Yes (metadata schema) | Human approves |

### Costs ước tính per stage

| Stage | API cost (Claude Sonnet) | Other costs |
|---|---|---|
| Trend | $0.02 | — |
| Planning | $0.03 | — |
| Idea Editor | $0.02 | — |
| Script Writing | $0.15 | — |
| Script Editor | $0.05 (×3 max = $0.15) | — |
| Scene Planning | $0.08 | — |
| Scene Editor | $0.04 | — |
| Asset Prep | $0.10 | TTS $0.50, stock $0, image $0.50 |
| Asset Editor | $0.04 | — |
| Render | $0 | Compute (local free) |
| Persona Eval | $0.09 (3 personas) | — |
| Upload | $0 | — |
| **Total per video** | **~$0.70 LLM** | **+~$1.00 TTS/image** |
| **Grand total** | | **~$1.70-3.50/video** |

---

## 7. Skill Catalog

### 12 Generic Skills (Layer 2)

Mỗi skill là 1 thư mục với SKILL.md + scripts. Format theo agentskills.io standard.

#### 7.1 `trend-scraper`

**Vai trò:** Lấy keywords/trends từ vidIQ, Google Trends, YouTube Data API.

**Input:**
- `channel_config.niche`
- `channel_config.audience.language`
- `channel_config.audience.primary_markets`

**Output:** `trends.json`
```json
{
  "channel_id": "vida-plena-45",
  "fetched_at": "2026-05-20T08:00:00Z",
  "trends": [
    {
      "keyword": "presión arterial alta",
      "search_volume": 8200,
      "competition": "low",
      "related": ["hipertensión natural", "..."],
      "score": 0.78
    }
  ]
}
```

**Tools:** Claude in Chrome (vidIQ), Google Trends API, YouTube Data API v3.

**Note:** Optional skill. Có thể skip nếu operator feed ideas manually.

---

#### 7.2 `content-planner`

**Vai trò:** Từ trends → 5-10 ý tưởng video cụ thể, có angle.

**Input:**
- `trends.json` (hoặc manual idea list)
- `channel_config` (full)

**Output:** `ideas.json`
```json
{
  "channel_id": "vida-plena-45",
  "ideas": [
    {
      "id": "idea_001",
      "title_draft": "5 alimentos que reducen la presión arterial",
      "angle": "knowledge_gap",
      "target_painpoint": "fear of medication side effects",
      "hook_concept": "estadística sorprendente sobre hipertensión",
      "estimated_length_minutes": 10,
      "primary_keyword": "presión arterial alta",
      "predicted_appeal": 8.2
    }
  ]
}
```

---

#### 7.3 `idea-editor` (QA agent)

**Vai trò:** Filter ideas. Decide which to develop next.

**Input:** `ideas.json` + `channel_config.qa_rules.idea`

**Output:**
```json
{
  "selected_idea_id": "idea_003",
  "verdict": "PASS",
  "rejected_ideas": [
    { "id": "idea_001", "reason": "too_similar_to_published_video_42" }
  ]
}
```

---

#### 7.4 `script-writer`

**Vai trò:** Viết script đầy đủ theo brand voice + audience.

**Input:**
- `selected_idea`
- `channel_config.brand_voice`
- `channel_config.audience`
- `channel_config.style_dna` (cho tone)

**Output:** `script.json`
```json
{
  "channel_id": "vida-plena-45",
  "script_id": "script_028",
  "title_v1": "...",
  "target_duration_seconds": 600,
  "sections": [
    {
      "type": "hook",
      "duration_target_sec": 7,
      "text": "...",
      "purpose": "establish_problem_and_promise"
    },
    {
      "type": "body_part",
      "subsection_id": "tip_1",
      "duration_target_sec": 90,
      "text": "...",
      "loop_hook_at_end": true
    }
    // ...
  ],
  "estimated_word_count": 1500,
  "cta": "..."
}
```

**Quy tắc bắt buộc:**
- Hook ≤ 7 giây (script-editor sẽ verify)
- Loop hook mỗi 60-90s
- Câu trung bình < 15 từ
- Active voice
- Đúng dialect specified trong `channel_config.audience.language`

---

#### 7.5 `script-editor` (QA agent — CRITICAL)

**Vai trò:** Validate script. **Đây là QA quan trọng nhất.** Catch lỗi ở đây = tiết kiệm $$$ downstream.

**Input:**
- `script.json`
- `channel_config.qa_rules.script`
- Active domain plugins

**Output:**
```json
{
  "verdict": "REVISE",  // PASS | REVISE | REJECT
  "iteration": 1,       // max 3
  "scores": {
    "hook_strength_7s": 6,
    "loop_hook_density": 8,
    "sentence_length_avg": 9,
    "active_voice_ratio": 7,
    "medical_safety": 10,
    "youtube_policy_safe": 10,
    "value_density": 8,
    "audience_voice_match": 9
  },
  "issues": [
    {
      "type": "WEAK_HOOK",
      "severity": "high",
      "location": "section[0].text, lines 1-2",
      "current": "Hoy hablaremos sobre la presión arterial.",
      "diagnosis": "Hook generic. Không có conflict, promise, hay curiosity.",
      "fix_action": "rewrite_hook_only",
      "fix_guidance": "Mở bằng statistic surprising hoặc reframe câu hỏi audience đã có"
    }
  ],
  "must_fix_before_pass": ["WEAK_HOOK"],
  "nice_to_fix": []
}
```

**Quy tắc:**
- Max 3 retry
- Mỗi retry chỉ rerun phần fail
- Iteration 3 vẫn fail → escalate Telegram

---

#### 7.6 `scene-planner` (AI Director)

**Vai trò:** Chuyển script thành scene-by-scene plan với timing, motion, visual cues.

**Input:**
- `script.json` (sau khi PASS Script Editor)
- `channel_config.style_dna`

**Output:** `scenes.json` — array các **Production Scene Contract**

**Production Scene Contract (13 fields, bắt buộc đầy đủ):**
```json
{
  "scene_id": "S07",
  "voiceover_text": "La fatiga constante no siempre es normal.",
  "voiceover_start_sec": 42.2,
  "voiceover_end_sec": 48.7,
  "duration_sec": 6.5,
  "scene_goal": "concern",
  "visual_strategy": "stock",  // stock | ai_image | ai_refined | infographic
  "visual_query": "older Spanish woman tired kitchen morning",
  "motion_preset": "slow_push_in",
  "transition_in": "soft_fade",
  "transition_out": "crossfade",
  "subtitle_style": "calm_emphasis",
  "lighting_mood": "warm_soft",
  "audio_cue": null
}
```

---

#### 7.7 `scene-editor` (QA agent)

**Vai trò:** Validate scene plan. Check pacing, motion variety, continuity.

Pattern giống script-editor.

**Quy tắc:**
- Motion variety: không quá 3 scenes liên tiếp cùng motion_preset
- Pacing: scene < 3s flag (quá nhanh), scene > 15s flag (quá chậm)
- Lighting continuity: transitions giữa scenes phải hợp logic (warm → cool đột ngột = flag)

---

#### 7.8 `asset-prep` (multi-tool skill)

**Vai trò:** Generate parallel: TTS + visuals + thumbnail + SEO.

**Sub-pipelines:**

**A. TTS Generation**
- Input: `script.json` + `channel_config.tts`
- Tool: ElevenLabs API (hoặc provider trong config)
- Output: `voiceover.mp3` + `alignment.json` (word-level timing)

**B. Visual Fetching (Hybrid Strategy)**
Theo `scene.visual_strategy`:

| Strategy | Action |
|---|---|
| `stock` | Pexels API query với `visual_query` + style DNA constraints. Download top match. |
| `ai_image` | Flux/Midjourney prompt = `visual_query + style_dna.core_mood + style_dna.lighting` |
| `ai_refined` | Stock first, sau đó AI img2img refinement với style DNA |
| `infographic` | Generate template-based infographic |

**C. Thumbnail Generation**
- Generate **3 variants** (A/B/C) parallel
- Mỗi variant theo `style_dna.thumbnail_style`
- Output: `thumbnails/{a,b,c}.jpg`

**D. SEO Pack**
- Title (60 chars max, formula `Topic + Promise + Curiosity`)
- Description (5000 chars max, có structure: hook → outline → CTA → resources)
- Tags (15-20 keywords)
- Output: `seo.json`

---

#### 7.9 `asset-editor` (QA agent)

**Vai trò:** Review thumbnails, title, SEO pack.

**Checks:**
- Title formula compliance
- Description structure
- Thumbnail composition (rule of thirds, text readability)
- Predicted CTR > 6% (LLM estimate)
- Brand voice match

**Output:** verdict + chọn thumbnail A/B/C nào tốt nhất.

---

#### 7.10 `remotion-renderer`

**Vai trò:** Compose tất cả assets → video.mp4 qua Remotion.

**Input:** `render_props.json` (composed từ scenes + voiceover + visuals + thumbnails)

**Quy trình:**
```bash
# Skill thực hiện qua subprocess
npx remotion render \
  --composition=ChannelVideo \
  --props=render_props.json \
  --output=outputs/video_028.mp4 \
  --codec=h264 \
  --crf=18
```

**Background music:** Skill chọn track từ pre-downloaded library (YouTube Audio Library, Epidemic Sound), level -22dB so với voice. Track chọn theo `style_dna.music_mood`.

**Output:** `video.mp4` + `manifest.json` (cost, duration, settings)

---

#### 7.11 `persona-evaluator`

**Vai trò:** 3 personas đánh giá video độc lập, aggregator tính median.

**Input:**
- `video.mp4` (path)
- `manifest.json`
- `channel_config.personas` (3 profiles)

**Mỗi persona** chạy independent agent (parallel), trả JSON:
```json
{
  "persona_id": "maria",
  "scores_1_to_10": {
    "thumbnail_click_intent": 8,
    "hook_held_attention": 7,
    "felt_genuinely_helpful": 9,
    "trust_in_information": 6,
    "audio_quality": 7,
    "visuals_match_narration": 8,
    "would_subscribe": 5,
    "would_share": 4
  },
  "red_flags": [
    "Phút 6:30: 'tomar X cada día' không nói liều — nguy hiểm",
    "Phút 9: TTS hơi máy đoạn dài"
  ],
  "overall_persona_score": 7.1,
  "verdict_from_persona": "pass_with_notes"
}
```

**Aggregator:**
- Tính median của 3 `overall_persona_score`
- Median ≥ 8: auto-flow to Upload, notify Telegram
- Median 7-8: notify Telegram, wait approval
- Median < 7: HOLD, escalate

---

#### 7.12 `youtube-uploader`

**Vai trò:** Upload qua YouTube Data API v3.

**Input:**
- `video.mp4`
- `seo.json` (title, description, tags)
- `thumbnail_chosen.jpg`
- `channel_config.upload`

**Bắt buộc:**
- Tick **"Altered content"** disclosure (cho AI-generated video)
- Set scheduled publish theo `channel_config.upload.schedule`
- Set thumbnail
- Set tags
- Add to playlist (nếu config specify)
- Set language code đúng

**Output:** YouTube video ID + URL + scheduled publish time.

---

### Optional / Plugin Skills

- `style-enforcer` — apply style DNA across all generators
- `calibration` — weekly compare predicted vs actual analytics
- `cost-reporter` — daily cost summary per channel

---

## 8. Reflection Loop Pattern

Đây là pattern cốt lõi cho mọi Generator → QA pair.

### Generic structure

```
┌─────────────┐
│  Generator  │ ── produces ──→  output_v1.json
└─────────────┘
                                       ↓
┌─────────────┐                  ┌──────────┐
│ QA / Critic │ ── reviews ────→ │ verdict  │
└─────────────┘                  └──────────┘
                                       ↓
            ┌──────────────┬───────────┴──────────┐
            ↓              ↓                      ↓
          PASS         REVISE                  REJECT
            │              │                      │
            ↓              ↓                      ↓
       next stage    retry generator         escalate
                    with targeted fix         Telegram
                          │
                    (max 3 iterations)
                          │
                          ↓
                     check iteration
                     count < 3?
                     ├ yes → retry
                     └ no → escalate
```

### Implementation rules

1. **Critic phải có mindset khác Generator**
   - Generator prompt: "Tạo X tốt nhất có thể"
   - Critic prompt: "Tìm flaw trong X này. Default to skeptical."

2. **Same model OK ban đầu, different model tốt hơn**
   - Phase 1: Cùng Claude cho cả 2
   - Phase 2+: Critic dùng GPT hoặc Gemini để giảm same-model blind spot

3. **Critic output PHẢI có:**
   - `verdict` (PASS / REVISE / REJECT)
   - `iteration` count
   - `scores` (numerical rubric)
   - `issues` array với `fix_action` cụ thể
   - `must_fix_before_pass` vs `nice_to_fix`

4. **Generator retry phải:**
   - Đọc `fix_action` và chỉ rerun phần đó
   - Pass previous output làm context
   - Pass critic feedback explicit
   - Increment iteration counter

### Pattern này được tham khảo từ

- **Reflexion paper (Noah Shinn, 2023)** — Verbal reinforcement learning
- **botextractai/ai-autogen-multi-agent** — Writer ↔ Critic loop với nested reviewers
- **HKUDS/VideoAgent** — Adaptive feedback loops với two-step self-evaluation
- **LangGraph writer-critic pattern** — GPT-Newspaper project

---

## 9. Persona Evaluation System

### Tại sao 3 personas, không 1, không 10

- **1 persona** = single point of failure. Persona có thể bias, miss issue.
- **10 personas** = cost ×10, diminishing returns sau 3.
- **3 personas** = sweet spot. Median của 3 reliable hơn average của 1.

### Cách định nghĩa persona

Mỗi persona là 1 file markdown trong `configs/<channel>/personas/`.

**Bắt buộc có:**
- Tên + tuổi + location
- Background story (5-10 dòng)
- Daily routine (khi nào xem YouTube)
- Pain points / fears
- Trust signals (cái gì khiến họ tin)
- Distrust signals (cái gì làm họ skeptical)
- Content preferences

### Ví dụ persona cho kênh Vida Plena 45+

```markdown
# María Fernández, 58 — Guadalajara, Mexico

## Background
Vừa nghỉ hưu sớm 6 tháng trước vì đau lưng mãn tính (hernia discal).
Có 2 con đã trưởng thành, cháu đầu 4 tuổi. Sống với chồng (62, vẫn đi làm).
Mẹ bị tiểu đường type 2 → María lo lắng về di truyền.

## Daily routine
- 7:00 dậy, pha cà phê, mở YouTube trên điện thoại khi ăn sáng
- 14:00 sau khi ăn trưa, xem video ngắn nghỉ ngơi
- 21:00 xem trước khi ngủ (chủ yếu giải trí, không health)

## Pain points
- Đau lưng → không thể tập gym truyền thống
- Lo về tiểu đường (chưa bị nhưng có triệu chứng prediabetes)
- Insomnia do đau lưng

## Trust signals (TIN khi thấy)
- Source từ doctor real (Mayo Clinic, viện y khoa Mexico)
- Ngôn ngữ rõ ràng, không hype ("milagroso", "secreto que doctores no quieren")
- Disclaimer + contraindications được nói rõ
- Liều lượng cụ thể (không "lots of X")
- Channel có history > 1 năm

## Distrust signals (SKEPTICAL khi thấy)
- "Cura natural en 7 días"
- Affiliate link tới supplements ngay phút đầu
- Thumbnail giật gân, mũi tên đỏ
- Không có disclaimer
- Quá tốt để là sự thật

## Content preferences
- Long-form 8-15 phút OK
- Cần có chapters
- Subtitles bắt buộc (đôi khi nghe khó)
- Pacing chậm, calm
```

### 3 personas dimensions

Mỗi channel nên có 3 personas phủ 3 trục khác nhau. Cho Vida Plena 45+:

| Persona | Attitude | Market | Life situation |
|---|---|---|---|
| María | Skeptical | Mexico | Có bệnh nền |
| Carlos | Curious | Spain | Healthy proactive |
| Rosa | Time-pressed | Colombia | Busy caregiver |

### Scoring rubric (8 metrics, 1-10 each)

1. `thumbnail_click_intent` — Tôi có click không?
2. `hook_held_attention` — Hook giữ tôi 30s đầu không?
3. `felt_genuinely_helpful` — Cảm thấy nội dung có ích?
4. `trust_in_information` — Tôi tin thông tin này?
5. `audio_quality` — Voice tự nhiên?
6. `visuals_match_narration` — Visual support narration?
7. `would_subscribe` — Subscribe sau khi xem?
8. `would_share` — Share với bạn bè?

### Aggregation

```python
def aggregate_persona_scores(persona_results: list[dict]) -> dict:
    individual_scores = [p['overall_persona_score'] for p in persona_results]
    median = statistics.median(individual_scores)
    
    return {
        "median_score": median,
        "individual_scores": individual_scores,
        "verdict": (
            "auto_upload" if median >= 8
            else "needs_approval" if median >= 7
            else "hold_escalate"
        ),
        "all_red_flags": [
            flag 
            for p in persona_results 
            for flag in p['red_flags']
        ]
    }
```

### Calibration loop (post-launch)

Sau 10-20 videos đầu, có data analytics thật từ YouTube:
- Compare `predicted_persona_score` vs `actual_CTR`, `actual_AVD`
- Tinh chỉnh persona prompts dựa trên reality
- Nếu María dự đoán "score 9" nhưng video flop CTR 2% → adjust María's prompt

Chi tiết: skill `calibration` chạy weekly cron.

---

## 10. Channel Style DNA

### Mục đích

Đảm bảo aesthetic consistency xuyên suốt mọi video của 1 channel. Phòng ngừa "aesthetic drift" — hiện tượng style từ từ thay đổi qua các video AI và làm channel trông inconsistent sau 6 tháng.

### Schema

File `style-dna.json`:

```json
{
  "version": "v1.2",
  "channel_id": "vida-plena-45",
  "created_at": "2026-05-01",
  "updated_at": "2026-06-15",
  
  "core_mood": "calm_trustworthy_documentary",
  
  "lighting": {
    "primary": "warm_soft_natural",
    "avoid": ["harsh", "neon", "high_contrast"]
  },
  
  "color_palette": {
    "primary_hex": ["#D4A574", "#8C7355", "#F4E8D8"],
    "accent_hex": "#E6A23C",
    "avoid": ["#FF0000", "#00FF00", "saturated_neon"]
  },
  
  "camera_language": "slow_deliberate",
  "motion_speed": "slow_to_medium",
  
  "subtitle_style": {
    "font_family": "Inter",
    "weight": 500,
    "size_relative": "medium",
    "background": "semi_transparent_dark",
    "animation": "fade_in_only"
  },
  
  "thumbnail_style": {
    "approach": "concern_curiosity",
    "face_presence": "30_to_40_percent",
    "text_overlay": "minimal_bold",
    "color_treatment": "warm_muted"
  },
  
  "music_mood": "ambient_calm_acoustic",
  "music_level_db": -22,
  
  "voice_characteristics": {
    "warmth": "high",
    "pace_wpm": [140, 160],
    "emotion_range": "subtle"
  },
  
  "avoid_globally": [
    "clickbait",
    "aggressive_zoom",
    "tiktok_motion",
    "shock_thumbnails",
    "saturated_filters"
  ]
}
```

### Enforcement (quan trọng — JSON này phải được THỰC SỰ apply)

Không đủ chỉ định nghĩa Style DNA. Phải có **enforcement code** mỗi nơi:

**Stock retrieval:**
```python
def build_pexels_query(scene, style_dna):
    base = scene['visual_query']
    lighting = style_dna['lighting']['primary'].replace('_', ' ')
    palette = ' '.join(['warm', 'muted']) if 'muted' in style_dna['color_palette'] else ''
    return f"{base} {lighting} {palette}"
```

**AI image generation:**
```python
def build_image_prompt(scene, style_dna):
    parts = [
        scene['visual_query'],
        style_dna['core_mood'].replace('_', ', '),
        style_dna['lighting']['primary'].replace('_', ' '),
        style_dna['camera_language'].replace('_', ' '),
        "avoid: " + ", ".join(style_dna['avoid_globally'])
    ]
    return " | ".join(parts)
```

**Remotion render:**
```typescript
// Trong Remotion composition
const styleDna = require(`./configs/${channelId}/style-dna.json`);

const Caption = ({ text }) => (
  <div style={{
    fontFamily: styleDna.subtitle_style.font_family,
    fontWeight: styleDna.subtitle_style.weight,
    background: styleDna.subtitle_style.background === 'semi_transparent_dark' 
      ? 'rgba(0,0,0,0.6)' 
      : 'transparent',
    // ...
  }}>
    {text}
  </div>
);
```

### Style versioning + drift detection

- Mỗi video stored với `style_version` field
- Style DNA changes phải qua **Style QA**: proposed update → review → manual approve
- Skill `style-drift-detector` chạy weekly compare style của 10 video mới nhất

Pattern tham khảo: openclaw `evolution-drift-detector` skill.

---

## 11. State Machine

### Job states

Mỗi job (1 video pipeline) đi qua các states này, lưu trong PostgreSQL:

```
DISCOVERED        ← trend research complete, idea selected
    ↓
SCRIPTED          ← script PASS Script Editor
    ↓
SCENED            ← scene plan PASS Scene Editor
    ↓
ASSETS_READY      ← TTS + visuals + thumbnails + SEO complete
    ↓
RENDERED          ← video.mp4 generated
    ↓
EVALUATED         ← 3 personas scored
    ↓
APPROVED          ← human approved via Telegram (hoặc auto if median ≥ 8)
    ↓
SCHEDULED         ← uploaded with future publish time
    ↓
PUBLISHED         ← live on YouTube
    ↓
ANALYZED          ← analytics data collected post-publish
```

### Failure states

```
FAILED_SCRIPT_QA      ← script editor reject sau 3 retries
FAILED_SCENE_QA       ← scene editor reject sau 3 retries
FAILED_ASSET_QA       ← asset editor reject sau 3 retries
FAILED_PERSONA_EVAL   ← median < 7, human declined
FAILED_RENDER         ← Remotion error
FAILED_UPLOAD         ← YouTube API error
```

Mọi failure state đều trigger Telegram alert với context đầy đủ.

### Resume mechanism

Mỗi state transition lưu artifacts vào filesystem:

```
working_dir/
└── <channel_id>/
    └── jobs/
        └── job_028/
            ├── state.json           ← current state
            ├── trends.json          ← from DISCOVERED
            ├── ideas.json
            ├── selected_idea.json
            ├── script.json          ← from SCRIPTED
            ├── script_qa_results/   ← all iterations
            ├── scenes.json          ← from SCENED
            ├── scenes_qa_results/
            ├── assets/              ← from ASSETS_READY
            │   ├── voiceover.mp3
            │   ├── alignment.json
            │   ├── visuals/
            │   ├── thumbnails/
            │   └── seo.json
            ├── render_props.json
            ├── video.mp4            ← from RENDERED
            ├── persona_results/     ← from EVALUATED
            │   ├── maria.json
            │   ├── carlos.json
            │   └── rosa.json
            ├── persona_aggregated.json
            └── youtube_upload_response.json  ← from PUBLISHED
```

**Resume logic:** Khi pipeline crash, restart job → đọc state.json → tiếp tục từ state đó với artifacts đã có. Không rerun từ đầu.

---

## 12. Domain-Specific Plugins

### Tại sao plugins

Một số QA cần knowledge domain-specific. Không thể put trong core skills (sẽ bloat). Cũng không thể skip (sẽ làm sai compliance).

**Giải pháp:** Plugins. Channel config bật/tắt:

```yaml
domain_plugins:
  - name: "medical_safety_checker"
    enabled: true
    config_path: "configs/vida-plena/plugins/medical.yaml"
  - name: "financial_compliance"
    enabled: false
  - name: "citation_validator"
    enabled: false
```

### Plugin examples (mỗi cái 1-2 ngày build)

#### `medical_safety_checker` (cho kênh health)

Check:
- Có claim cure/heal không? → flag
- Có liều lượng specific không? → require
- Có contraindications không? → require
- Có disclaimer "consult doctor" không? → require
- Có drug name không trong context không cần? → flag

#### `financial_compliance` (cho kênh finance)

Check:
- Có investment advice cụ thể không? → require SEC disclaimer
- Có "guaranteed returns"? → reject
- Có specific stock recommendation? → require risk disclaimer
- Comply với FINRA rule 2210?

#### `citation_validator` (cho kênh education/history)

Check:
- Mọi fact statement có source không?
- Source có credible domain không (.edu, .gov, peer-reviewed)?
- Quote attribution rõ ràng?

#### `legal_claim_checker` (cho kênh legal)

#### `dietary_safety` (cho kênh nutrition/cooking)

### Plugin interface

Mọi plugin implement cùng interface:

```python
class DomainPlugin:
    def __init__(self, config_path: str):
        self.config = load_yaml(config_path)
    
    def check(self, script: dict) -> dict:
        """
        Returns:
        {
            "plugin_name": "medical_safety_checker",
            "passed": bool,
            "violations": [
                {
                    "type": "MISSING_DISCLAIMER",
                    "severity": "high" | "medium" | "low",
                    "location": "section[3], line 12",
                    "current": "...",
                    "required_action": "..."
                }
            ]
        }
        """
        pass
```

Script Editor và Scene Editor gọi tất cả enabled plugins, aggregate kết quả.

---

## 13. Observability

### Minimum requirements

Không có webapp dashboard ở Phase 1. Thay vào đó:

1. **JSONL structured logs** — foundation
2. **Terminal TUI** — live monitoring
3. **Markdown reports** — post-job review
4. **Telegram alerts** — critical events

### JSONL log format

Mọi event append vào `logs/<channel_id>/job_<id>.jsonl`:

```jsonl
{"ts":"2026-05-20T08:00:12Z","channel":"vida-plena-45","job":"028","agent":"trend_scraper","event":"started","input_keywords":[]}
{"ts":"2026-05-20T08:00:45Z","channel":"vida-plena-45","job":"028","agent":"trend_scraper","event":"completed","trends_count":15,"cost_usd":0.02,"duration_sec":33}
{"ts":"2026-05-20T08:01:12Z","channel":"vida-plena-45","job":"028","agent":"script_writer","event":"started"}
{"ts":"2026-05-20T08:02:34Z","channel":"vida-plena-45","job":"028","agent":"script_writer","event":"completed","tokens_in":1240,"tokens_out":2100,"cost_usd":0.04}
{"ts":"2026-05-20T08:02:35Z","channel":"vida-plena-45","job":"028","agent":"script_editor","event":"started","iteration":1}
{"ts":"2026-05-20T08:02:58Z","channel":"vida-plena-45","job":"028","agent":"script_editor","event":"FAIL","iteration":1,"scores":{"hook":5,"trust":8},"fix_action":"rewrite_hook_only","cost_usd":0.05}
```

### Bắt buộc fields trong mỗi event

- `ts` — ISO timestamp UTC
- `channel` — channel_id
- `job` — job_id
- `agent` — skill name
- `event` — started | completed | FAIL | retry | error
- `cost_usd` — nếu API call

### Terminal TUI

Python script ~50 dòng dùng `rich` library. Hiển thị:

```
╔══════════════════════════════════════════════════════════════╗
║                  Video Agent Framework Monitor                ║
╠══════════════════════════════════════════════════════════════╣
║ Channel        │ Job  │ Stage              │ Status │ Cost   ║
╠════════════════╪══════╪════════════════════╪════════╪════════╣
║ vida-plena-45  │ 028  │ script_editor (2/3)│ RETRY  │ $0.18  ║
║ tech-briefly   │ 015  │ render             │ RUN    │ $0.62  ║
║ historia-curio │ 008  │ persona_eval       │ RUN    │ $1.24  ║
╠══════════════════════════════════════════════════════════════╣
║ Total today: 12 videos | Total cost: $34.21                  ║
╚══════════════════════════════════════════════════════════════╝
```

### Markdown report (sinh tự động sau mỗi job)

Cuối mỗi job, skill `report-generator` đọc JSONL → tạo `report_028.md`:

```markdown
# Job 028 — vida-plena-45 — "5 alimentos que reducen el azúcar"

**Status:** ✅ PUBLISHED  
**Total duration:** 18 min 24 sec  
**Total cost:** $1.24  
**Style version:** v1.2

## Pipeline timeline
- 08:00:12 Trend scraper → 15 trends ($0.02)
- 08:00:45 Content planner → 5 ideas ($0.03)
- 08:01:00 Idea editor → idea_003 selected ($0.02)
- 08:01:12 Script writer → 1,500 words ($0.04)
- 08:02:35 Script editor → ❌ FAIL iter 1 ($0.05)
   - WEAK_HOOK at section[0]
- 08:02:58 Retry: rewrite_hook_only ($0.02)
- 08:03:20 Script editor → ✅ PASS iter 2 ($0.05)
- ... (rest of pipeline)

## Persona evaluation (median = 8.0)
- **María (skeptical, MX):** 7.5 — "Hook ổn, nhưng phút 6:30 mơ hồ về liều"
- **Carlos (curious, ES):** 8.5 — "Professional, có sources rõ"
- **Rosa (busy, CO):** 8.0 — "Vào chủ đề nhanh, retention tốt"

## Cost breakdown
| Agent | Tokens | API cost |
|---|---|---|
| script_writer | 3,340 | $0.04 |
| script_editor | 2 iter | $0.10 |
| scene_planner | 1,820 | $0.08 |
| ...
| **Total API** | | **$0.74** |
| ElevenLabs TTS | | $0.50 |
| **Total** | | **$1.24** |

## Red flags (none blocking)
- TTS slight robotic at 9:14 (Rosa noted)

## Output
- video.mp4 (10:02, 412 MB)
- YouTube URL: https://youtube.com/watch?v=...
- Scheduled publish: 2026-05-22 09:00 America/Mexico_City
```

### Telegram alerts (chỉ events quan trọng)

```python
TELEGRAM_TRIGGERS = {
    "qa_failed_max_retry",      # Need human review
    "persona_score_below_7",    # Hold
    "persona_score_7_to_8",     # Need approval
    "ready_for_upload",         # Click to upload
    "scheduled_published",      # Confirmation
    "cost_threshold_exceeded",  # Budget alert
    "render_failed",            # Tech error
    "youtube_api_error",        # Tech error
}
```

Mỗi alert là 1 card có inline buttons:
```
🟡 PERSONA SCORE NEEDS APPROVAL — vida-plena-45 job_028
Median: 7.4 (María: 7.5 | Carlos: 8.5 | Rosa: 6.2)

Red flags:
• Rosa: "Hook không catch tôi"
• María: "Phút 6:30 mơ hồ về liều"

[👀 View Report] [✅ Approve Upload] [❌ Hold] [📝 Edit Title]
```

---

## 14. Tech Stack

### Core stack

| Layer | Technology | Lý do |
|---|---|---|
| Orchestrator | **Hermes Agent** (Python) | Built-in agent loop, skill loading, MCP support |
| Runtime | Python 3.11+ | Hermes ecosystem |
| Video renderer | **Remotion** (Node.js) | Programmatic, React-based, customizable |
| Database | PostgreSQL | State machine persistence |
| Queue | PostgreSQL job tables (Phase 1) hoặc BullMQ (Phase 2+) | Bắt đầu đơn giản |
| Logging | JSONL files | Foundation, không cần infra |
| Monitoring | Python `rich` TUI | Terminal-based, 0 infra |
| Alerts | python-telegram-bot | Mobile-friendly |
| TTS | ElevenLabs (Spanish voices tốt) | Quality + multilingual |
| Stock footage | Pexels API | Free, large library |
| AI image | Flux Pro / Midjourney API | Khi cần concept không có stock |
| Background music | YouTube Audio Library (pre-downloaded) | Free, royalty-free |
| Hosting | Ubuntu 24.04 laptop (Phase 1), VPS Hetzner $5-20/mo (Phase 2+) | MVP-friendly |
| Deployment | Docker Compose | Simple |

### Model Abstraction Layer (bắt buộc)

KHÔNG hardcode provider. Mỗi skill khai báo:

```yaml
# Trong skill SKILL.md frontmatter
preferred_model: claude-sonnet-4-6
fallback_model: gpt-4o
qa_model: claude-sonnet-4-6
```

Model abstraction:

```python
class ModelClient:
    def __init__(self, model_id: str):
        provider, model = self._parse(model_id)  
        # "claude-sonnet-4-6" → ("anthropic", "claude-sonnet-4-6")
        # "gpt-4o" → ("openai", "gpt-4o")
        # "gemini-2.5-pro" → ("google", "gemini-2.5-pro")
        self.client = self._build_client(provider)
    
    def complete(self, messages, **kwargs):
        # Unified interface bất kể provider
        pass
```

Channel config có thể override per-skill:

```yaml
models:
  script_writer: "claude-sonnet-4-6"
  script_editor: "gpt-4o"  # different model for critic
  persona_evaluator: "claude-sonnet-4-6"
  scene_planner: "claude-sonnet-4-6"
```

### Why Hermes Agent + Python (not Node.js)

Discussed in conversation history. Tóm gọn:
- Hermes Agent (Python) đã có built-in orchestration, state, scheduling
- BullMQ + Postgres + Socket.IO + Next.js = build lại đúng thứ Hermes làm
- Node.js chỉ cần cho Remotion render — Python gọi qua subprocess

Phase 1 stack:
```
Python (Hermes + skills) → subprocess → Node.js (Remotion render)
```

Đơn giản. Đủ.

### Hardware

**Phase 1 (Single channel + testing):** Ubuntu 24.04 laptop, 8-16GB RAM. Đủ.

**Phase 2+ (3-5 channels parallel):**
- VPS Hetzner CCX22 (4 vCPU, 16GB RAM, ~$25/mo) hoặc Hetzner CX42 (8 vCPU, 16GB RAM)
- Render local hoặc Modal serverless cho burst

GPU **không cần** ở mọi phase (TTS dùng API, image gen dùng API, render CPU-based).

---

## 15. Channel Config Schema

### File `channel.yaml` đầy đủ

```yaml
# Schema version
schema_version: "3.0"

# === IDENTITY ===
channel:
  id: "vida-plena-45"            # unique, slug-style
  name: "Vida Plena 45+"
  youtube_channel_id: "UCKUswqsAaLsEkcsgzTuKAmw"
  description: "Sức khỏe và lối sống cho người trên 45 tuổi"

# === AUDIENCE ===
audience:
  language: "es-LA"               # es-LA, es-ES, es-MX, en-US, vi-VN, ...
  age_range: [45, 75]
  primary_markets: ["MX", "ES", "CO"]
  secondary_markets: ["AR", "CL", "PE"]
  income_level: "middle"
  education_level: "secondary_to_university"

# === NICHE ===
niche:
  category: "health_wellness"
  sub_niches:
    - "nutrition_45plus"
    - "exercise_low_impact"
    - "mental_health"
    - "sleep_quality"
  avoid_topics:
    - "specific_medical_diagnoses"
    - "supplement_promotion"
    - "miracle_cures"

# === BRAND VOICE ===
brand_voice_path: "configs/vida-plena-45/brand-voice.md"

# === STYLE DNA ===
style_dna:
  path: "configs/vida-plena-45/style-dna.json"
  current_version: "v1.2"
  drift_detection_enabled: true

# === PERSONAS ===
personas:
  - id: "maria"
    profile_path: "configs/vida-plena-45/personas/maria.md"
    weight: 1.0
  - id: "carlos"
    profile_path: "configs/vida-plena-45/personas/carlos.md"
    weight: 1.0
  - id: "rosa"
    profile_path: "configs/vida-plena-45/personas/rosa.md"
    weight: 1.0

# === QA RULES ===
qa_rules:
  script_path: "configs/vida-plena-45/qa-rules/script.yaml"
  scene_path: "configs/vida-plena-45/qa-rules/scene.yaml"
  asset_path: "configs/vida-plena-45/qa-rules/asset.yaml"
  
  thresholds:
    persona_median_auto_upload: 8.0
    persona_median_approval: 7.0
    persona_median_hold: 7.0      # below this = hold
    max_retry_per_qa: 3

# === DOMAIN PLUGINS ===
domain_plugins:
  - name: "medical_safety_checker"
    enabled: true
    config_path: "configs/vida-plena-45/plugins/medical.yaml"
  - name: "financial_compliance"
    enabled: false
  - name: "citation_validator"
    enabled: false

# === MODELS ===
models:
  default: "claude-sonnet-4-6"
  overrides:
    script_writer: "claude-sonnet-4-6"
    script_editor: "gpt-4o"        # different model for critic
    scene_planner: "claude-sonnet-4-6"
    persona_evaluator: "claude-sonnet-4-6"
    asset_editor: "claude-sonnet-4-6"

# === TTS ===
tts:
  provider: "elevenlabs"
  voice_id: "..."                  # ElevenLabs voice ID
  voice_settings:
    stability: 0.6
    similarity_boost: 0.8
    style: 0.3
  pace_wpm: 150

# === VISUALS ===
visuals:
  strategy: "hybrid"               # hybrid | stock_only | ai_only
  stock_providers: ["pexels", "pixabay"]
  ai_image_provider: "flux-pro"
  scene_count_target: 30           # avg scenes per 10-min video
  ai_image_max_per_video: 8        # cost cap

# === MUSIC ===
music:
  source: "youtube_audio_library_local"
  library_path: "assets/music/calm-acoustic/"
  level_db: -22
  fade_in_sec: 2
  fade_out_sec: 3

# === RENDER ===
render:
  composition: "ChannelVideoStandard"
  resolution: "1920x1080"
  fps: 30
  codec: "h264"
  crf: 18
  template_path: "remotion/compositions/vida-plena/"

# === UPLOAD ===
upload:
  oauth_token_path: "configs/vida-plena-45/.oauth.json"   # gitignored
  default_privacy: "private"        # will be scheduled
  schedule:
    days: ["tuesday", "friday"]
    time: "09:00"
    timezone: "America/Mexico_City"
  default_playlist_id: null
  category_id: 26                   # Howto & Style
  language_code: "es"
  ai_disclosure: true               # MUST be true for AI-generated

# === BUDGET ===
budget:
  max_cost_per_video_usd: 5.00
  monthly_cap_usd: 60.00
  alert_threshold_pct: 80           # alert at 80% of cap

# === TELEGRAM ===
telegram:
  bot_token_env: "TELEGRAM_BOT_TOKEN_VIDA_PLENA"
  chat_id_env: "TELEGRAM_CHAT_ID_OPERATOR"
  
# === SCHEDULING ===
pipeline_schedule:
  cron: "0 8 * * 1,3,5"             # Mon/Wed/Fri 8am — generates ahead
  timezone: "America/Mexico_City"
  videos_per_run: 1

# === CALIBRATION ===
calibration:
  enabled: true
  cron: "0 0 * * 0"                 # Weekly Sunday
  min_videos_required: 10           # start after 10 videos published
```

### JSON Schema for validation

File `schemas/channel-config-v3.schema.json` bắt buộc, validate config khi load.

---

## 16. Mandatory Rules

### Rules KHÔNG ĐƯỢC vi phạm

#### 16.1 Architecture rules

1. **KHÔNG hardcode niche/language/persona name** trong code skills (Layer 2 và 3)
2. **MỌI skill phải đọc channel_config** làm input, không tự fetch from elsewhere
3. **MỌI agent output phải có `channel_id`** để trace
4. **MỌI cost API call phải log** ra JSONL với `cost_usd` field
5. **MỌI Telegram alert phải có `channel` và `job_id`** in title

#### 16.2 QA rules

6. **Max 3 retries per QA gate.** Cứng. Không bypass.
7. **Retry phải targeted.** Không rerun full pipeline khi 1 phần fail.
8. **QA agent phải có schema khác Generator.** Critic mindset.
9. **Failure ở QA gate phải log full context** (input + critic feedback + iteration).
10. **Persona median < threshold → KHÔNG auto-upload.** Phải human approval.

#### 16.3 Content rules

11. **AI disclosure = true** on YouTube upload cho mọi video.
12. **Health niche: medical_safety_checker plugin BẮT BUỘC enabled** nếu category là health.
13. **KHÔNG specific medical advice** trong script (no dosage without disclaimer, no diagnosis).
14. **KHÔNG affiliate links cho supplements** trong description (vi phạm trust signal).
15. **Mỗi script phải có disclaimer** ở description nếu domain plugin có required disclaimer.

#### 16.4 Cost rules

16. **Cost cap per video** ($5 default) — abort job nếu exceed.
17. **Monthly cap per channel** ($60 default) — pause pipeline nếu exceed.
18. **Cost tracking PHẢI accurate** — mọi API call có price model.
19. **Cost alert ở 80% threshold** qua Telegram.

#### 16.5 Operational rules

20. **OAuth tokens KHÔNG ĐƯỢC commit vào Git.** `.gitignore` enforce.
21. **API keys trong env variables**, không trong config files.
22. **Mỗi channel có riêng working_dir** — không share state.
23. **Job artifacts giữ 30 ngày** (cho resume + debug), sau đó archive.
24. **State machine transitions phải atomic** — không có "half-complete" state.

#### 16.6 Quality rules

25. **Hook ≤ 7 giây** — script-editor enforce.
26. **Loop hook mỗi 60-90s** — script-editor enforce.
27. **Câu trung bình < 15 từ** — programmatic check.
28. **Active voice ratio ≥ 70%** — programmatic check.
29. **Subtitle chars/sec ≤ 17** — readable speed, programmatic check.
30. **Audio LUFS = -14 ± 1** — YouTube standard, programmatic check.

### Schema validation

Mọi JSON output từ agent phải pass schema validation **TRƯỚC** khi pass to next stage. Schema files trong `schemas/` directory. Dùng `jsonschema` Python library.

---

## 17. Anti-Patterns

### Những thứ KHÔNG được làm

#### ❌ 17.1 "Universal config" tham vọng

Đừng cố làm 1 config schema có thể accommodate MỌI loại channel có thể tồn tại trên đời. Bắt đầu với schema cho health niche, refactor khi build channel thứ 2.

YAGNI (You Aren't Gonna Need It).

#### ❌ 17.2 "AI generates everything"

Đừng để AI generate 100% visuals từ scratch cho long-form educational. Sẽ:
- Tốn $$$ ($1-10/video chỉ image)
- Character consistency tệ
- Reject rate 30-50%
- "AI slideshow" feel

Hybrid stock + AI image. Tuân thủ tỷ lệ.

#### ❌ 17.3 "More QA gates = better quality"

Đừng nghĩ thêm QA gate = chất lượng cao hơn. Mỗi gate có 5% failure rate. 12 gates → 54% end-to-end pass rate. Latency cộng dồn.

5-6 LLM QA gates đúng chỗ > 12 gates rải rác.

#### ❌ 17.4 "Build dashboard first"

Đừng build React Flow workflow dashboard ở Phase 1. Đó là 2 tháng dev cho 1 nice-to-have. JSONL + Telegram đủ cho 1 user.

Build khi đã có 50+ videos và thấy thực sự cần.

#### ❌ 17.5 "Optimize for SaaS from day 1"

Đã bàn ở turn trước. Không build auth, billing, multi-tenant DB ở Phase 1. Build Tier 1 đúng "Framework-Ready" pattern, scale lên khi Tier 1 proven.

#### ❌ 17.6 "Hardcode tốt vì rõ ràng hơn"

Tránh cám dỗ "tôi chỉ làm 1 kênh, sao phải parameterize". Once you hardcode "Spanish" 30 chỗ, channel thứ 2 mất 1 tuần refactor.

Pattern: viết code như có 5 channels từ đầu.

#### ❌ 17.7 "Persona = role-play character"

Persona KHÔNG phải DM của LLM. Không có "act as María". Persona là **agent với prompt detailed**, output structured JSON, evaluate dựa rubric cụ thể.

Khác biệt: role-play = creative, persona evaluator = critical.

#### ❌ 17.8 "Style DNA chỉ là documentation"

Nếu Style DNA chỉ là JSON file không có code enforce, nó không tồn tại. Phải có enforcement code mỗi nơi (stock query, image prompt, Remotion render, thumbnail gen).

#### ❌ 17.9 "Webhook everything"

Đừng over-engineer event-driven architecture với 20 webhooks giữa các services. Pipeline là sequential, OK để stages call nhau direct trong cùng process.

#### ❌ 17.10 "Trust AI default"

Đừng assume LLM output luôn đúng schema, luôn safe, luôn relevant. Mọi output phải:
- Schema-validated
- Sanity-checked (length, format)
- Content-filtered (safety)
- Cost-tracked

---

## 18. Build Phases

### Phase 0: Foundation (Week 1-2)

**Goal:** Đặt nền tảng kiến trúc.

Tasks:
- [ ] Setup Hermes Agent trên Ubuntu laptop
- [ ] Setup PostgreSQL + Docker Compose
- [ ] Define JSON schemas (channel config, script, scene, persona result, ...)
- [ ] Implement Model Abstraction Layer (Claude + GPT pluggable)
- [ ] Implement JSONL logger
- [ ] Implement filesystem manager (per-channel isolation)
- [ ] Setup Git repo với proper `.gitignore`
- [ ] Tạo channel config đầu tiên: `vida-plena-45/`
- [ ] Define 3 personas profiles cho Vida Plena
- [ ] Define style-dna.json v1.0 cho Vida Plena
- [ ] Setup Telegram bot

**Exit criteria:** Có thể chạy "hello world" job — feed manual idea, log ra JSONL, post Telegram message.

### Phase 1: Core Skills — Script Path (Week 3-6)

**Goal:** Script writer + Script editor reflection loop work end-to-end.

Tasks:
- [ ] Implement `script-writer` skill
- [ ] Implement `script-editor` skill (LLM QA)
- [ ] Implement reflection loop logic (max 3 retries, targeted)
- [ ] Implement `content-planner` skill
- [ ] Implement `idea-editor` skill
- [ ] Test với 10 manual ideas → 10 scripts với QA pass

**Exit criteria:** Có thể feed 1 idea → output script PASS QA. Quality của script "đủ tốt để dùng".

### Phase 2: Asset Pipeline (Week 7-10)

**Goal:** Script → assets → render → video.mp4.

Tasks:
- [ ] Implement `scene-planner` skill
- [ ] Implement `scene-editor` skill
- [ ] Implement `asset-prep` skill (TTS + stock + thumbnail + SEO)
- [ ] Implement `asset-editor` skill
- [ ] Setup Remotion project với composition template
- [ ] Implement `remotion-renderer` skill (Python → Node subprocess)
- [ ] Implement programmatic validators (LUFS, schema, timeline)
- [ ] Add background music selection
- [ ] Add captions burned-in

**Exit criteria:** Feed 1 idea → output finished video.mp4 (10 phút, 1080p, có voiceover + captions + music).

### Phase 3: Evaluation + Upload (Week 11-12)

**Goal:** Persona evaluation + YouTube upload.

Tasks:
- [ ] Implement `persona-evaluator` skill (3 personas parallel)
- [ ] Implement aggregator (median scoring)
- [ ] Implement `youtube-uploader` skill
- [ ] Setup YouTube OAuth flow
- [ ] Implement Telegram approval flow (inline buttons)
- [ ] Test full pipeline end-to-end với 5 videos

**Exit criteria:** Feed 1 idea → video uploaded to YouTube với schedule + AI disclosure. Telegram approval flow work.

### Phase 4: Robustness (Week 13-16)

**Goal:** Hệ thống chịu được failure, có observability.

Tasks:
- [ ] Implement state machine với resume
- [ ] Implement domain plugin: `medical_safety_checker`
- [ ] Implement cost tracking + budget caps
- [ ] Implement `style-drift-detector` (weekly cron)
- [ ] Build terminal TUI (rich library)
- [ ] Build markdown report generator
- [ ] Implement trend-scraper (vidIQ via Claude in Chrome)
- [ ] Write deployment doc

**Exit criteria:** Hệ thống chạy 1 video/tuần autonomous cho 4 tuần. Operator chỉ approve trên Telegram.

### Phase 5: Multi-Channel + Calibration (Month 5-6)

**Goal:** Sẵn sàng cho channel thứ 2.

Tasks:
- [ ] Test add channel mới chỉ qua YAML config (không touch code)
- [ ] Implement calibration loop (compare predicted vs actual analytics)
- [ ] Refine personas dựa trên data thực tế
- [ ] Optimize cost (caching, batching)
- [ ] Document lessons learned

**Exit criteria:** Channel thứ 2 (niche khác hoàn toàn) chạy autonomous trong 1 tuần chỉ bằng cách tạo config mới.

### Sau Phase 5

Khi Tier 2 proven (5 channels của bạn chạy stable 6 tháng, total revenue $5-10k/tháng), evaluate Tier 3:
- Multi-tenant DB
- Auth + billing
- Pricing model
- Sales / marketing strategy

Không trước.

---

## 19. Multi-Channel Operations

### Isolation guarantees

Khi N channels chạy concurrent, các thứ sau **PHẢI** isolated:

| Isolation level | What |
|---|---|
| Filesystem | Mỗi channel có `working_dir/<channel_id>/` riêng |
| Database | Mỗi job row có `channel_id` indexed |
| Logs | Mỗi channel có thư mục logs riêng |
| Cost tracking | Cost accumulate per channel |
| Budget caps | Per-channel monthly cap |
| Telegram | Có thể dùng cùng bot, khác chat_id, hoặc khác bot |
| OAuth tokens | Mỗi channel có file `.oauth.json` riêng |
| Style DNA | Per-channel |
| Personas | Per-channel |
| QA rules | Per-channel |
| Render templates | Có thể share base, override per-channel |

### Concurrent execution

5 channels chạy parallel:
- Mỗi channel có cron schedule riêng
- Hermes Agent process queue jobs, có thể parallel hoặc sequential
- Phase 1-2: sequential OK (1 job at a time)
- Phase 3+: parallel với worker pool (3-5 workers)

### Resource contention

- API rate limits: nếu 5 channels cùng dùng OpenAI account, dễ hit rate limit. Solution: per-channel API key, hoặc rate limiter ở Model Abstraction Layer.
- Render: Remotion CPU-intensive. Render 2 videos đồng thời có thể slow. Solution: render queue với concurrency = 1-2 trên 8-core CPU.
- Storage: mỗi video ~500MB-1GB. 5 channels × 8 video/tháng = ~30GB/tháng. Plan storage growth.

### Adding new channel

Workflow đúng cho channel thứ 6:

```bash
# 1. Tạo config directory
mkdir -p configs/new-channel/{personas,qa-rules,plugins}

# 2. Copy template
cp templates/channel.yaml configs/new-channel/channel.yaml
cp templates/style-dna.json configs/new-channel/style-dna.json
cp templates/persona-template.md configs/new-channel/personas/persona1.md
# ... etc

# 3. Edit configs cho niche mới
# (manual: niche, language, audience, personas, brand voice, ...)

# 4. Setup OAuth cho YouTube channel mới
python scripts/setup_oauth.py --channel new-channel

# 5. Validate config
python scripts/validate_config.py configs/new-channel/

# 6. Run test job
python scripts/run_job.py --channel new-channel --test-mode

# 7. Nếu test pass, enable cron
# (manual: add to crontab hoặc Hermes schedule)
```

KHÔNG cần touch code. Chỉ YAML + persona profiles + style DNA.

---

## 20. Cost Model

### Per-video cost breakdown (ước tính)

| Component | Cost | Notes |
|---|---|---|
| LLM (Claude Sonnet 4.6) | $0.50-0.80 | Tất cả agents combined |
| TTS (ElevenLabs) | $0.30-0.70 | Tùy độ dài, voice model |
| AI images (nếu dùng) | $0.30-1.00 | 5-10 images × $0.04-0.10 |
| Stock footage (Pexels) | $0 | Free tier |
| Render compute | $0 | Local |
| YouTube upload | $0 | API free tier đủ |
| **Total per video** | **$1.10 - $2.50** | 10-phút video |

### Per-month estimate (1 channel, 8 videos/tháng)

- Variable: $9-20/month (LLM + TTS + images)
- Fixed (nếu cần VPS Phase 2): $5-25/month

**Total: $14-45/tháng cho 1 channel.**

### Per-month estimate (5 channels)

- Variable: $45-100/month
- Fixed VPS: $20-50/month (1 server đủ cho 5 channels)
- ElevenLabs subscription: $22-99/month (depending on usage tier)

**Total: $87-249/tháng cho 5 channels.**

### Revenue threshold for break-even

Niche health tiếng Spanish RPM ước tính $3-8 (Spanish market) to $7-12 (mixed US Hispanic + LATAM).

Break-even = $250/tháng / $5 RPM = **50,000 views/tháng total across 5 channels**, hoặc 10,000 views/channel/tháng (modest).

### Cost optimization (Phase 4+)

Khi đã có volume:
- **Prompt caching** (Claude): tiết kiệm 30-50% LLM cost cho repeated prompts
- **Batch processing** (Claude): 50% discount cho non-realtime jobs
- **Self-hosted TTS** (XTTS-v2, OpenVoice): $0 marginal cost sau setup
- **Cached visuals**: reuse stock footage across videos
- **Smaller model for QA**: Haiku 4.5 cho QA agents (8x cheaper than Sonnet)

Potential 50-70% cost reduction sau optimization.

---

## 21. References for Study

### Primary references (đáng đầu tư đọc)

1. **khaoss85/youtube-autopilot**
   - URL: https://github.com/khaoss85/youtube-autopilot
   - Học: State machine implementation, semi-autonomous pipeline
   - Time: 2-3 giờ

2. **botextractai/ai-autogen-multi-agent**
   - URL: https://github.com/botextractai/ai-autogen-multi-agent
   - Học: Writer-critic loop với nested reviewers (= persona evaluator pattern)
   - Time: 1 giờ

3. **openclaw/skills registry**
   - URL: https://github.com/VoltAgent/awesome-openclaw-skills
   - Học: SKILL.md format chuẩn, 13,000+ examples
   - Time: Browse 1-2 giờ

4. **openclaw remotion-excalidraw-tts**
   - URL: https://playbooks.com/skills/openclaw/skills/remotion-excalidraw-tts
   - Học: Python orchestrator → Remotion CLI pattern (gần với asset-prep + render skills)
   - Time: 1 giờ

5. **HKUDS/VideoAgent**
   - URL: https://github.com/HKUDS/VideoAgent
   - Học: Adaptive feedback loops, two-step self-evaluation
   - Time: 1 giờ (skim relevant sections)

### Secondary references

6. **HKUDS/ViMax** — Multi-agent video generation (cinematic)
   - Học pattern: reference image bank, generate-N-pick-best, parallel rendering
   - Không adopt code (Veo cost prohibitive cho use case của chúng ta)

7. **Hermes Agent**
   - URL: https://github.com/nousresearch/hermes-agent
   - Học: Skills loading, agent loop, MCP integration

8. **Reflexion paper (Noah Shinn, 2023)**
   - Foundation cho reflection loop pattern
   - Verbal reinforcement learning concept

9. **Remotion official docs**
   - URL: https://remotion.dev
   - Học: Composition, props-based templating, CLI render

10. **YouTube AI Disclosure Policy 2026**
    - Critical cho compliance
    - https://support.google.com/youtube — search "altered content"

### Tools to learn

- **rich** (Python TUI library) — terminal monitoring
- **python-telegram-bot** — Telegram integration
- **jsonschema** — Schema validation
- **uv** (Astral) — Python package manager dùng bởi Hermes
- **Docker Compose** — Multi-container setup
- **ffmpeg** — Audio normalization, validation

---

## 22. Appendix: SKILL.md Template

Mọi skill follow format này (chuẩn agentskills.io):

````markdown
---
name: script-writer
description: |
  Writes long-form YouTube scripts in any language and niche based on channel
  config. Outputs structured JSON with hook, body sections, loop hooks, and CTA.
  
  USE WHEN:
  - Have selected_idea + channel_config
  - Need 5-15 minute script draft
  - Pipeline stage 3
  
preferred_model: claude-sonnet-4-6
fallback_model: gpt-4o
input_schema: schemas/script-writer-input.json
output_schema: schemas/script-writer-output.json
estimated_cost_usd: 0.04
estimated_duration_sec: 60
---

# Script Writer Skill

## Purpose

Generate a complete YouTube script for a single video idea, following the
channel's brand voice and audience profile.

## Input

```json
{
  "channel_config": { ... },     // Full channel config object
  "selected_idea": { ... },      // From idea-editor output
  "previous_scripts_summary": [] // Last 5 scripts for variety avoidance
}
```

## Output

```json
{
  "channel_id": "...",
  "script_id": "...",
  "title_v1": "...",
  "target_duration_seconds": 600,
  "sections": [ ... ],
  "estimated_word_count": 1500,
  "cta": "..."
}
```

## Mandatory rules

- Hook ≤ 7 seconds (~20 words)
- Loop hook every 60-90 seconds
- Average sentence < 15 words
- Active voice ≥ 70%
- Language: per `channel_config.audience.language`
- Brand voice: per `channel_config.brand_voice_path`
- Avoid topics in `channel_config.niche.avoid_topics`

## Quick start

```bash
python skills/script-writer/run.py \
  --channel-config configs/vida-plena-45/channel.yaml \
  --idea selected_idea.json \
  --output script.json
```

## Files

- `run.py` — Entry point
- `prompts/` — Prompt templates
  - `system.txt`
  - `user.txt`
- `validators.py` — Output schema validation
- `tests/` — Unit tests

## Cost

~$0.04 per call (Claude Sonnet 4.6, ~3,000 tokens out)

## Failure modes

- LLM refuses (rare): retry with adjusted prompt
- Schema invalid: retry once with stricter prompt
- Too short: flag for retry
- Banned topic detected: flag, do not retry, escalate

## Dependencies

- Model Abstraction Layer
- Channel config loader
- Prompt template engine
- JSON schema validator
````

---

## Document changelog

- **v3.0** (2026-05-20): Framework-Ready architecture, Multi-Channel support, learned from extensive research (khaoss85, botextractai, openclaw, HKUDS VideoAgent, ViMax). Replaces v1 (single-channel concept) and v2 (production-grade single channel).
- v2: Single-channel production architecture với 12 QA gates (reduced to 6 LLM + programmatic).
- v1: Initial concept document, simple pipeline.

---

## Final note

Đây không phải document "đọc 1 lần xong build". Đây là **living architecture** sẽ evolve khi build. Quy tắc khi update:

1. Mỗi sửa lớn → bump version + add changelog entry
2. Anti-patterns section grow theo lessons learned thực tế
3. Cost model refine theo data thực
4. Personas refine theo calibration loop

Tài liệu này serve 3 mục đích:
- **Onboarding** — người mới đọc hiểu hệ thống
- **Reference** — khi code, check rules
- **Decision record** — tại sao chọn pattern A thay vì B

Khi có conflict giữa document và code, document wins (refactor code), trừ khi document đã outdated (update document).

— End of document
