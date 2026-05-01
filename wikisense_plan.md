# WikiSense — Full Build Plan v3.0

## Multi-Tenant Knowledge Engine + 3D Graph Intelligence

---

## Table of Contents

1. [Vision & Architecture Overview](#1-vision--architecture-overview)
2. [System Architecture Deep Dive](#2-system-architecture-deep-dive)
3. [Database Schema & Multi-Tenancy](#3-database-schema--multi-tenancy)
4. [The Wiki Compilation Layer](#4-the-wiki-compilation-layer)
5. [Student Mode — Full Spec](#5-student-mode--full-spec)
6. [Org Mode — Procurement Co-Pilot](#6-org-mode--procurement-co-pilot)
7. [Daily Digest & Project Intelligence](#7-daily-digest--project-intelligence)
8. [Audio & Lecture Ingestion](#8-audio--lecture-ingestion)
9. [3D Knowledge Graph Visualisation](#9-3d-knowledge-graph-visualisation)
10. [AI Gap Analysis & Workflow Intelligence](#10-ai-gap-analysis--workflow-intelligence)
11. [Hybrid Search](#11-hybrid-search)
12. [Frontend Architecture](#12-frontend-architecture)
13. [Backend Architecture](#13-backend-architecture)
14. [Authentication & Multi-Tenancy](#14-authentication--multi-tenancy)
15. [Native Apps — Desktop & Mobile](#15-native-apps--desktop--mobile)
16. [Monetisation Strategy](#16-monetisation-strategy)
17. [Open-Core & Licensing Strategy](#17-open-core--licensing-strategy)
18. [Evaluation Framework](#18-evaluation-framework)
19. [GDPR & Data Compliance](#19-gdpr--data-compliance)
20. [CI/CD & Observability](#20-cicd--observability)
21. [Phase-by-Phase Build Plan](#21-phase-by-phase-build-plan)
22. [File & Folder Structure](#22-file--folder-structure)
23. [API Reference](#23-api-reference)
24. [Self-Hosting & Deployment](#24-self-hosting--deployment)
25. [Learning Roadmap](#25-learning-roadmap)
26. [Risk Register](#26-risk-register)

---

## 1. Vision & Architecture Overview

### What You're Building

A single AI knowledge engine powering three user modes, five platforms, and one business model.

| Mode | Target User | Core Job |
|------|-------------|----------|
| **Student Mode** | Individual learners | Upload lectures/papers/notes → auto-wiki → cited Q&A → exam prep |
| **Individual Mode** | Writers, PMs, researchers | Upload project docs → living knowledge base → daily digest → next actions |
| **Org Mode** | Companies, teams | Internal docs + contracts → employee Q&A + Procurement Co-Pilot + incident playbooks |

### Platforms

| Platform | Technology | Local AI Support |
|----------|------------|-----------------|
| Web | SvelteKit (PWA) | No (API keys only) |
| macOS | Tauri v2 (wraps web UI) | ✅ Yes — connects to local Ollama |
| Windows | Tauri v2 (wraps web UI) | ✅ Yes — connects to local Ollama |
| iOS | Capacitor (wraps web UI) | No (API keys only) |
| Android | Capacitor (wraps web UI) | No (API keys only) |

> **Why Tauri over Electron?** Tauri uses the OS's native WebView (WKWebView on macOS, WebView2 on Windows) instead of bundling Chromium. The resulting binary is ~10–15 MB vs ~150 MB for Electron. Tauri's Rust backend also handles native OS features (file system access, system tray, native menus) more efficiently.

> **Why Capacitor for mobile?** Your web app is already a SvelteKit SPA. Capacitor wraps it in a native shell with one command and gives access to native device APIs (camera, file picker, haptics). You do not need to rewrite the app in React Native or Flutter.

### The Core Insight (Karpathy's Wiki Layer)

Most RAG systems are **retrieval machines**: chunk → embed → retrieve → answer. The problem is raw chunks have no memory of each other — two chunks from different documents discussing the same concept are invisible to one another.

WikiSense adds a **synthesis layer** between ingestion and retrieval:

```
Raw Sources (PDF, audio, PPT, URL, voice note)
    ↓
[Extraction + Transcription layer]
    ↓
[LLM reads and writes structured wiki articles per concept]
    ↓
Living Wiki (markdown articles with backlinks + version history)
    ↓                    ↓
Query hits wiki first    Falls back to raw chunks (hybrid search)
    ↓
Cited, synthesised answer + confidence score
```

The wiki is **pre-computed understanding** of your knowledge base. Every night, a linting agent scans it for gaps, contradictions, orphaned concepts, and missing links — and files repair jobs to fill them.

---

## 2. System Architecture Deep Dive

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    CLIENT LAYER                                          │
│                                                                          │
│  Web (SvelteKit PWA)  macOS/Win (Tauri)  iOS/Android (Capacitor)        │
│                                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │ Student UI   │  │ Individual   │  │ Org UI       │  │ Daily       │ │
│  │              │  │ Mode UI      │  │ Procurement  │  │ Digest UI   │ │
│  └──────────────┘  └──────────────┘  └──────────────┘  └─────────────┘ │
│                                                                          │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │    3D Knowledge Graph (desktop/web) ↔ 2D/CoverFlow (mobile)      │  │
│  └───────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────┘
                               ↕ HTTPS / IPC (Tauri)
┌──────────────────────────────────────────────────────────────────────────┐
│                    API LAYER                                             │
│    SvelteKit Server Routes (BFF) + FastAPI (AI processing)              │
│                                                                          │
│  /api/ingest  /api/query  /api/wiki  /api/contracts  /api/graph         │
│  /api/digest  /api/eval   /api/gdpr  /api/study                         │
└──────────────────────────────────────────────────────────────────────────┘
                               ↕
┌──────────────────────────────────────────────────────────────────────────┐
│                    PROCESSING LAYER                                      │
│                                                                          │
│  ┌────────────────┐  ┌─────────────────┐  ┌──────────────────────────┐  │
│  │ Ingestion      │  │ Wiki Compiler   │  │ Procurement Agent        │  │
│  │ Worker         │  │ Agent           │  │ (Claude tool use)        │  │
│  │ (Celery)       │  │ (pluggable LLM) │  │                          │  │
│  └────────────────┘  └─────────────────┘  └──────────────────────────┘  │
│                                                                          │
│  ┌────────────────┐  ┌─────────────────┐  ┌──────────────────────────┐  │
│  │ Audio Worker   │  │ Digest Agent    │  │ Eval Worker              │  │
│  │ (Whisper)      │  │ (Cron)          │  │ (accuracy metrics)       │  │
│  └────────────────┘  └─────────────────┘  └──────────────────────────┘  │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │              Nightly Linting Agent (Cron)                       │    │
│  └─────────────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────────────┘
                               ↕
┌──────────────────────────────────────────────────────────────────────────┐
│                    DATA LAYER                                            │
│                                                                          │
│  ┌───────────────────────┐    ┌──────────────────────────────────────┐  │
│  │ Supabase Postgres+RLS │    │ Supabase pgvector                    │  │
│  │                       │    │ (Embeddings + tsvector hybrid)       │  │
│  │ tenants               │    │                                      │  │
│  │ users                 │    │ wiki_article_embeddings              │  │
│  │ sources               │    │ raw_chunk_embeddings                 │  │
│  │ wiki_articles         │    │ contract_clause_embeddings           │  │
│  │ wiki_article_versions │    └──────────────────────────────────────┘  │
│  │ wiki_links            │                                              │
│  │ contract_analyses     │    ┌──────────────────────────────────────┐  │
│  │ graph_nodes           │    │ Supabase Storage                     │  │
│  │ graph_edges           │    │ (PDFs, audio, PPTs, source files)    │  │
│  │ study_sessions        │    └──────────────────────────────────────┘  │
│  │ flashcards            │                                              │
│  │ digest_logs           │    ┌──────────────────────────────────────┐  │
│  │ eval_results          │    │ Redis                                │  │
│  │ usage_events          │    │ (Celery broker + rate limiting)      │  │
│  └───────────────────────┘    └──────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Database Schema & Multi-Tenancy

### Core Principle: Row-Level Security (RLS)

Every query is automatically filtered by `tenant_id`. No cross-tenant data leakage is possible at the application layer — it is enforced in the database.

```sql
CREATE POLICY "tenant_isolation" ON wiki_articles
  USING (tenant_id = auth.jwt() ->> 'tenant_id');
```

### Schema

```sql
-- TENANTS
CREATE TABLE tenants (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  slug TEXT UNIQUE NOT NULL,
  mode TEXT CHECK (mode IN ('student', 'personal', 'team')) NOT NULL DEFAULT 'personal',
  plan TEXT CHECK (plan IN ('free', 'pro', 'team', 'enterprise')) DEFAULT 'free',
  stripe_customer_id TEXT,
  stripe_subscription_id TEXT,
  usage_this_month JSONB DEFAULT '{"ai_calls": 0, "storage_mb": 0, "sources": 0}',
  llm_config JSONB DEFAULT '{
    "chat_provider": "openai",
    "chat_model": "gpt-4o",
    "chat_base_url": null,
    "embedding_provider": "openai",
    "embedding_model": "text-embedding-3-small",
    "embedding_base_url": null
  }',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- USERS (linked to Clerk)
CREATE TABLE tenant_users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  clerk_user_id TEXT UNIQUE NOT NULL,
  role TEXT CHECK (role IN ('owner', 'admin', 'member')) DEFAULT 'member',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- SOURCE DOCUMENTS
CREATE TABLE sources (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  type TEXT CHECK (type IN ('pdf', 'url', 'audio', 'contract', 'pptx', 'youtube', 'voice_note', 'text')) NOT NULL,
  title TEXT,
  storage_path TEXT,
  url TEXT,
  status TEXT CHECK (status IN ('pending', 'processing', 'compiled', 'error')) DEFAULT 'pending',
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- RAW CHUNKS (for fallback retrieval)
CREATE TABLE raw_chunks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  source_id UUID REFERENCES sources(id) ON DELETE CASCADE,
  content TEXT NOT NULL,
  chunk_index INTEGER,
  token_count INTEGER,
  embedding VECTOR(1536),
  -- Full-text search column (hybrid search)
  content_tsv TSVECTOR GENERATED ALWAYS AS (to_tsvector('english', content)) STORED,
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX raw_chunks_fts ON raw_chunks USING GIN (content_tsv);
CREATE INDEX raw_chunks_embedding ON raw_chunks USING hnsw (embedding vector_cosine_ops);

-- WIKI ARTICLES
CREATE TABLE wiki_articles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  slug TEXT NOT NULL,
  title TEXT NOT NULL,
  content TEXT NOT NULL,
  summary TEXT,
  article_type TEXT CHECK (article_type IN ('concept', 'entity', 'process', 'contract', 'gap', 'lecture', 'project')) DEFAULT 'concept',
  confidence_score FLOAT DEFAULT 1.0,
  source_ids UUID[],
  embedding VECTOR(1536),
  content_tsv TSVECTOR GENERATED ALWAYS AS (to_tsvector('english', coalesce(title, '') || ' ' || coalesce(content, ''))) STORED,
  last_compiled_at TIMESTAMPTZ,
  linting_flags JSONB DEFAULT '[]',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(tenant_id, slug)
);
CREATE INDEX wiki_articles_fts ON wiki_articles USING GIN (content_tsv);
CREATE INDEX wiki_articles_embedding ON wiki_articles USING hnsw (embedding vector_cosine_ops);

-- WIKI ARTICLE VERSIONS (audit trail)
CREATE TABLE wiki_article_versions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  article_id UUID REFERENCES wiki_articles(id) ON DELETE CASCADE,
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  version_number INTEGER NOT NULL,
  content TEXT NOT NULL,
  change_reason TEXT,       -- 'new_source', 'linting_repair', 'manual_edit', 'contradiction_resolved'
  triggered_by_source_id UUID REFERENCES sources(id),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- WIKI LINKS
CREATE TABLE wiki_links (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  from_article_id UUID REFERENCES wiki_articles(id) ON DELETE CASCADE,
  to_article_id UUID REFERENCES wiki_articles(id) ON DELETE CASCADE,
  link_type TEXT CHECK (link_type IN ('references', 'contradicts', 'extends', 'is_part_of', 'related')) DEFAULT 'references',
  context TEXT,
  UNIQUE(from_article_id, to_article_id)
);

-- GRAPH NODES
CREATE TABLE graph_nodes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  article_id UUID REFERENCES wiki_articles(id) ON DELETE CASCADE,
  node_type TEXT NOT NULL,
  x FLOAT, y FLOAT, z FLOAT,
  weight FLOAT DEFAULT 1.0,
  color_tag TEXT,
  metadata JSONB DEFAULT '{}'
);

-- GRAPH EDGES
CREATE TABLE graph_edges (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  from_node_id UUID REFERENCES graph_nodes(id) ON DELETE CASCADE,
  to_node_id UUID REFERENCES graph_nodes(id) ON DELETE CASCADE,
  edge_type TEXT NOT NULL,
  strength FLOAT DEFAULT 1.0
);

-- CONTRACT ANALYSES
CREATE TABLE contract_analyses (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  source_id UUID REFERENCES sources(id) ON DELETE CASCADE,
  supplier_name TEXT,
  contract_date DATE,
  expiry_date DATE,
  auto_renewal BOOLEAN,
  overall_risk_score INTEGER CHECK (overall_risk_score BETWEEN 1 AND 10),
  clauses JSONB NOT NULL,
  negotiation_tactics JSONB,
  missing_clauses TEXT[],
  workflow_suggestions JSONB,
  raw_text TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- STUDY SESSIONS (Student Mode)
CREATE TABLE study_sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  user_id UUID REFERENCES tenant_users(id),
  title TEXT,
  source_ids UUID[],
  article_ids UUID[],
  status TEXT CHECK (status IN ('active', 'completed')) DEFAULT 'active',
  score INTEGER,              -- % correct at end of session
  created_at TIMESTAMPTZ DEFAULT NOW(),
  completed_at TIMESTAMPTZ
);

-- FLASHCARDS (Student Mode)
CREATE TABLE flashcards (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  article_id UUID REFERENCES wiki_articles(id) ON DELETE CASCADE,
  question TEXT NOT NULL,
  answer TEXT NOT NULL,
  difficulty TEXT CHECK (difficulty IN ('easy', 'medium', 'hard')) DEFAULT 'medium',
  times_seen INTEGER DEFAULT 0,
  times_correct INTEGER DEFAULT 0,
  next_review_at TIMESTAMPTZ DEFAULT NOW(),  -- spaced repetition
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- DIGEST LOGS
CREATE TABLE digest_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  digest_type TEXT CHECK (digest_type IN ('daily', 'weekly')) NOT NULL,
  content JSONB NOT NULL,     -- structured digest payload
  sent_at TIMESTAMPTZ DEFAULT NOW()
);

-- QUERY HISTORY
CREATE TABLE query_history (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  user_id UUID REFERENCES tenant_users(id),
  query TEXT NOT NULL,
  answer TEXT,
  citations JSONB,
  mode TEXT CHECK (mode IN ('wiki', 'raw', 'contract', 'hybrid')),
  retrieval_method TEXT,       -- for eval: 'wiki_first', 'raw_only', 'hybrid'
  latency_ms INTEGER,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- EVALUATION RESULTS (AI Quality Metrics)
CREATE TABLE eval_results (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  eval_set_id TEXT NOT NULL,   -- name of the eval dataset used
  question TEXT NOT NULL,
  expected_answer TEXT,
  actual_answer TEXT,
  retrieval_method TEXT,       -- 'wiki_first', 'raw_only', 'hybrid'
  answer_correct BOOLEAN,
  citation_accurate BOOLEAN,
  faithfulness_score FLOAT,    -- 0–1: does the answer stay true to retrieved context?
  latency_ms INTEGER,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- USAGE EVENTS (for billing metering)
CREATE TABLE usage_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  event_type TEXT CHECK (event_type IN ('ai_call', 'source_ingested', 'storage_upload')) NOT NULL,
  quantity INTEGER DEFAULT 1,
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

---

## 4. The Wiki Compilation Layer

### How It Works

When a source is uploaded, a background worker:

1. **Extracts text** from the source (PDF, PPT, audio transcription, URL scrape, etc.)
2. **Chunks** it into 800-token overlapping segments (or clause-aware for contracts)
3. **Embeds** each chunk and stores in `raw_chunks` with both vector and tsvector columns
4. **Sends chunks to the Compiler Agent** with a structured prompt
5. The agent **identifies concepts** in the material
6. For each concept, it **writes or updates a wiki article** — and saves a version snapshot before every update
7. It **discovers links** between concepts and writes them to `wiki_links`
8. It **updates the graph** nodes and edges

### Compiler Agent Prompt Template

```
You are a knowledge compiler. Your job is to read source material and maintain
a structured wiki of concept articles.

You have access to these tools:
- create_article(slug, title, content, summary, article_type)
- update_article(slug, new_content, change_reason)
- create_link(from_slug, to_slug, link_type, context)
- flag_gap(description, related_slugs)

Existing wiki articles in this knowledge base:
{existing_article_summaries}

New source material ({source_type}, chunk {i} of {n}):
---
{chunk_content}
---

Instructions:
1. Identify all distinct concepts, entities, or processes in this material.
2. For each concept, check if an article already exists (by slug).
3. If it exists: determine if new information should update it, or if there is a contradiction.
4. If it does not exist: create a new article in structured markdown.
5. Create backlinks between any concepts that reference each other.
6. Flag any concepts that are referenced but not explained (gaps).
7. Return all tool calls as a JSON array.
```

### Wiki Article Versioning

Every time the compiler calls `update_article`, a snapshot is written to `wiki_article_versions` before the update is applied:

```python
def update_article(slug: str, new_content: str, change_reason: str, source_id: str):
    article = get_article_by_slug(slug)
    # Save current version before overwriting
    save_version(
        article_id=article.id,
        version_number=get_next_version(article.id),
        content=article.content,
        change_reason=change_reason,
        triggered_by_source_id=source_id
    )
    # Apply the update
    article.content = new_content
    article.last_compiled_at = now()
    save_article(article)
```

Users can view the full history of any article and roll back to any previous version from the UI.

### Nightly Linting Agent

Runs as a Supabase Edge Function on a cron schedule:

```typescript
const lintingTasks = [
  "find_orphaned_nodes",     // articles with no links
  "find_contradictions",     // articles where content conflicts
  "find_missing_links",      // mentions of articles in content without a link
  "find_thin_articles",      // articles under 200 words
  "find_stale_articles",     // articles not updated in 30 days with new sources
  "find_coverage_gaps",      // topics mentioned in queries but absent from wiki
  "find_unreviewed_versions" // articles updated by AI but not seen by user
];
```

---

## 5. Student Mode — Full Spec

### Overview

Student Mode is the individual learner experience. The same knowledge engine as Org Mode powers it — the difference is the ingestion sources, the features exposed, and the UI design.

### Supported Source Types

| Source | How | Use Case |
|--------|-----|----------|
| PDF | PyMuPDF extraction | Textbooks, research papers, lecture handouts |
| PowerPoint (.pptx) | python-pptx text + image extraction | Lecture slides |
| Audio (.mp3/.m4a/.wav) | Whisper transcription | Recorded lectures, voice notes |
| Voice note (in-app) | Native mic recording → Whisper | Quick capture of ideas |
| YouTube URL | yt-dlp audio download → Whisper | Lecture videos, tutorials |
| Web URL | Playwright scraper | Online articles, documentation |
| Plain text / Markdown | Direct paste | Notes, essays in progress |

### Features

**1. Auto-Wiki from Lecture Content**
Student uploads a PDF of lecture slides. The compiler agent reads each slide and writes wiki articles per concept. Links are created between related concepts. The student can then navigate the graph to see how topics connect.

**2. Q&A with Citations**
Student asks "What is the difference between supervised and unsupervised learning?" — the engine retrieves from the wiki-first (synthesised understanding) and falls back to raw lecture chunks, returning a cited answer with source page references.

**3. Flashcard Generation**
After any wiki article is created, the student can click "Generate Flashcards". A prompt generates 5–10 Q&A pairs per article. These are stored in `flashcards` with spaced repetition metadata.

```python
def generate_flashcards(article_content: str, difficulty: str = "medium") -> list[dict]:
    prompt = f"""
    Read the following wiki article and generate {10} flashcard-style question/answer pairs.
    Difficulty level: {difficulty}
    
    Rules:
    - Questions should test understanding, not just recall
    - Answers should be 1–3 sentences
    - Return ONLY a JSON array, no preamble
    
    Format: [{{"question": "...", "answer": "...", "difficulty": "easy|medium|hard"}}]
    
    Article:
    {article_content}
    """
    response = llm.chat([{"role": "user", "content": prompt}])
    return json.loads(response)
```

**4. Study Session (Quiz Mode)**
A timed study session presents flashcards one at a time. The student marks each as "knew it" or "missed it". At the end, a score is calculated and weak areas are flagged. Spaced repetition updates `next_review_at` — cards you miss come back sooner.

```typescript
interface StudySessionResult {
  total_cards: number;
  correct: number;
  score_percent: number;
  weak_articles: string[];       // slugs of articles with <60% correct rate
  suggested_review: string[];    // articles to re-read based on errors
}
```

**5. Exam Readiness Score**
A dashboard widget that shows, per subject/topic, what percentage of concepts are well-covered in the knowledge base. Gaps flagged by the linting agent directly reduce the score, telling the student exactly what to study next.

**6. Export**
- **Anki export** — generates a `.apkg` file from all flashcards in a session
- **PDF export** — renders wiki articles as a clean PDF study guide
- **Markdown export** — downloads the wiki as a flat folder of `.md` files (Obsidian-compatible)
- **Notion import** — pushes articles to a Notion database via the Notion API (optional integration)

**7. YouTube Lecture Ingestion**
Student pastes a YouTube URL. The backend uses `yt-dlp` to download the audio track, runs it through Whisper, and treats the transcript like any other source. Chapters (if the video has them) are used as chunk boundaries.

```python
async def ingest_youtube(url: str, tenant_id: str) -> str:
    # Download audio only
    audio_path = await ydl_download_audio(url, output_dir=TMP_DIR)
    # Transcribe with Whisper
    transcript = await whisper_transcribe(audio_path)
    # Create source record and kick off normal ingestion
    source_id = create_source(tenant_id, type='youtube', url=url, title=transcript['title'])
    ingest_source.delay(source_id, tenant_id, transcript['segments'])
    return source_id
```

---

## 6. Org Mode — Procurement Co-Pilot

### Ingestion Pipeline

```python
class ContractPipeline:

    def extract_text(self, pdf_path: str) -> dict:
        """
        Strategy:
        1. Try PyMuPDF first (fast, good for text-based PDFs)
        2. If text yield < 100 chars/page, fall back to pdfplumber
        3. If still poor quality, flag for OCR (pytesseract)
        """
        doc = fitz.open(pdf_path)
        pages = []
        for page_num, page in enumerate(doc):
            text = page.get_text("text")
            if len(text.strip()) < 50:
                text = self._pdfplumber_page(pdf_path, page_num)
            pages.append({"page": page_num + 1, "text": text, "char_count": len(text)})
        return {"pages": pages, "total_pages": len(pages)}

    def smart_chunk(self, pages: list) -> list:
        """Chunk by clause boundaries, not token count."""
        clause_markers = [
            r"^\d+\.\s",
            r"^[A-Z][A-Z\s]{4,}$",
            r"^Article \d+",
            r"^Section \d+",
        ]
        return self._boundary_split(pages, clause_markers)

    def analyse_with_claude(self, text: str) -> dict:
        client = Anthropic()
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=4096,
            tools=[{
                "name": "extract_contract_data",
                "description": "Extract structured data from a contract",
                "input_schema": {
                    "type": "object",
                    "properties": {
                        "supplier_name": {"type": "string"},
                        "contract_date": {"type": "string"},
                        "expiry_date": {"type": "string"},
                        "auto_renewal": {"type": "boolean"},
                        "overall_risk_score": {"type": "integer"},
                        "clauses": {"type": "array"},
                        "missing_clauses": {"type": "array"},
                        "negotiation_tactics": {"type": "array"},
                        "workflow_suggestions": {"type": "array"}
                    },
                    "required": ["supplier_name", "overall_risk_score", "clauses"]
                }
            }],
            messages=[{"role": "user", "content": text}]
        )
        return response
```

### Risk Scoring Matrix

| Clause Type | Green (1–3) | Amber (4–6) | Red (7–9) | Critical (10) |
|-------------|-------------|-------------|-----------|---------------|
| Payment Terms | Net-30, standard | Net-15 | Net-7, interest penalties | Upfront 100% |
| Liability Cap | Capped at contract value | 2x contract | Uncapped | Reverse indemnity |
| Auto-Renewal | 90-day notice | 60-day notice | 30-day notice | Auto-renews with price increase |
| IP Ownership | Clear buyer ownership | Shared | Supplier retains | Work-for-hire reversal |
| Exit Clause | Termination for convenience | 90-day notice | 6-month lock-in | No exit |
| Data Protection | GDPR compliant | Partial | No data clause | Data shared with third parties |

### Customer Support & Incident Response (Org Mode)

Organisations can use their internal knowledge base as a **live playbook**:

- Customer support agents ask "What is our refund policy for Enterprise customers?" — gets a cited answer from internal policy docs
- Account managers ask "What are the next steps for onboarding Client X based on our process docs?" — gets an action plan with steps, owner assignments, and timeline
- On-call engineers ask "How do we respond to a database outage?" — retrieves the runbook articles, highlights the decision tree, and links to related incident post-mortems

This is powered by the same Q&A engine — the value comes from what documents the organisation has ingested.

---

## 7. Daily Digest & Project Intelligence

### Overview

The Digest Agent runs on a schedule (daily or weekly, user-configured) and produces a structured intelligence report about the state of the knowledge base. This is the feature that turns WikiSense from a search tool into a **thinking partner**.

### Digest Content

```json
{
  "digest_type": "daily",
  "generated_at": "2025-09-01T07:00:00Z",
  "tenant_id": "...",
  "sections": {
    "knowledge_base_changes": {
      "new_articles": ["Introduction to Transformers", "Attention Mechanism"],
      "updated_articles": ["BERT — updated with 2 new sources"],
      "new_gaps_detected": ["Positional Encoding not yet documented"],
      "sources_added_yesterday": 3
    },
    "project_progress": {
      "coverage_score": 74,
      "coverage_delta": "+6% since last week",
      "most_queried_topics": ["loss functions", "backpropagation", "optimisers"],
      "unanswered_questions": [
        "What is the difference between Adam and AdamW?"
      ]
    },
    "action_plan": {
      "top_priority": "Upload your backpropagation notes — 4 articles reference it but no source exists",
      "suggested_study_order": [
        "1. Read the Attention Mechanism article (gap-free)",
        "2. Upload your transformer paper PDF to fill the positional encoding gap",
        "3. Run a study session on loss functions (your flashcard score is 54%)"
      ]
    },
    "contract_alerts": {
      "expiring_soon": [
        {"supplier": "AWS", "days_until_expiry": 42, "auto_renewal": true, "action": "Review pricing before auto-renewal"}
      ],
      "high_risk_contracts": []
    }
  }
}
```

### Digest Agent Prompt

```
You are a knowledge base intelligence agent. Review the state of this user's knowledge base
and produce a concise, actionable daily digest.

Current state:
- New sources added in last 24h: {new_sources}
- Articles created/updated: {article_changes}
- Gaps detected by linting: {linting_gaps}
- Most recent queries asked by the user: {recent_queries}
- Flashcard performance this week: {flashcard_stats}
- Contract expiry alerts: {contract_alerts}

Produce a digest with these sections:
1. What changed in your knowledge base today
2. Your current project coverage score and trend
3. Three specific, prioritised next actions (be concrete, not generic)
4. Any urgent alerts (expiring contracts, critical gaps, contradictions)

Be direct and brief. The user reads this over morning coffee.
```

### Delivery

- **In-app:** Dashboard widget, visible on first login each day
- **Email:** Via Resend — plain text summary with deep links back to the app
- **Configurable:** User can set daily (07:00 local time) or weekly (Monday morning)
- **Silence mode:** Can be paused without disabling the underlying analysis

---

## 8. Audio & Lecture Ingestion

### Supported Formats

| Format | Max Size | Notes |
|--------|----------|-------|
| `.mp3` | 500 MB | Standard compressed audio |
| `.m4a` | 500 MB | iPhone voice memos default |
| `.wav` | 500 MB | Uncompressed, larger files |
| `.mp4` / `.mov` | 2 GB | Video — audio track extracted first |
| YouTube URL | n/a | Audio downloaded via yt-dlp |
| In-app voice note | ~60 min | Recorded directly in the app |

### Transcription Pipeline

```python
# backend/services/audio_transcriber.py
import whisper
import yt_dlp

class AudioTranscriber:

    def __init__(self, model_size: str = "base"):
        """
        Model sizes and trade-offs:
        - tiny:   fastest, lowest quality (~32x real-time on CPU)
        - base:   good for clear audio, fast (~16x real-time)
        - small:  recommended default (~8x real-time)
        - medium: high quality, slow (~4x real-time)
        - large:  best quality, very slow — only for GPU or offline desktop
        
        For cloud deployment: use 'small' or API-based Whisper (openai.audio.transcriptions.create)
        For Tauri desktop with GPU: user can configure 'large' in settings
        """
        self.model = whisper.load_model(model_size)

    def transcribe(self, audio_path: str) -> dict:
        result = self.model.transcribe(
            audio_path,
            word_timestamps=True,    # enables chunk-by-timestamp splitting
            language=None            # auto-detect language
        )
        return {
            "text": result["text"],
            "segments": result["segments"],  # [{start, end, text}]
            "language": result["language"]
        }

    def chunk_by_silence(self, segments: list, max_tokens: int = 800) -> list:
        """
        Use Whisper's timestamp segments as natural chunk boundaries.
        Group segments until token budget is hit, then start a new chunk.
        This preserves speech continuity better than token-count splitting.
        """
        chunks = []
        current_chunk = []
        current_tokens = 0

        for seg in segments:
            seg_tokens = estimate_tokens(seg["text"])
            if current_tokens + seg_tokens > max_tokens and current_chunk:
                chunks.append({
                    "text": " ".join(s["text"] for s in current_chunk),
                    "start_time": current_chunk[0]["start"],
                    "end_time": current_chunk[-1]["end"]
                })
                current_chunk = []
                current_tokens = 0
            current_chunk.append(seg)
            current_tokens += seg_tokens

        if current_chunk:
            chunks.append({
                "text": " ".join(s["text"] for s in current_chunk),
                "start_time": current_chunk[0]["start"],
                "end_time": current_chunk[-1]["end"]
            })

        return chunks

    async def download_youtube(self, url: str, output_dir: str) -> str:
        """Download audio-only track from a YouTube URL."""
        ydl_opts = {
            "format": "bestaudio/best",
            "outtmpl": f"{output_dir}/%(id)s.%(ext)s",
            "postprocessors": [{
                "key": "FFmpegExtractAudio",
                "preferredcodec": "mp3",
            }],
            "quiet": True
        }
        with yt_dlp.YoutubeDL(ydl_opts) as ydl:
            info = ydl.extract_info(url, download=True)
            return f"{output_dir}/{info['id']}.mp3"
```

### Long Audio Handling

For audio files over 30 minutes (e.g. 2-hour lectures):

1. Split into 10-minute segments using `pydub` before sending to Whisper
2. Transcribe each segment in parallel (Celery group task)
3. Reassemble transcript in order by segment index
4. Proceed with normal chunking on the reassembled text

### In-App Voice Recording (Tauri/Capacitor)

- **Tauri (desktop):** Use the `tauri-plugin-mic` or call the system microphone via Tauri's Rust invoke bridge
- **Capacitor (mobile):** Use `@capacitor-community/speech-recognition` or record raw audio with `@capacitor/filesystem` and upload to the backend for Whisper processing
- Voice notes are limited to 60 minutes in-app; longer files should be uploaded as files

---

## 9. 3D Knowledge Graph Visualisation

### Technology Stack

```
Desktop/Web:  3d-force-graph (WebGL, Three.js) — full 3D interactive
Mobile:       Custom 2D SVG force-directed graph or CoverFlow-style card stack
```

### Mobile Graph Strategy

The 3D WebGL graph does not perform well on mobile and is difficult to navigate with touch. Two alternatives:

**Option A — 2D Force-Directed Graph (recommended)**
Use `d3-force` to render a 2D graph in an SVG canvas. Nodes are circles, edges are lines. Touch to select a node, which highlights its neighbours and opens the detail panel. Pinch to zoom, drag to pan. This preserves the graph metaphor and is highly performant on mobile.

**Option B — CoverFlow / Card Stack View**
Inspired by Apple's CoverFlow and iOS share sheets: the most-connected nodes in your knowledge base are presented as a scrollable horizontal card stack. Tapping a card opens its wiki article. Each article shows "linked to" as a row of small chips at the bottom. This is more discoverability-focused than graph-topology-focused — good for students browsing concepts.

**Implementation decision:** Build Option A first (2D graph on mobile), and add Option B as an alternative view toggle. Both are less than 2 days of work each given d3-force is already a dependency.

```svelte
<!-- Responsive graph switcher -->
<script>
  import { onMount } from 'svelte';
  let isMobile = false;
  onMount(() => {
    isMobile = window.innerWidth < 768;
  });
</script>

{#if isMobile}
  <Graph2D {graphData} {onNodeClick} />
{:else}
  <KnowledgeGraph3D {graphData} {onNodeClick} />
{/if}
```

### Node Types & Visual Encoding

| Node Type | Shape | Colour | Size |
|-----------|-------|--------|------|
| `concept` | Sphere | Blue (#4A9EFF) | Proportional to connection count |
| `contract` | Cube | Purple (#9B59B6) | Fixed medium |
| `entity` | Cylinder | Teal (#1ABC9C) | Fixed medium |
| `gap` | Tetrahedron | Red (#E74C3C) | Fixed small, pulsing |
| `source` | Flat disc | Grey (#95A5A6) | Fixed small |
| `process` | Torus | Orange (#E67E22) | Proportional |
| `lecture` | Octahedron | Yellow (#F1C40F) | Proportional |

### Graph Interactions

- **Click node** → opens side panel with full wiki article
- **Hover node** → tooltip with summary, risk level, gap flags, version count
- **Click gap node** → shows "What's missing" panel + "Generate article" button
- **Filter toolbar** → toggle node types, filter by risk level, show/hide sources
- **Search** → fly-to camera animation on matching nodes
- **Zoom** → clusters emerge at low zoom, individual nodes at high zoom
- **Version badge** → nodes that have been updated show a version dot; click to see diff

---

## 10. AI Gap Analysis & Workflow Intelligence

### Gap Detection Report

```json
{
  "gaps": [
    {
      "type": "missing_article",
      "description": "3 contracts reference 'Force Majeure' but no wiki article exists",
      "related_articles": ["acme-corp-contract", "beta-ltd-contract"],
      "priority": "high",
      "suggested_action": "Compile a Force Majeure concept article from contract clauses"
    },
    {
      "type": "thin_coverage",
      "description": "GDPR compliance article has only 1 source and 180 words",
      "priority": "medium",
      "suggested_action": "Upload your data processing policies to expand this article"
    },
    {
      "type": "contradiction",
      "description": "Payment terms article says Net-30 but Acme contract states Net-15",
      "priority": "high",
      "suggested_action": "Review which contract takes precedence"
    }
  ],
  "coverage_score": 67,
  "graph_density": 0.34,
  "top_missing_topics": ["SLA templates", "GDPR DPA", "Indemnification limits"]
}
```

### Workflow Suggestion Interface

```typescript
interface WorkflowSuggestion {
  id: string;
  type: "calendar_reminder" | "review_required" | "negotiation_opportunity" | "risk_mitigation" | "study_recommendation";
  priority: "low" | "medium" | "high" | "urgent";
  title: string;
  description: string;
  due_date?: string;
  affected_contracts?: string[];
  estimated_saving?: string;
  action_url?: string;
}
```

---

## 11. Hybrid Search

### Why Hybrid Search

Vector search finds semantically similar content. But users also type exact company names, clause numbers, article titles, or direct phrases. Combining vector similarity with Postgres full-text search, and merging the two ranked lists with Reciprocal Rank Fusion (RRF), gives the best of both worlds.

### Implementation

```python
# backend/services/search.py

async def hybrid_search(
    question: str,
    tenant_id: str,
    table: str,            # 'wiki_articles' or 'raw_chunks'
    limit: int = 10,
    vector_weight: float = 0.7,
    fts_weight: float = 0.3
) -> list[dict]:

    q_embedding = embedder.embed(question)

    # Vector search
    vector_results = supabase.rpc("match_by_vector", {
        "query_embedding": q_embedding,
        "tenant_id": tenant_id,
        "match_count": limit * 2,
        "table_name": table
    }).execute()

    # Full-text search
    fts_results = supabase.from_(table)\
        .select("id, content, ts_rank(content_tsv, websearch_to_tsquery($1)) as fts_rank")\
        .filter("tenant_id", "eq", tenant_id)\
        .filter("content_tsv @@ websearch_to_tsquery($1)")\
        .order("fts_rank", desc=True)\
        .limit(limit * 2)\
        .execute()

    # Reciprocal Rank Fusion (RRF)
    scores = {}
    k = 60  # RRF constant

    for rank, result in enumerate(vector_results.data):
        doc_id = result["id"]
        scores[doc_id] = scores.get(doc_id, {"doc": result, "score": 0})
        scores[doc_id]["score"] += vector_weight * (1 / (k + rank + 1))

    for rank, result in enumerate(fts_results.data):
        doc_id = result["id"]
        scores[doc_id] = scores.get(doc_id, {"doc": result, "score": 0})
        scores[doc_id]["score"] += fts_weight * (1 / (k + rank + 1))

    merged = sorted(scores.values(), key=lambda x: x["score"], reverse=True)
    return [item["doc"] for item in merged[:limit]]
```

### Query Flow (Updated)

```python
async def query(question: str, tenant_id: str, mode: str = "wiki_first") -> QueryResponse:

    # Step 1: Hybrid search on wiki articles
    wiki_results = await hybrid_search(question, tenant_id, "wiki_articles", limit=5)

    # Step 2: Hybrid search on raw chunks (fallback / supplemental)
    chunk_results = await hybrid_search(question, tenant_id, "raw_chunks", limit=5)

    # Step 3: Merge — wiki articles take priority, chunks fill gaps
    context = build_context(wiki_results, chunk_results, mode=mode)

    # Step 4: Generate answer with citations
    answer = llm.chat([
        {"role": "system", "content": QA_SYSTEM_PROMPT},
        {"role": "user", "content": f"Question: {question}\n\nContext:\n{context}"}
    ])

    # Step 5: Log query with retrieval method (for eval)
    log_query(tenant_id, question, answer, retrieval_method=mode)

    return QueryResponse(answer=answer, citations=extract_citations(answer, context))
```

---

## 12. Frontend Architecture

### Tech Stack

```
SvelteKit + TypeScript
Tailwind CSS
shadcn-svelte
3d-force-graph + Three.js     (desktop/web graph)
d3-force                      (mobile 2D graph)
pdfjs-dist                    (PDF viewer)
Svelte stores                 (state management)
@tanstack/svelte-query        (data fetching)
Svelte transitions            (animations)
```

### Page Structure

```
src/routes/
├── (auth)/
│   ├── sign-in/+page.svelte
│   └── sign-up/+page.svelte
├── (app)/
│   ├── +layout.svelte              # App shell, mode switcher (Student / Personal / Org)
│   ├── +layout.server.ts           # Auth guard
│   ├── dashboard/+page.svelte      # Coverage score, digest widget, recent activity
│   ├── sources/
│   │   ├── +page.svelte            # Source library
│   │   └── upload/+page.svelte     # Upload flow (PDF, URL, audio, PPT, YouTube)
│   ├── wiki/
│   │   ├── +page.svelte            # Wiki index with search
│   │   └── [slug]/+page.svelte     # Article view + version history
│   ├── graph/+page.svelte          # Full-screen graph (3D desktop, 2D mobile)
│   ├── ask/+page.svelte            # Q&A chat interface
│   ├── study/                      # Student Mode only
│   │   ├── +page.svelte            # Study dashboard + exam readiness score
│   │   ├── session/+page.svelte    # Active flashcard quiz session
│   │   └── flashcards/+page.svelte # All flashcards, filter by article
│   ├── digest/+page.svelte         # Daily/weekly digest view
│   ├── procurement/                # Org Mode only
│   │   ├── +page.svelte
│   │   ├── upload/+page.svelte
│   │   ├── [id]/+page.svelte
│   │   └── insights/+page.svelte
│   └── settings/
│       ├── +page.svelte
│       ├── members/+page.svelte
│       ├── providers/+page.svelte   # LLM provider config
│       ├── billing/+page.svelte     # Stripe subscription management
│       └── data/+page.svelte        # Export + delete account (GDPR)
```

### Key UI Components

**Source Upload** — drag-and-drop accepting PDF, PPT, MP3, MP4, YouTube URL, voice recording. Real-time status progress ring.

**Wiki Article View** — markdown rendered with backlinks highlighted, sources sidebar, related articles panel, gap banner, version history drawer, mini neighbourhood graph.

**Q&A Interface** — chat-style input, inline citation badges (`[wiki]` vs `[source]`), confidence bar, "View in graph" button.

**Flashcard Session** — full-screen card flip animation, "Knew it / Missed it" buttons, end-of-session score card with weak area breakdown.

**Daily Digest Widget** — dashboard card showing today's action plan, coverage score delta, and urgent alerts. Collapses into a notification dot if no urgent items.

**Version History Drawer** — timeline of all article versions with diff highlighting (additions in green, removals in red). "Restore this version" button.

**Contract Analysis Panel** — risk gauge dial, clause cards colour-coded by risk, negotiation tactics accordion, missing clauses checklist.

**LLM Provider Configuration** — provider selector, base URL field, model name, "Test connection" button, cost estimator based on token usage.

**Billing Page** — current plan, usage meters (AI calls, storage, sources), upgrade/downgrade buttons, Stripe Customer Portal link for invoice history.

**Data Export Page (GDPR)** — "Download all my data" button (triggers background ZIP export), "Delete my account" with confirmation modal and 30-day grace period.

---

## 13. Backend Architecture

### Service Structure

```
backend/
├── api/
│   ├── main.py
│   ├── routers/
│   │   ├── ingest.py
│   │   ├── query.py
│   │   ├── wiki.py
│   │   ├── contracts.py
│   │   ├── graph.py
│   │   ├── study.py           # flashcards, study sessions
│   │   ├── digest.py          # digest generation + history
│   │   ├── eval.py            # evaluation endpoints
│   │   └── gdpr.py            # export + deletion
│   └── middleware/
│       ├── tenant_auth.py
│       ├── rate_limiter.py     # per-tenant API rate limiting
│       └── usage_tracker.py   # records usage_events for billing
├── workers/
│   ├── ingestion_worker.py
│   ├── audio_worker.py        # Whisper transcription
│   ├── compiler_agent.py
│   ├── procurement_agent.py
│   ├── linting_agent.py
│   ├── digest_agent.py
│   └── eval_worker.py
├── services/
│   ├── pdf_extractor.py
│   ├── pptx_extractor.py      # python-pptx
│   ├── audio_transcriber.py   # Whisper
│   ├── youtube_downloader.py  # yt-dlp
│   ├── chunker.py
│   ├── llm_provider.py
│   ├── vector_store.py
│   ├── hybrid_search.py       # RRF implementation
│   ├── graph_builder.py
│   ├── flashcard_generator.py
│   └── gdpr_exporter.py
└── prompts/
    ├── compiler_system.txt
    ├── procurement_system.txt
    ├── linter_system.txt
    ├── qa_system.txt
    ├── flashcard_system.txt
    └── digest_system.txt
```

### LLM Provider Abstraction

```python
# backend/services/llm_provider.py

PROVIDER_DEFAULTS = {
    "openai":     {"base_url": "https://api.openai.com/v1",  "api_key_env": "OPENAI_API_KEY"},
    "anthropic":  {"base_url": "https://api.anthropic.com",  "api_key_env": "ANTHROPIC_API_KEY"},
    "ollama":     {"base_url": "http://localhost:11434/v1",   "api_key": "ollama"},
    "lm_studio":  {"base_url": "http://localhost:1234/v1",    "api_key": "lm-studio"},
    "custom":     {"base_url": None,                          "api_key": "custom"},
}

class LLMProvider:
    def __init__(self, config: dict):
        chat_provider = config.get("chat_provider", "openai")
        defaults = PROVIDER_DEFAULTS[chat_provider]
        self.client = OpenAI(
            base_url=config.get("chat_base_url") or defaults["base_url"],
            api_key=config.get("api_key") or os.getenv(defaults.get("api_key_env", ""), defaults.get("api_key", "local"))
        )
        self.chat_model = config.get("chat_model", "gpt-4o")

        embed_provider = config.get("embedding_provider", "openai")
        embed_defaults = PROVIDER_DEFAULTS[embed_provider]
        self.embed_client = OpenAI(
            base_url=config.get("embedding_base_url") or embed_defaults["base_url"],
            api_key=os.getenv(embed_defaults.get("api_key_env", ""), embed_defaults.get("api_key", "local"))
        )
        self.embedding_model = config.get("embedding_model", "text-embedding-3-small")

    def chat(self, messages: list, **kwargs) -> str:
        response = self.client.chat.completions.create(
            model=self.chat_model, messages=messages, **kwargs
        )
        return response.choices[0].message.content

    def embed(self, text: str) -> list[float]:
        response = self.embed_client.embeddings.create(
            model=self.embedding_model, input=text
        )
        return response.data[0].embedding
```

### Rate Limiting & Usage Tracking

```python
# middleware/usage_tracker.py

class UsageTracker:
    def __init__(self, supabase):
        self.db = supabase

    def track(self, tenant_id: str, event_type: str, quantity: int = 1, metadata: dict = {}):
        self.db.table("usage_events").insert({
            "tenant_id": tenant_id,
            "event_type": event_type,
            "quantity": quantity,
            "metadata": metadata
        }).execute()
        # Also increment the fast counter on tenants.usage_this_month
        self.db.rpc("increment_usage", {
            "p_tenant_id": tenant_id,
            "p_field": event_type,
            "p_amount": quantity
        }).execute()

    def check_limit(self, tenant_id: str, plan: str) -> bool:
        """Returns True if the tenant is within their plan limits."""
        limits = PLAN_LIMITS[plan]
        usage = self.get_usage_this_month(tenant_id)
        return usage["ai_calls"] < limits["ai_calls_per_month"]
```

---

## 14. Authentication & Multi-Tenancy

### Clerk Integration

```typescript
// src/hooks.server.ts
import { withClerkHandler } from "@clerk/sveltekit/server";
export const handle = withClerkHandler();
```

```typescript
// src/routes/(app)/+layout.server.ts
import { redirect } from "@sveltejs/kit";
export const load: LayoutServerLoad = async ({ locals }) => {
  const { userId } = locals.auth();
  if (!userId) throw redirect(303, "/sign-in");
  return { userId };
};
```

### Tenant Resolution

Each Clerk user has `publicMetadata.tenant_id` set at org creation. The `tenant_id` flows through every API call as a JWT claim, and Supabase RLS enforces isolation.

### Org Invite Flow

1. Owner creates org → Clerk org created → tenant row inserted
2. Owner invites email → Clerk sends invite
3. User accepts → webhook fires → `tenant_users` row inserted
4. User's JWT gains `tenant_id` claim

---

## 15. Native Apps — Desktop & Mobile

### Architecture Decision

The web app (SvelteKit) is the single source of truth for all UI logic. Native apps are thin wrappers around it:

```
SvelteKit web app  ──→  Tauri v2 shell   ──→  macOS .app / Windows .exe
                   ──→  Capacitor shell  ──→  iOS .ipa / Android .apk
```

This means you write the UI once and it runs everywhere. Native capabilities (file system, microphone, local AI) are added through native plugins that bridge into the web layer.

### Tauri v2 — macOS & Windows Desktop

**Why Tauri over Electron:**
- Binary size: ~12 MB vs ~150 MB
- Memory usage: ~50 MB vs ~200 MB
- Uses the OS's native WebView (no bundled Chromium)
- Rust backend is fast and safe

**Setting up Tauri:**
```bash
# Add Tauri to existing SvelteKit project
npm install --save-dev @tauri-apps/cli
npx tauri init

# The Tauri config (src-tauri/tauri.conf.json) points to:
# "devUrl": "http://localhost:5173"      (dev)
# "frontendDist": "../build"             (prod)
```

**Local AI on Desktop:**
Tauri's Rust backend can communicate with a locally-running Ollama instance. The user installs Ollama separately (or WikiSense prompts them to). The desktop app's LLM settings panel detects if Ollama is running on `localhost:11434` and switches to it automatically.

```rust
// src-tauri/src/main.rs
#[tauri::command]
async fn check_ollama() -> Result<bool, String> {
    match reqwest::get("http://localhost:11434/api/tags").await {
        Ok(res) => Ok(res.status().is_success()),
        Err(_) => Ok(false),
    }
}
```

**Tauri-specific features:**
- Native file picker (drag-and-drop files from Finder/Explorer directly into the app)
- System tray icon with "Quick capture" voice note
- Native OS notifications for digest alerts and expiring contracts
- Menu bar integration (macOS: File → Upload, Edit → Settings)
- Auto-updater (Tauri's built-in update mechanism)

**Build commands:**
```bash
npm run tauri build         # builds for current platform
npm run tauri build -- --target aarch64-apple-darwin   # macOS Apple Silicon
npm run tauri build -- --target x86_64-pc-windows-msvc # Windows
```

**Distribution:**
- macOS: distribute as a `.dmg` via GitHub Releases (or Mac App Store in future)
- Windows: distribute as an `.msi` installer via GitHub Releases

### Capacitor — iOS & Android

**Setup:**
```bash
npm install @capacitor/core @capacitor/cli
npx cap init WikiSense com.wikisense.app
npm install @capacitor/ios @capacitor/android
npx cap add ios
npx cap add android

# After every web build:
npm run build && npx cap sync
```

**Capacitor plugins needed:**
```bash
npm install @capacitor/filesystem          # file access
npm install @capacitor/share               # share sheet
npm install @capacitor/local-notifications # digest alerts
npm install @capacitor-community/speech-recognition  # voice notes
npm install @capacitor/haptics             # feedback on flashcard interactions
```

**Mobile-specific considerations:**
- The 3D graph is replaced with the 2D d3-force graph (automatically via the responsive switcher)
- File upload uses the Capacitor file picker plugin instead of the web file input
- Voice notes use `@capacitor-community/speech-recognition` or a raw audio recording plugin + backend Whisper
- Local AI is not available on mobile (device GPU is not accessible to web views)
- The app prompts mobile users to enter their API key (OpenAI or Anthropic) in Settings

**Build & Distribution:**
```bash
npx cap open ios      # Opens Xcode — build and archive from there
npx cap open android  # Opens Android Studio — build APK/AAB from there
```

- iOS: distribute via TestFlight for beta, App Store for production
- Android: distribute via Google Play (or direct `.apk` for sideloading)

### Environment Detection

The SvelteKit app detects which shell it is running in and adjusts behaviour:

```typescript
// src/lib/platform.ts
import { Capacitor } from '@capacitor/core';

export const platform = {
  isMobile: Capacitor.isNativePlatform(),
  isDesktop: typeof window !== 'undefined' && (window as any).__TAURI__,
  isWeb: typeof window !== 'undefined' && !(window as any).__TAURI__ && !Capacitor.isNativePlatform(),
  canUseLocalAI: typeof window !== 'undefined' && (window as any).__TAURI__,
};
```

---

## 16. Monetisation Strategy

### Model: Open-Core SaaS

The open-core model is used by Posthog, Metabase, Cal.com, and Supabase itself. The core engine is free and open source. The cloud-hosted version adds managed infrastructure, team features, and higher limits — and that is what you charge for.

```
Open Source (MIT licence)          Cloud Hosted (paid)
─────────────────────────          ────────────────────
RAG pipeline                  +    Managed hosting (no setup)
Wiki compiler                 +    Email digests
Hybrid search                 +    SSO / SAML (Enterprise)
Self-hosted deployment        +    Priority support SLA
All local AI features         +    Advanced analytics
Procurement Co-Pilot          +    Higher usage limits
                              +    Team management dashboard
```

Users who self-host get everything for free. Users who want "just works, no servers" pay for the cloud.

### Pricing Tiers

| Plan | Price | Who For | Limits |
|------|-------|---------|--------|
| **Free** | $0/mo | Hobbyists, students trying it out | 3 sources/month, 100 AI calls/month, 500 MB storage |
| **Student** | $8/mo | Individual students | 50 sources/month, 2,000 AI calls, 5 GB storage, email digest, flashcards |
| **Pro** | $18/mo | Writers, PMs, researchers | 200 sources/month, 10,000 AI calls, 20 GB storage, all features |
| **Team** | $15/user/mo | Small orgs (min 3 users) | Unlimited sources, 50k AI calls/mo shared, SSO, 100 GB storage |
| **Enterprise** | Custom | Large orgs | Unlimited everything, on-prem option, SLA, dedicated support |

> **Self-hosted is always free.** The binary works with no licence key. This is a feature, not a bug — it drives developer trust and word-of-mouth, and developers inside big companies advocate for the paid cloud version once they have personally validated the product.

### Stripe Integration

```typescript
// src/routes/api/billing/checkout/+server.ts
import Stripe from 'stripe';

export async function POST({ request, locals }) {
  const stripe = new Stripe(STRIPE_SECRET_KEY);
  const { planId } = await request.json();
  const { userId, tenantId } = locals.auth();

  const session = await stripe.checkout.sessions.create({
    mode: 'subscription',
    customer_email: user.email,
    line_items: [{ price: STRIPE_PRICE_IDS[planId], quantity: 1 }],
    success_url: `${BASE_URL}/settings/billing?success=true`,
    cancel_url: `${BASE_URL}/settings/billing`,
    metadata: { tenantId }
  });

  return json({ url: session.url });
}
```

```typescript
// src/routes/api/webhooks/stripe/+server.ts
export async function POST({ request }) {
  const event = stripe.webhooks.constructEvent(
    await request.text(),
    request.headers.get('stripe-signature'),
    STRIPE_WEBHOOK_SECRET
  );

  if (event.type === 'checkout.session.completed') {
    const { tenantId } = event.data.object.metadata;
    await updateTenantPlan(tenantId, event.data.object.subscription);
  }

  if (event.type === 'customer.subscription.deleted') {
    await downgradeTenantToFree(event.data.object.metadata.tenantId);
  }

  return new Response(null, { status: 200 });
}
```

### Usage Metering

Every AI call, source ingestion, and storage upload is logged to `usage_events`. A nightly cron job aggregates these into `tenants.usage_this_month`. If a tenant exceeds their plan's limits, subsequent AI calls return a `402 Payment Required` with an upgrade prompt.

---

## 17. Open-Core & Licensing Strategy

### Licence: MIT for the Core

Use the **MIT licence** for the entire repository. This is the most permissive and trust-building option. Anyone can fork it, self-host it, modify it, and even build a commercial product on top of it.

**Why not AGPL?** AGPL forces anyone who uses your code in a network service to open-source their modifications. This sounds protective but in practice it scares away enterprise users and complicates integrations. Companies like HashiCorp moved to BSL; the community backlash was significant. Start with MIT and earn trust.

### What Protects Your Cloud Business

Your competitive advantage is not the code — it is:
1. **Managed infrastructure** — zero setup, always-on, auto-updated
2. **Integrations** — Stripe billing, Resend email, Clerk auth are wired up
3. **Support** — you respond to issues, the self-hoster is on their own
4. **Brand and distribution** — your marketing, app store listings, and community

None of these are in the open-source repository.

### Repository Structure

```
wikisense/          ← Public MIT repo (everything)
  core/             ← The AI engine, all of it
  apps/web/         ← SvelteKit app
  apps/desktop/     ← Tauri config
  apps/mobile/      ← Capacitor config
  cloud/            ← Deployment configs, Stripe wiring (still MIT, but cloud-specific)
  docs/             ← Documentation site (built with Starlight or Docusaurus)
  README.md         ← "Self-host in 5 minutes" + "Use our cloud" CTA
```

### Open Source Portfolio Strategy

Publishing this on GitHub under MIT:
- Every commit is a public portfolio artifact — frontier labs look at GitHub
- The `eval/` directory (your accuracy benchmarks) is the standout item — it proves scientific rigour
- Write a `RESEARCH.md` documenting your wiki-first vs raw-chunk accuracy findings
- A well-maintained open-source project signals product thinking, not just coding

---

## 18. Evaluation Framework

### Why This Matters

This section is the most important for your **applied AI portfolio goal**. Frontier labs do not just want to see that you built an AI product. They want to see that you *measured whether it works* and iterated based on evidence.

### Eval Dataset

Create a hand-labelled eval set of 50–100 Q&A pairs from your test documents:

```json
[
  {
    "id": "eval-001",
    "question": "What is the termination notice period in the Acme contract?",
    "expected_answer": "90 days written notice is required",
    "relevant_article_slugs": ["acme-corp-contract", "termination-clauses"],
    "difficulty": "easy"
  },
  {
    "id": "eval-002",
    "question": "How does attention differ from convolution in neural networks?",
    "expected_answer": "Attention considers all positions in the sequence globally, while convolution uses a local fixed-size kernel...",
    "relevant_article_slugs": ["attention-mechanism", "convolutional-networks"],
    "difficulty": "hard"
  }
]
```

### Metrics

```python
# backend/workers/eval_worker.py

class EvalWorker:

    def run_eval(self, eval_set: list[dict], retrieval_method: str, tenant_id: str):
        results = []
        for item in eval_set:
            start = time.time()
            response = query(item["question"], tenant_id, mode=retrieval_method)
            latency = (time.time() - start) * 1000

            result = {
                "question": item["question"],
                "expected": item["expected_answer"],
                "actual": response.answer,
                "retrieval_method": retrieval_method,
                "latency_ms": latency,
                "answer_correct": self.grade_answer(item["expected_answer"], response.answer),
                "citation_accurate": self.check_citations(item["relevant_article_slugs"], response.citations),
                "faithfulness_score": self.check_faithfulness(response.answer, response.context),
            }
            results.append(result)
            save_eval_result(tenant_id, result)

        return self.summarise(results)

    def grade_answer(self, expected: str, actual: str) -> bool:
        """Use an LLM as a judge to determine if the answer is correct."""
        prompt = f"""
        Expected answer: {expected}
        Actual answer: {actual}
        
        Is the actual answer factually equivalent to the expected answer?
        Respond with only YES or NO.
        """
        verdict = llm.chat([{"role": "user", "content": prompt}])
        return verdict.strip().upper() == "YES"

    def summarise(self, results: list) -> dict:
        total = len(results)
        return {
            "total_questions": total,
            "answer_accuracy": sum(r["answer_correct"] for r in results) / total,
            "citation_accuracy": sum(r["citation_accurate"] for r in results) / total,
            "avg_faithfulness": sum(r["faithfulness_score"] for r in results) / total,
            "avg_latency_ms": sum(r["latency_ms"] for r in results) / total,
        }
```

### A/B Comparison: Wiki-First vs Raw-Only vs Hybrid

Run the same eval set with all three retrieval methods and log the results. This gives you a table like:

| Method | Accuracy | Citation Accuracy | Faithfulness | Avg Latency |
|--------|----------|-------------------|--------------|-------------|
| raw_only | 61% | 74% | 0.72 | 890 ms |
| wiki_first | 78% | 89% | 0.88 | 1,240 ms |
| hybrid | 82% | 91% | 0.90 | 1,100 ms |

This table — even with your own small eval set — is a legitimate research finding. Write it up in `RESEARCH.md` with methodology notes. This is what gets you an interview at a frontier lab.

---

## 19. GDPR & Data Compliance

### Why This Applies To You

You are based in France (Grand Est). Under GDPR, any product you operate that processes personal data of EU residents must comply. Since your users upload documents that may contain personal data (contracts with names, lecture notes, etc.), you are a data processor.

### Required Features

**Data Export (Article 20 — Data Portability)**
User clicks "Download my data" in Settings → Data. A background job assembles:
- All wiki articles (as Markdown files)
- All source metadata (not the original files — those are stored in Supabase Storage)
- All flashcards and study session history
- All query history
- All contract analyses

These are zipped and a download link is emailed via Resend.

```python
# backend/services/gdpr_exporter.py

async def export_tenant_data(tenant_id: str, user_email: str):
    zip_path = f"/tmp/wikisense_export_{tenant_id}.zip"
    with zipfile.ZipFile(zip_path, "w") as zf:
        # Wiki articles as markdown
        articles = get_all_articles(tenant_id)
        for a in articles:
            zf.writestr(f"wiki/{a.slug}.md", a.content)

        # Query history as JSON
        queries = get_query_history(tenant_id)
        zf.writestr("query_history.json", json.dumps(queries, indent=2))

        # Flashcards as JSON
        cards = get_flashcards(tenant_id)
        zf.writestr("flashcards.json", json.dumps(cards, indent=2))

    # Upload to Supabase Storage with a signed URL (expires in 24h)
    signed_url = upload_and_sign(zip_path, expiry=86400)
    send_export_email(user_email, signed_url)
```

**Account Deletion (Article 17 — Right to Erasure)**

User requests deletion → 30-day grace period (can cancel) → all tenant data purged:

```sql
-- Cascading deletes handle all related tables via ON DELETE CASCADE
DELETE FROM tenants WHERE id = $1;
-- This cascades to: tenant_users, sources, wiki_articles, wiki_article_versions,
-- raw_chunks, wiki_links, contract_analyses, study_sessions, flashcards,
-- digest_logs, query_history, eval_results, usage_events
```

**Privacy Policy**
You must publish a privacy policy explaining:
- What data you collect
- Why you collect it
- How long you keep it
- Who you share it with (Supabase, Clerk, Stripe, Resend, OpenAI/Anthropic for API users)
- How users can exercise their rights

**Data Processing Agreements**
You need DPAs with: Supabase, Clerk, Stripe, Resend. All of these provide standard DPAs — sign them via their portals.

---

## 20. CI/CD & Observability

### GitHub Actions — CI Pipeline

```yaml
# .github/workflows/ci.yml
name: CI

on: [push, pull_request]

jobs:
  test-backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v4
        with: { python-version: "3.11" }
      - run: pip install -r backend/requirements.txt --break-system-packages
      - run: pytest backend/tests/ -v --cov=backend

  test-frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: "20" }
      - run: npm ci
      - run: npm run check   # TypeScript type check
      - run: npm run test     # Vitest unit tests

  build-desktop:
    runs-on: macos-latest
    needs: [test-frontend]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: "20" }
      - uses: dtolnay/rust-toolchain@stable
      - run: npm ci && npm run tauri build
```

### GitHub Actions — CD Pipeline

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy-web:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm run build
      - uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}

  deploy-backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: superfly/flyctl-actions/setup-flyctl@master
      - run: flyctl deploy --remote-only
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
```

### Error Tracking — Sentry

```typescript
// src/hooks.client.ts
import * as Sentry from "@sentry/sveltekit";

Sentry.init({
  dsn: PUBLIC_SENTRY_DSN,
  tracesSampleRate: 0.2,   // capture 20% of transactions for performance
});
export const handleError = Sentry.handleErrorWithSentry();
```

```python
# backend/api/main.py
import sentry_sdk
from sentry_sdk.integrations.fastapi import FastApiIntegration
from sentry_sdk.integrations.celery import CeleryIntegration

sentry_sdk.init(
    dsn=os.getenv("SENTRY_DSN"),
    integrations=[FastApiIntegration(), CeleryIntegration()],
    traces_sample_rate=0.2,
)
```

### Structured Logging

```python
# backend/services/logger.py
import structlog

log = structlog.get_logger()

# Usage in workers:
log.info("wiki_article_created",
    tenant_id=tenant_id,
    article_slug=slug,
    source_id=source_id,
    token_count=token_count
)

log.error("ingestion_failed",
    tenant_id=tenant_id,
    source_id=source_id,
    error=str(e),
    exc_info=True
)
```

### Health Checks

```python
# backend/api/routers/health.py
@router.get("/health")
async def health():
    checks = {
        "database": await check_db(),
        "redis": await check_redis(),
        "storage": await check_supabase_storage(),
    }
    all_ok = all(v == "ok" for v in checks.values())
    return JSONResponse(content=checks, status_code=200 if all_ok else 503)
```

---

## 21. Phase-by-Phase Build Plan

### Phase 0 — Foundation (Days 1–7)

**Goal:** Running stack, auth, database, first file upload

| Day | Task | Output |
|-----|------|--------|
| 1 | Scaffold SvelteKit, install Clerk, configure Supabase | Auth works end-to-end |
| 2 | Run all SQL migrations, enable RLS, verify tenant isolation | Schema live |
| 3 | Build source upload UI (drag-drop, Supabase Storage) | Files upload |
| 4 | Set up FastAPI, Celery + Redis | Workers running |
| 5 | Build PDF extractor (PyMuPDF + pdfplumber + OCR fallback) | Text from 5 real PDFs |
| 6 | Build chunker (overlap + clause-aware) | Chunks stored with tsvector |
| 7 | Integrate OpenAI embeddings, store in pgvector, test similarity search | Search working |

### Phase 1 — Core RAG + Wiki (Days 8–20)

**Goal:** Ask a question, get a cited answer; wiki articles exist and are versioned

| Day | Task | Output |
|-----|------|--------|
| 8–9 | Build compiler agent, write first wiki articles from a PDF | Articles in DB |
| 10 | Add versioning — save snapshot before every article update | Version history works |
| 11 | Build wiki article viewer (markdown, backlinks, version history drawer) | Articles readable |
| 12 | Build hybrid search (pgvector + tsvector + RRF) | Better search results |
| 13 | Build Q&A endpoint (wiki-first hybrid retrieval) | Cited answers work |
| 14 | Build Q&A UI (chat interface, citation badges) | Full Q&A experience |
| 15 | Build wiki index page and backlink display | Wiki navigable |
| 16 | Build nightly linting agent (run manually for now) | Gap report generated |
| 17 | Display gap alerts in dashboard + coverage score | Gaps visible |
| 18 | Write eval dataset (50 Q&A pairs from test docs) | Eval set exists |
| 19 | Run eval: wiki-first vs raw-only, log results to eval_results | First accuracy numbers |
| 20 | Testing, edge cases, fix loading states | Phase 1 stable |

### Phase 2 — Audio + Student Mode (Days 21–30)

**Goal:** Ingest lectures, generate flashcards, study sessions working

| Day | Task | Output |
|-----|------|--------|
| 21 | Set up Whisper, build audio transcription pipeline | MP3 transcribed |
| 22 | Handle long audio (10-min segment splitting, parallel transcription) | 2-hour lecture works |
| 23 | Add yt-dlp YouTube ingestion | YouTube URL → wiki articles |
| 24 | Add PPTX extraction (python-pptx) | Lecture slides ingested |
| 25 | Build flashcard generator endpoint | 10 flashcards per article |
| 26 | Build flashcard UI (flip animation, Knew it / Missed it) | Study session works |
| 27 | Implement spaced repetition logic (next_review_at updates) | Smarter review schedule |
| 28 | Build exam readiness score dashboard widget | Score visible |
| 29 | Build data export (Markdown zip, Anki .apkg) | Export works |
| 30 | Testing with real lecture PDFs and MP3s | Phase 2 stable |

### Phase 3 — 3D Graph (Days 31–38)

**Goal:** Interactive 3D knowledge graph (desktop/web) + 2D mobile fallback

| Day | Task | Output |
|-----|------|--------|
| 31 | Install 3d-force-graph, build graph data API | Graph endpoint returns nodes + edges |
| 32 | Render basic 3D graph (all nodes visible) | Graph visible on desktop |
| 33 | Custom node geometry, colours by type, size by connection count | Graph reads semantically |
| 34 | Click → detail panel, hover → tooltip with version count + gaps | Interaction working |
| 35 | Gap nodes pulse, filter toolbar, search fly-to animation | Navigation working |
| 36 | Build 2D d3-force graph component for mobile | 2D graph works on mobile |
| 37 | Responsive switcher (3D on desktop, 2D on mobile) | Correct graph per platform |
| 38 | Graph performance optimisation (level of detail, node clustering) | Smooth at 500+ nodes |

### Phase 4 — Procurement Co-Pilot (Days 39–50)

**Goal:** Upload contract → full risk analysis → graph integration

| Day | Task | Output |
|-----|------|--------|
| 39–40 | Build procurement agent (Claude tool use, structured JSON) | Clauses extracted |
| 41 | Risk scoring matrix, map raw output to risk levels | Risk scores assigned |
| 42 | Store analyses in DB, create graph nodes for suppliers + clauses | Contract in graph |
| 43–44 | Build contract analysis UI (risk gauge, clause cards, tactics) | Full contract view |
| 45 | Cross-contract insights agent (renewals, consolidation) | Insight cards generated |
| 46 | Workflow suggestions display | Suggestions visible |
| 47 | Incident playbook Q&A — test with internal policy docs | Playbook Q&A works |
| 48–50 | Test with 10 real contracts, edge case handling | Phase 4 stable |

### Phase 5 — Daily Digest (Days 51–55)

**Goal:** Daily and weekly intelligence reports working, email delivery

| Day | Task | Output |
|-----|------|--------|
| 51 | Build digest agent prompt + structured output | Digest JSON generated |
| 52 | Build digest API endpoint + cron schedule (Supabase Edge Function) | Auto-runs daily |
| 53 | Build digest dashboard widget (in-app display) | Visible on dashboard |
| 54 | Resend email integration — send digest to user email | Email lands in inbox |
| 55 | User preference UI (daily vs weekly, time of day, on/off per section) | Digest configurable |

### Phase 6 — Monetisation (Days 56–65)

**Goal:** Stripe billing live, usage metering, pricing page

| Day | Task | Output |
|-----|------|--------|
| 56 | Stripe products and prices set up in dashboard | Price IDs exist |
| 57 | Checkout flow (create session, redirect to Stripe) | Can start a subscription |
| 58 | Stripe webhooks (subscription created, cancelled, past due) | Plan updates on event |
| 59 | Usage metering (track AI calls, sources, storage to usage_events) | All usage logged |
| 60 | Plan limit enforcement (402 when over limit, upgrade prompt) | Limits enforced |
| 61 | Billing settings page (current plan, usage meters, upgrade button) | Users can manage plan |
| 62 | Stripe Customer Portal integration (invoice history, card management) | Self-serve billing |
| 63 | Pricing page (public, clear tier comparison table) | Marketing page live |
| 64 | Free plan onboarding flow (guided tour with sample data) | Smooth first run |
| 65 | Test full purchase → use → upgrade → cancel cycle | Billing stable |

### Phase 7 — Desktop & Mobile Apps (Days 66–80)

**Goal:** Native macOS, Windows, iOS, Android apps released

| Day | Task | Output |
|-----|------|--------|
| 66 | Add Tauri v2 to project, configure for SvelteKit | Tauri dev mode working |
| 67 | Implement Rust health check for Ollama detection | Desktop detects local AI |
| 68 | Native file picker integration (drag files from Finder/Explorer) | Native file drop works |
| 69 | System tray icon + "Quick capture" voice note shortcut | Tray working on macOS |
| 70 | OS notifications for digest alerts | Native notifications working |
| 71 | macOS build, test on Apple Silicon + Intel | .dmg builds clean |
| 72 | Windows build, test on Windows 11 | .msi builds clean |
| 73 | Add Capacitor to project, configure iOS + Android | Capacitor sync working |
| 74 | Capacitor file picker plugin | Mobile file upload works |
| 75 | Capacitor local notifications for digest alerts | Mobile notifications work |
| 76 | Voice note recording on mobile (raw audio → backend Whisper) | Mobile voice notes work |
| 77 | 2D graph verified on iPhone + Android (responsive switcher test) | Graph works on mobile |
| 78 | iOS TestFlight build submitted | TestFlight invite sent |
| 79 | Android APK / Play Store internal track submitted | Android build uploaded |
| 80 | Tauri auto-updater configured | Desktop app can self-update |

### Phase 8 — CI/CD, Observability & Compliance (Days 81–90)

**Goal:** Production-ready: monitored, tested, GDPR-compliant

| Day | Task | Output |
|-----|------|--------|
| 81 | GitHub Actions CI: pytest + vitest + TypeScript check on every push | CI green |
| 82 | GitHub Actions CD: auto-deploy to Vercel + Fly.io on main merge | CD working |
| 83 | Sentry error tracking in frontend + backend + Celery workers | Errors reported |
| 84 | Structured logging in all Python workers (structlog) | Logs searchable |
| 85 | Health check endpoints, uptime monitoring (Better Uptime) | Uptime alerts configured |
| 86 | GDPR data export endpoint + email delivery via Resend | Export works |
| 87 | Account deletion flow (30-day grace period, cascade delete) | Deletion works |
| 88 | Privacy policy + Terms of Service published | Legal pages live |
| 89 | Sign DPAs with Supabase, Clerk, Stripe, Resend, OpenAI/Anthropic | DPAs signed |
| 90 | RLS penetration test (try to query cross-tenant data) | No leakage confirmed |

### Phase 9 — Open Source Release (Days 91–100)

**Goal:** Public GitHub release, contributor-ready repo, portfolio-ready

| Day | Task | Output |
|-----|------|--------|
| 91 | Write `RESEARCH.md` — wiki-first vs hybrid eval findings with table | Research doc published |
| 92 | Write full `README.md` — what it is, screenshots, one-line deploy | Professional README |
| 93 | Write `CONTRIBUTING.md` — code style, PR process, issue templates | Contributor-ready |
| 94 | Write `docs/` site (Starlight) — setup guide, API reference, architecture | Docs site live |
| 95 | Clean up code, remove debug logs, consistent naming | Clean codebase |
| 96 | Docker Compose — full local dev stack in one command | One-command setup works |
| 97 | Write self-hosting guide — Railway, Fly.io, VPS options | Deploy guides written |
| 98 | Load testing (Locust) — 100 concurrent users, identify bottlenecks | Performance report |
| 99 | Fix top 3 performance issues found in load test | App stable under load |
| 100 | Cut v1.0.0 release tag, write changelog, post on HN/Reddit | Project is public |

---

## 22. File & Folder Structure

```
wikisense/
├── apps/
│   ├── web/                        # SvelteKit (primary UI — also used by Tauri + Capacitor)
│   │   ├── src/
│   │   │   ├── routes/
│   │   │   │   ├── (auth)/
│   │   │   │   │   ├── sign-in/+page.svelte
│   │   │   │   │   └── sign-up/+page.svelte
│   │   │   │   ├── (app)/
│   │   │   │   │   ├── +layout.svelte
│   │   │   │   │   ├── +layout.server.ts
│   │   │   │   │   ├── dashboard/+page.svelte
│   │   │   │   │   ├── sources/+page.svelte
│   │   │   │   │   ├── wiki/+page.svelte
│   │   │   │   │   ├── wiki/[slug]/+page.svelte
│   │   │   │   │   ├── graph/+page.svelte
│   │   │   │   │   ├── ask/+page.svelte
│   │   │   │   │   ├── study/+page.svelte
│   │   │   │   │   ├── study/session/+page.svelte
│   │   │   │   │   ├── digest/+page.svelte
│   │   │   │   │   ├── procurement/+page.svelte
│   │   │   │   │   └── settings/
│   │   │   │   │       ├── +page.svelte
│   │   │   │   │       ├── billing/+page.svelte
│   │   │   │   │       ├── members/+page.svelte
│   │   │   │   │       ├── providers/+page.svelte
│   │   │   │   │       └── data/+page.svelte
│   │   │   │   └── api/
│   │   │   │       ├── ingest/+server.ts
│   │   │   │       ├── query/+server.ts
│   │   │   │       ├── wiki/+server.ts
│   │   │   │       ├── contracts/+server.ts
│   │   │   │       ├── graph/+server.ts
│   │   │   │       ├── study/+server.ts
│   │   │   │       ├── digest/+server.ts
│   │   │   │       ├── eval/+server.ts
│   │   │   │       ├── gdpr/+server.ts
│   │   │   │       └── webhooks/
│   │   │   │           ├── stripe/+server.ts
│   │   │   │           └── clerk/+server.ts
│   │   │   ├── lib/
│   │   │   │   ├── components/
│   │   │   │   │   ├── ui/                      # shadcn-svelte
│   │   │   │   │   ├── knowledge-graph/
│   │   │   │   │   │   ├── KnowledgeGraph3D.svelte
│   │   │   │   │   │   ├── KnowledgeGraph2D.svelte  # mobile
│   │   │   │   │   │   ├── NodeDetailPanel.svelte
│   │   │   │   │   │   ├── GraphFilters.svelte
│   │   │   │   │   │   └── GraphSearch.svelte
│   │   │   │   │   ├── wiki/
│   │   │   │   │   │   ├── ArticleView.svelte
│   │   │   │   │   │   ├── ArticleIndex.svelte
│   │   │   │   │   │   ├── BacklinkPanel.svelte
│   │   │   │   │   │   └── VersionHistoryDrawer.svelte
│   │   │   │   │   ├── study/
│   │   │   │   │   │   ├── FlashcardSession.svelte
│   │   │   │   │   │   ├── FlashcardCard.svelte
│   │   │   │   │   │   ├── ExamReadinessWidget.svelte
│   │   │   │   │   │   └── StudySessionResult.svelte
│   │   │   │   │   ├── procurement/
│   │   │   │   │   │   ├── ContractUpload.svelte
│   │   │   │   │   │   ├── ClauseCard.svelte
│   │   │   │   │   │   ├── RiskGauge.svelte
│   │   │   │   │   │   ├── NegotiationTactics.svelte
│   │   │   │   │   │   └── InsightCard.svelte
│   │   │   │   │   ├── digest/
│   │   │   │   │   │   ├── DigestWidget.svelte
│   │   │   │   │   │   └── DigestHistory.svelte
│   │   │   │   │   └── shared/
│   │   │   │   │       ├── SourceUpload.svelte
│   │   │   │   │       ├── QueryInterface.svelte
│   │   │   │   │       ├── CitationBadge.svelte
│   │   │   │   │       └── ProcessingStatus.svelte
│   │   │   │   ├── platform.ts              # platform detection (Tauri/Capacitor/web)
│   │   │   │   ├── supabase.ts
│   │   │   │   ├── clerk.ts
│   │   │   │   └── utils.ts
│   │   │   └── hooks.server.ts
│   │   ├── package.json
│   │   └── svelte.config.js
│   ├── desktop/                    # Tauri wrapper
│   │   ├── src-tauri/
│   │   │   ├── src/main.rs         # Rust backend (ollama check, file access, tray)
│   │   │   ├── Cargo.toml
│   │   │   └── tauri.conf.json
│   │   └── package.json
│   └── mobile/                     # Capacitor wrapper
│       ├── ios/
│       ├── android/
│       ├── capacitor.config.ts
│       └── package.json
├── backend/                        # FastAPI + Python workers
│   ├── api/
│   │   ├── main.py
│   │   ├── routers/
│   │   └── middleware/
│   ├── workers/
│   ├── services/
│   ├── prompts/
│   ├── tests/                      # pytest test suite
│   │   ├── test_pdf_extractor.py
│   │   ├── test_chunker.py
│   │   ├── test_hybrid_search.py
│   │   ├── test_compiler_agent.py
│   │   └── test_eval_worker.py
│   └── requirements.txt
├── supabase/
│   ├── migrations/
│   └── functions/
│       ├── nightly-linter/
│       ├── digest-cron/
│       └── usage-reset/            # resets usage_this_month at start of each billing period
├── eval/
│   ├── datasets/
│   │   ├── contracts_eval.json
│   │   └── lectures_eval.json
│   └── results/                    # gitignored, but RESEARCH.md summarises findings
├── docs/                           # Starlight documentation site
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── deploy.yml
├── docker-compose.yml
├── .env.example
├── README.md
├── RESEARCH.md
├── CONTRIBUTING.md
└── LICENSE                         # MIT
```

---

## 23. API Reference

### Core Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/ingest` | Upload source (returns job ID) |
| GET | `/api/ingest/{job_id}` | Check ingestion status |
| POST | `/api/query` | Ask a question |
| GET | `/api/wiki` | List all wiki articles |
| GET | `/api/wiki/{slug}` | Get article + backlinks + versions |
| GET | `/api/wiki/{slug}/versions` | Get full version history |
| POST | `/api/wiki/{slug}/restore` | Restore an article to a previous version |
| GET | `/api/graph` | Get all nodes + edges for graph |
| POST | `/api/contracts` | Upload contract PDF |
| GET | `/api/contracts/{id}` | Get contract analysis |
| GET | `/api/contracts/insights` | Cross-contract intelligence |
| POST | `/api/lint` | Trigger linting run (manual) |
| GET | `/api/lint/report` | Latest linting report |
| GET | `/api/study/flashcards` | List all flashcards for tenant |
| POST | `/api/study/session` | Start a study session |
| PUT | `/api/study/session/{id}` | Update session (mark card correct/missed) |
| GET | `/api/digest/latest` | Get latest digest |
| POST | `/api/digest/generate` | Trigger manual digest generation |
| POST | `/api/eval/run` | Run eval set against a retrieval method |
| GET | `/api/eval/results` | Get eval history and summary |
| POST | `/api/gdpr/export` | Trigger data export (emails link when ready) |
| DELETE | `/api/gdpr/account` | Schedule account deletion (30-day grace) |
| GET | `/api/billing/usage` | Current month usage vs plan limits |
| POST | `/api/billing/checkout` | Create Stripe checkout session |

### Query Request/Response

```typescript
// POST /api/query
{
  "question": "What are our termination clauses?",
  "mode": "wiki_first"   // "wiki_first" | "raw_only" | "hybrid"
}

// Response
{
  "answer": "Based on your contracts, termination requires 90 days notice [1]...",
  "citations": [
    {
      "id": "1",
      "source": "Acme Corp MSA 2024",
      "article": "termination-clauses",
      "page": 8,
      "excerpt": "Either party may terminate upon 90 days written notice..."
    }
  ],
  "confidence": 0.89,
  "retrieval_method": "wiki_first",
  "latency_ms": 1240
}
```

---

## 24. Self-Hosting & Deployment

### One-Command Local Dev

```bash
git clone https://github.com/your-org/wikisense
cd wikisense
cp .env.example .env.local   # fill in your API keys
docker compose up
```

All services (SvelteKit, FastAPI, Celery worker, Redis, Postgres + pgvector) start together.

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk auth | Yes |
| `CLERK_SECRET_KEY` | Clerk auth (server only) | Yes |
| `PUBLIC_SUPABASE_URL` | Supabase project URL | Yes |
| `PUBLIC_SUPABASE_ANON_KEY` | Supabase anon key | Yes |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase service role | Yes |
| `OPENAI_API_KEY` | OpenAI for chat/embeddings | If using OpenAI |
| `ANTHROPIC_API_KEY` | Claude for procurement agent | If using Anthropic |
| `OLLAMA_BASE_URL` | Local Ollama instance | Optional |
| `REDIS_URL` | Celery broker | Yes |
| `DATABASE_URL` | Postgres connection string | Yes |
| `STRIPE_SECRET_KEY` | Stripe payments | If monetising |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook verification | If monetising |
| `RESEND_API_KEY` | Email delivery | For digests |
| `SENTRY_DSN` | Error tracking | Recommended |

### Running Fully Locally (No Cloud API Keys)

```bash
ollama pull llama3.1          # chat / wiki compiler / Q&A
ollama pull nomic-embed-text  # embeddings
```

Set each tenant's `llm_config` to use `ollama` provider. Quality will be lower than GPT-4o but the entire pipeline runs offline. This is the primary mode for the Tauri desktop app.

### Deployment Options

| Option | Frontend | Backend | Database | Notes |
|--------|----------|---------|----------|-------|
| **Vercel + Fly.io** | Vercel | Fly.io | Supabase | Recommended |
| **Railway** | Railway | Railway | Railway Postgres | Simplest all-in-one |
| **Self-hosted** | VPS (nginx) | Docker | Postgres on VPS | Full control |

---

## 25. Learning Roadmap

### Week 1 — PDF & Document Extraction
- Install PyMuPDF, extract text from 5 different PDFs
- Use pdfplumber to extract tables from a contract
- Use python-pptx to extract text and image descriptions from a lecture slide deck
- Identify a scanned PDF and run pytesseract on it
- Goal: extract clean text from any document type

### Week 2 — RAG Foundations
- Build a minimal RAG pipeline from scratch (no LangChain)
- Embed 50 sentences, query by cosine similarity, understand the distance
- Understand the difference between HNSW and IVFFlat indexes in pgvector
- Goal: understand RAG deeply, not as a black box

### Week 3 — Structured LLM Output
- Read Anthropic's tool use documentation end-to-end
- Build the clause extraction tool call from scratch on a real contract
- Parse and render the JSON output in a basic UI
- Goal: reliable structured output from Claude

### Week 4 — Audio & Hybrid Search
- Set up Whisper locally, transcribe a 30-minute audio file
- Understand tsvector and how Postgres full-text search ranks results
- Implement the RRF hybrid search merger and compare results vs vector-only
- Goal: production-quality retrieval combining both search methods

### Week 5 — 3D Visualisation
- Complete the 3d-force-graph documentation and examples
- Render 100 nodes with custom geometry in Three.js
- Build the same graph in 2D using d3-force (for mobile)
- Goal: smooth, informative graph on both desktop and mobile

### Week 6 — Tauri & Capacitor
- Follow the Tauri v2 "Getting Started" guide from scratch
- Add a single Rust command that checks if Ollama is running
- Follow the Capacitor "Getting Started" guide, deploy web app to an iPhone simulator
- Goal: understand the wrapper architecture, not build the full app yet

---

## 26. Risk Register

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Poor OCR on scanned contracts | High | High | pytesseract fallback + manual upload warning |
| Wiki compilation costs spiral (GPT-4o per chunk) | Medium | High | Cache article updates; only re-compile changed sections |
| 3D graph performance with 1000+ nodes | Medium | Medium | Level-of-detail rendering, cluster at low zoom, paginate |
| Tenant data isolation failure | Low | Critical | RLS at DB level; RLS penetration test before launch |
| Claude API rate limits on contract analysis | Medium | Medium | Celery queue, retry backoff, progress UI |
| Clause extraction misses critical clause | Medium | High | Show confidence score, warn "review by solicitor recommended" |
| Whisper quality poor on low-quality audio | High | Medium | Warn on low char-count transcription, prompt user to re-record |
| yt-dlp breaks when YouTube changes their API | Medium | Low | Pin yt-dlp version, automated test that downloads a short video |
| Tauri WebView differences between macOS and Windows | Medium | Medium | Test on both platforms in CI; use standard CSS, avoid WebKit-only features |
| Capacitor plugin incompatibility on older Android versions | Medium | Low | Set minimum Android API level 26 (Android 8.0) |
| Stripe webhook missed (subscription not activated) | Low | High | Idempotent webhook handler, manual reconciliation job, retry logic |
| GDPR deletion cascade misses a table | Low | Critical | Unit test that verifies no rows remain after tenant deletion |
| Self-hosted deployment misconfigures RLS | Low | High | Ship a `health-check` CLI script that validates all RLS policies are active |
| Eval dataset is too small to be meaningful | Medium | Medium | Start with 50 questions; grow to 200 before publishing RESEARCH.md |
| Audio worker memory crash on 2-hour file | Medium | Medium | Split into 10-min segments before passing to Whisper |

---

## Implementation Notes

### Start Here (Day 1 Commands)

```bash
# Create the monorepo structure
mkdir wikisense && cd wikisense

# Bootstrap SvelteKit web app
npm create svelte@latest apps/web -- --template skeleton --types typescript
cd apps/web
npx shadcn-svelte@latest init

# Auth + Database
npm install @clerk/sveltekit @supabase/supabase-js

# Graph
npm install 3d-force-graph three @types/three d3-force

# Data fetching
npm install @tanstack/svelte-query

# Vercel adapter
npm install -D @sveltejs/adapter-vercel

# Python backend
cd ../../
mkdir backend && cd backend
pip install fastapi uvicorn celery redis pymupdf pdfplumber python-pptx
pip install anthropic openai langchain-text-splitters pytesseract
pip install supabase pgvector pillow yt-dlp openai-whisper structlog
pip install sentry-sdk stripe pytest pytest-cov
```

### First Real Test (Before Any UI)

1. Pick a real PDF — a contract or a lecture handout
2. Run PyMuPDF on it and print the extracted text — is it clean?
3. Chunk it and print the chunks — do the boundaries make sense?
4. Embed the chunks, run a similarity query, see what comes back
5. Call Claude with the procurement system prompt on a contract clause — is the JSON correct?
6. Calculate the cost for that one document (tokens in × price + tokens out × price)

If that pipeline works, everything else is plumbing and UI.

### AI-Assisted Development Workflow

Since you will use AI to review and refactor code as you build:

1. **Write each module as one file.** Paste the entire file into Claude with the prompt: *"Review this for security issues, architectural problems, and Python best practices. Rewrite any functions that have bugs or poor design."*
2. **Ask for tests immediately.** After each module, paste it and ask: *"Write pytest unit tests for every function in this file, including edge cases."*
3. **Review the AI's suggestions critically.** Do not blindly accept rewrites. Ask: *"Why did you change this? What problem does it solve?"*
4. **Commit working code frequently.** Small, green commits are better than large uncertain ones. If something breaks, git bisect finds the problem instantly.

---

_WikiSense — Document version: 3.0 | Open Source (MIT)_
