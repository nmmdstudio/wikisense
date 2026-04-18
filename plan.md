# RAG Platform — Full Build Plan
## Multi-Tenant Knowledge Engine + 3D Graph Intelligence

---

## Table of Contents

1. [Vision & Architecture Overview](#1-vision--architecture-overview)
2. [System Architecture Deep Dive](#2-system-architecture-deep-dive)
3. [Database Schema & Multi-Tenancy](#3-database-schema--multi-tenancy)
4. [The Wiki Compilation Layer](#4-the-wiki-compilation-layer)
5. [Org Mode — Procurement Co-Pilot](#5-org-mode--procurement-co-pilot)
6. [3D Knowledge Graph Visualisation](#6-3d-knowledge-graph-visualisation)
7. [AI Gap Analysis & Workflow Intelligence](#7-ai-gap-analysis--workflow-intelligence)
8. [Frontend Architecture](#8-frontend-architecture)
9. [Backend Architecture](#9-backend-architecture)
10. [Authentication & Multi-Tenancy](#10-authentication--multi-tenancy)
11. [Phase-by-Phase Build Plan](#11-phase-by-phase-build-plan)
12. [File & Folder Structure](#12-file--folder-structure)
13. [API Reference](#13-api-reference)
14. [Self-Hosting & Deployment](#14-self-hosting--deployment)
15. [Learning Roadmap](#15-learning-roadmap)
16. [Risk Register](#16-risk-register)

---

## 1. Vision & Architecture Overview

### What You're Building

A single engine powering two products:

| Mode | User | Core Job |
|------|------|----------|
| **Student Mode** | Individual learners | Upload sources → auto-wiki → cited Q&A |
| **Org Mode** | Companies | Internal docs → employee Q&A + Procurement Co-Pilot |

### The Core Insight (Karpathy's Wiki Layer)

Most RAG systems are **retrieval machines**: chunk → embed → retrieve → answer. The problem is that raw chunks have no memory of each other. Two chunks from different documents that discuss the same concept are invisible to one another.

This platform adds a **synthesis layer** between ingestion and retrieval:

```
Raw Sources
    ↓
[LLM reads and writes structured wiki articles per concept]
    ↓
Living Wiki (markdown articles with backlinks)
    ↓        ↓
Query hits wiki first    Falls back to raw chunks
    ↓
Cited, synthesised answer
```

The wiki is a **pre-computed understanding** of your knowledge base. Every night, a linting agent scans it for gaps, contradictions, orphaned concepts, and missing links — and files a "repair job" to fill them.

### Procurement Co-Pilot (Org Mode Feature)

Sitting inside Org Mode, the Procurement Co-Pilot adds a **contract intelligence pipeline** on top of the same RAG engine:

```
Contract PDF upload
    ↓
PyMuPDF text extraction (+ OCR fallback for scans)
    ↓
Smart chunking by clause type (not just token count)
    ↓
Clause extraction → risk scoring → negotiation suggestions
    ↓
Results stored as wiki articles in the knowledge graph
    ↓
3D graph node: "Supplier: Acme Corp" links to "Liability Cap", "Auto-Renewal", "IP Ownership"
```

The 3D graph visualisation turns the abstract knowledge base into an **inspectable, navigable map** — showing which concepts are well-documented, which are missing, and which contracts reference the same clauses.

---

## 2. System Architecture Deep Dive

```
┌─────────────────────────────────────────────────────────────────────┐
│                        CLIENT (SvelteKit)                           │
│                                                                     │
│  ┌──────────────────────────┐  ┌──────────────────────────────────┐  │
│  │       Personal UI        │  │            Org UI                │  │
│  │                          │  │   └─ Procurement Co-Pilot        │  │
│  └──────────────────────────┘  └──────────────────────────────────┘  │
│               ↕                                 ↕                    │
│  ┌────────────────────────────────────────────────────────────┐     │
│  │            3D Knowledge Graph (Three.js / 3d-force-graph)  │     │
│  └────────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────────────┘
                               ↕ HTTPS
┌─────────────────────────────────────────────────────────────────────┐
│                   API LAYER (SvelteKit Server Routes + FastAPI)     │
│                                                                     │
│  /api/ingest   /api/query   /api/wiki   /api/contracts   /api/graph │
└─────────────────────────────────────────────────────────────────────┘
                               ↕
┌─────────────────────────────────────────────────────────────────────┐
│                        PROCESSING LAYER                             │
│                                                                     │
│  ┌─────────────────┐   ┌──────────────────┐   ┌─────────────────┐  │
│  │  Ingestion      │   │  Wiki Compiler   │   │  Procurement    │  │
│  │  Worker         │   │  Agent (GPT-4o)  │   │  Agent (Claude) │  │
│  │  (Python/Celery)│   │                  │   │                 │  │
│  └─────────────────┘   └──────────────────┘   └─────────────────┘  │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │               Nightly Linting Agent (Cron)                  │    │
│  └─────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
                               ↕
┌─────────────────────────────────────────────────────────────────────┐
│                         DATA LAYER                                  │
│                                                                     │
│  ┌─────────────────────┐      ┌──────────────────────────────────┐  │
│  │   Supabase           │      │   Supabase pgvector              │  │
│  │   (Postgres + RLS)  │      │   (Embeddings store)             │  │
│  │                     │      │                                  │  │
│  │  tenants            │      │  wiki_article_embeddings         │  │
│  │  users              │      │  raw_chunk_embeddings            │  │
│  │  sources            │      │  contract_clause_embeddings      │  │
│  │  wiki_articles      │      │                                  │  │
│  │  wiki_links         │      └──────────────────────────────────┘  │
│  │  contract_analyses  │                                            │
│  │  graph_nodes        │      ┌──────────────────────────────────┐  │
│  │  graph_edges        │      │   Supabase Storage               │  │
│  └─────────────────────┘      │   (PDFs, audio, source files)    │  │
│                               └──────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. Database Schema & Multi-Tenancy

### Core Principle: Row-Level Security (RLS)

Every query is automatically filtered by `tenant_id`. No cross-tenant data leakage is possible at the application layer — it's enforced in the database.

```sql
-- Every table has this policy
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
  mode TEXT CHECK (mode IN ('personal', 'team')) NOT NULL,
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
  type TEXT CHECK (type IN ('pdf', 'url', 'audio', 'contract')) NOT NULL,
  title TEXT,
  storage_path TEXT,                -- Supabase Storage path
  url TEXT,
  status TEXT CHECK (status IN ('pending', 'processing', 'compiled', 'error')) DEFAULT 'pending',
  metadata JSONB DEFAULT '{}',      -- page count, file size, etc.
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
  embedding VECTOR(1536),           -- pgvector
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- WIKI ARTICLES (the compiled knowledge layer)
CREATE TABLE wiki_articles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  slug TEXT NOT NULL,               -- e.g. "payment-terms", "acme-corp-contract"
  title TEXT NOT NULL,
  content TEXT NOT NULL,            -- Full markdown
  summary TEXT,                     -- 2-3 sentence summary for graph tooltips
  article_type TEXT CHECK (article_type IN ('concept', 'entity', 'process', 'contract', 'gap')) DEFAULT 'concept',
  confidence_score FLOAT DEFAULT 1.0,
  source_ids UUID[],                -- which sources contributed
  embedding VECTOR(1536),
  last_compiled_at TIMESTAMPTZ,
  linting_flags JSONB DEFAULT '[]', -- gaps, contradictions found
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(tenant_id, slug)
);

-- WIKI LINKS (the backlink graph)
CREATE TABLE wiki_links (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  from_article_id UUID REFERENCES wiki_articles(id) ON DELETE CASCADE,
  to_article_id UUID REFERENCES wiki_articles(id) ON DELETE CASCADE,
  link_type TEXT CHECK (link_type IN ('references', 'contradicts', 'extends', 'is_part_of', 'related')) DEFAULT 'references',
  context TEXT,                     -- why this link exists
  UNIQUE(from_article_id, to_article_id)
);

-- GRAPH NODES (3D visualisation data)
CREATE TABLE graph_nodes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  article_id UUID REFERENCES wiki_articles(id) ON DELETE CASCADE,
  node_type TEXT NOT NULL,          -- 'concept', 'contract', 'gap', 'source'
  x FLOAT, y FLOAT, z FLOAT,       -- last known position (optional, for persistence)
  weight FLOAT DEFAULT 1.0,         -- visual size = connection count
  color_tag TEXT,                   -- e.g. 'risk-high', 'gap', 'well-documented'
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

-- CONTRACT ANALYSES (Procurement Co-Pilot)
CREATE TABLE contract_analyses (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  source_id UUID REFERENCES sources(id) ON DELETE CASCADE,
  supplier_name TEXT,
  contract_date DATE,
  expiry_date DATE,
  auto_renewal BOOLEAN,
  overall_risk_score INTEGER CHECK (overall_risk_score BETWEEN 1 AND 10),
  clauses JSONB NOT NULL,           -- array of extracted clauses (see below)
  negotiation_tactics JSONB,
  missing_clauses TEXT[],
  workflow_suggestions JSONB,
  raw_text TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- QUERY HISTORY
CREATE TABLE query_history (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  user_id UUID REFERENCES tenant_users(id),
  query TEXT NOT NULL,
  answer TEXT,
  citations JSONB,
  mode TEXT CHECK (mode IN ('wiki', 'raw', 'contract')),
  latency_ms INTEGER,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Contract Clause JSON Shape

```json
{
  "clauses": [
    {
      "id": "clause-001",
      "type": "payment_terms",
      "title": "Payment Terms",
      "raw_text": "Payment shall be made within 30 days of invoice...",
      "summary": "Net-30 payment terms with 2% late fee",
      "risk_level": "low",
      "risk_reason": "Standard terms, no unusual penalties",
      "negotiation_suggestion": "Push for Net-45 if cash flow is a concern",
      "page_reference": 4,
      "confidence": 0.94
    }
  ]
}
```

---

## 4. The Wiki Compilation Layer

### How It Works

When a source is uploaded, a background worker:

1. **Extracts text** from the source
2. **Chunks** it into 800-token overlapping segments
3. **Embeds** each chunk and stores in `raw_chunks`
4. **Sends chunks to the Compiler Agent** with a structured prompt
5. The agent **identifies concepts** in the material
6. For each concept, it **writes or updates a wiki article**
7. It **discovers links** between concepts and writes them to `wiki_links`
8. It **updates the graph** nodes and edges

### Compiler Agent Prompt Template

```
You are a knowledge compiler. Your job is to read source material and maintain
a structured wiki of concept articles.

You have access to these tools:
- create_article(slug, title, content, summary, article_type)
- update_article(slug, new_content)
- create_link(from_slug, to_slug, link_type, context)
- flag_gap(description, related_slugs)

Existing wiki articles in this knowledge base:
{existing_article_summaries}

New source material (chunk {i} of {n}):
---
{chunk_content}
---

Instructions:
1. Identify all distinct concepts, entities, or processes in this material.
2. For each concept, check if an article already exists (by slug).
3. If it exists: determine if new information should update it, or if there's a contradiction.
4. If it doesn't exist: create a new article in structured markdown.
5. Create backlinks between any concepts that reference each other.
6. Flag any concepts that are referenced but not explained (gaps).
7. Return all tool calls as a JSON array.
```

### Nightly Linting Agent

Runs as a Supabase Edge Function on a cron schedule:

```typescript
// supabase/functions/nightly-linter/index.ts

const lintingTasks = [
  'find_orphaned_nodes',      // articles with no links
  'find_contradictions',      // articles where content conflicts
  'find_missing_links',       // mentions of articles in content without a link
  'find_thin_articles',       // articles under 200 words
  'find_stale_articles',      // articles not updated in 30 days with new sources
  'find_coverage_gaps',       // topics mentioned in queries but absent from wiki
];
```

The agent outputs a `linting_report` and automatically queues repair jobs for the compiler.

---

## 5. Org Mode — Procurement Co-Pilot

### Ingestion Pipeline

```python
# backend/procurement/pipeline.py

import fitz  # PyMuPDF
import pdfplumber
from anthropic import Anthropic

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
                # Try pdfplumber for this page
                text = self._pdfplumber_page(pdf_path, page_num)
            pages.append({
                "page": page_num + 1,
                "text": text,
                "char_count": len(text)
            })
        return {"pages": pages, "total_pages": len(pages)}

    def smart_chunk(self, pages: list) -> list:
        """
        Unlike generic RAG, contracts have structure.
        Chunk by clause boundaries, not just token count.
        Fallback to 800-token overlap if no structure detected.
        """
        clause_patterns = [
            r'\n\d+\.\s+[A-Z]',          # "1. Payment Terms"
            r'\nSection \d+',             # "Section 4"
            r'\n[A-Z][A-Z\s]{4,}\n',     # "TERMINATION\n"
        ]
        # ... clause boundary detection logic

    def extract_clauses(self, chunks: list, tenant_id: str) -> dict:
        client = Anthropic()
        response = client.messages.create(
            model="claude-sonnet-4-20250514",
            max_tokens=4096,
            tools=[{
                "name": "submit_contract_analysis",
                "description": "Submit the structured analysis of this contract",
                "input_schema": {
                    "type": "object",
                    "properties": {
                        "supplier_name": {"type": "string"},
                        "clauses": {
                            "type": "array",
                            "items": {
                                "type": "object",
                                "properties": {
                                    "type": {"type": "string"},
                                    "title": {"type": "string"},
                                    "raw_text": {"type": "string"},
                                    "summary": {"type": "string"},
                                    "risk_level": {"enum": ["low","medium","high","critical"]},
                                    "risk_reason": {"type": "string"},
                                    "negotiation_suggestion": {"type": "string"},
                                    "page_reference": {"type": "integer"}
                                }
                            }
                        },
                        "missing_clauses": {"type": "array", "items": {"type": "string"}},
                        "overall_risk_score": {"type": "integer"},
                        "negotiation_priorities": {"type": "array", "items": {"type": "string"}}
                    }
                }
            }],
            system="""You are a senior procurement risk analyst with 15 years of experience
            reviewing supplier contracts for SMEs. Your job is to:
            
            1. Extract every material clause from the contract
            2. Categorise each clause by type
            3. Assign a risk level: low / medium / high / critical
            4. Explain WHY each clause is a risk in plain business English
            5. Suggest a specific negotiation tactic for each risky clause
            6. Identify clauses that are MISSING (e.g. no SLA, no data protection clause)
            
            Focus on: payment terms, liability caps, IP ownership, auto-renewal,
            exit/termination, data protection, SLAs, indemnification, force majeure,
            dispute resolution, confidentiality.""",
            messages=[{"role": "user", "content": "\n\n".join(chunks)}]
        )
        # Extract tool use result
        for block in response.content:
            if block.type == "tool_use":
                return block.input
```

### Risk Scoring Matrix

| Clause Type | Low Risk | Medium Risk | High Risk | Critical |
|------------|----------|-------------|-----------|---------|
| Payment Terms | Net-30, standard | Net-15 | Net-7, interest penalties | Upfront 100% |
| Liability Cap | Capped at contract value | 2x contract | Uncapped | Reverse indemnity |
| Auto-Renewal | 90-day notice | 60-day notice | 30-day notice | Auto-renews with price increase |
| IP Ownership | Clear buyer ownership | Shared | Supplier retains | Work-for-hire reversal |
| Exit Clause | Termination for convenience | 90-day notice | 6-month lock-in | No exit |
| Data Protection | GDPR compliant | Partial | No data clause | Data shared with third parties |

### Workflow Suggestions Engine

After clause extraction, a second agent pass identifies **process inefficiencies**:

```
Given the risk profile of this contract, suggest 3-5 workflow improvements
the procurement team should implement:

Examples:
- "Set a calendar reminder 90 days before auto-renewal on [date]"
- "Add this supplier to your quarterly review list (liability is uncapped)"
- "Request a data processing agreement before signing"
- "Negotiate SLA penalties before renewal — none are currently specified"

Return as structured JSON with priority and effort scores.
```

---

## 6. 3D Knowledge Graph Visualisation

### Technology Stack

```
react-force-graph-3d  →  WebGL-based 3D force-directed graph
Three.js             →  Underlying renderer (bundled with react-force-graph)
@react-three/fiber   →  React bindings for custom node rendering
```

### Node Types & Visual Encoding

| Node Type | Shape | Colour | Size |
|-----------|-------|--------|------|
| `concept` | Sphere | Blue (#4A9EFF) | Proportional to connection count |
| `contract` | Cube | Purple (#9B59B6) | Fixed medium |
| `entity` (supplier, person) | Cylinder | Teal (#1ABC9C) | Fixed medium |
| `gap` | Tetrahedron | Red (#E74C3C) | Fixed small, pulsing |
| `source` | Flat disc | Grey (#95A5A6) | Fixed small |
| `process` | Torus | Orange (#E67E22) | Proportional |

### Graph Data Fetching

```typescript
// app/api/graph/route.ts

export async function GET(req: Request) {
  const { searchParams } = new URL(req.url);
  const tenantId = getTenantId(req);
  
  const [nodes, edges] = await Promise.all([
    supabase
      .from('graph_nodes')
      .select('*, wiki_articles(title, summary, article_type, confidence_score, linting_flags)')
      .eq('tenant_id', tenantId),
    supabase
      .from('graph_edges')
      .select('*')
      .eq('tenant_id', tenantId)
  ]);

  return Response.json({
    nodes: nodes.data.map(n => ({
      id: n.id,
      label: n.wiki_articles.title,
      type: n.node_type,
      val: Math.max(1, n.weight),            // node size
      color: NODE_COLOURS[n.node_type],
      summary: n.wiki_articles.summary,
      hasGaps: n.wiki_articles.linting_flags.length > 0,
      riskLevel: n.metadata?.risk_level,
    })),
    links: edges.data.map(e => ({
      source: e.from_node_id,
      target: e.to_node_id,
      type: e.edge_type,
      strength: e.strength,
    }))
  });
}
```

### 3D Graph Component

```typescript
// components/KnowledgeGraph3D.tsx

import ForceGraph3D from 'react-force-graph-3d';
import * as THREE from 'three';

export function KnowledgeGraph3D({ tenantId, onNodeClick, highlightGaps }) {
  const [graphData, setGraphData] = useState({ nodes: [], links: [] });
  
  // Custom node rendering
  const nodeThreeObject = useCallback((node) => {
    const geometries = {
      concept: new THREE.SphereGeometry(node.val * 2),
      contract: new THREE.BoxGeometry(6, 6, 6),
      gap: new THREE.TetrahedronGeometry(5),
      entity: new THREE.CylinderGeometry(3, 3, 8),
    };
    
    const material = new THREE.MeshPhongMaterial({
      color: node.color,
      emissive: node.hasGaps && highlightGaps ? '#FF0000' : '#000000',
      emissiveIntensity: node.hasGaps ? 0.3 : 0,
    });
    
    // Add label sprite
    const label = createTextSprite(node.label);
    const group = new THREE.Group();
    group.add(new THREE.Mesh(geometries[node.type] || geometries.concept, material));
    group.add(label);
    return group;
  }, [highlightGaps]);

  return (
    <ForceGraph3D
      graphData={graphData}
      nodeThreeObject={nodeThreeObject}
      onNodeClick={onNodeClick}
      onNodeHover={handleHover}
      linkColor={link => LINK_COLOURS[link.type]}
      linkOpacity={0.4}
      linkWidth={link => link.strength}
      backgroundColor="transparent"
      showNavInfo={false}
    />
  );
}
```

### Graph Interactions

- **Click node** → opens side panel with full wiki article
- **Hover node** → tooltip with summary, risk level, gap flags
- **Click gap node** → shows "What's missing" panel + "Generate article" button
- **Filter toolbar** → toggle node types, filter by risk level, show/hide sources
- **Search** → fly-to camera animation on matching nodes
- **Zoom** → clusters emerge at low zoom, individual nodes at high zoom

---

## 7. AI Gap Analysis & Workflow Intelligence

### Gap Detection (Nightly Linting Agent)

The linting agent produces a structured report of:

```json
{
  "gaps": [
    {
      "type": "missing_article",
      "description": "3 contracts reference 'Force Majeure' but no wiki article exists",
      "related_articles": ["acme-corp-contract", "beta-ltd-contract"],
      "priority": "high",
      "suggested_action": "Compile a 'Force Majeure' concept article from contract clauses"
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
  "coverage_score": 67,            // % of concepts with 2+ sources
  "graph_density": 0.34,           // ratio of actual to possible links
  "top_missing_topics": ["SLA templates", "GDPR DPA", "Indemnification limits"]
}
```

### Inefficiency Detection for Procurement

A dedicated agent scans across all contracts in the tenant's knowledge base to find **cross-contract patterns**:

```
Analyse all {n} contracts in this organisation's procurement database.
Identify:
1. Supplier consolidation opportunities (multiple contracts for same category)
2. Auto-renewals expiring in the next 90 days
3. Missing standard clauses (e.g. 40% of contracts lack GDPR clauses)
4. Risk clustering (all high-risk contracts from same supplier type)
5. Negotiation leverage (contracts expiring at similar times = bundle negotiation)
6. Process bottlenecks (contracts that required 3+ revisions historically)

Return structured JSON with specific, actionable recommendations.
```

### Workflow Suggestion Engine

Suggestions are displayed as **priority cards** in the dashboard:

```typescript
interface WorkflowSuggestion {
  id: string;
  type: 'calendar_reminder' | 'review_required' | 'negotiation_opportunity' | 'risk_mitigation';
  priority: 'low' | 'medium' | 'high' | 'urgent';
  title: string;
  description: string;
  due_date?: string;
  affected_contracts?: string[];
  estimated_saving?: string;        // "~$12,000/year if renegotiated"
  action_url?: string;
}
```

---

## 8. Frontend Architecture

### Tech Stack

```
SvelteKit
TypeScript
Tailwind CSS
shadcn-svelte (component library)
3d-force-graph (knowledge graph)
pdfjs-dist (PDF viewer)
Svelte stores (state management — built-in)
@tanstack/svelte-query (data fetching)
Svelte transitions (animations — built-in)
```

### Page Structure

```
src/routes/
├── (auth)/
│   ├── sign-in/+page.svelte
│   └── sign-up/+page.svelte
├── (app)/
│   ├── +layout.svelte              # Main app shell, mode switcher
│   ├── +layout.server.ts           # Auth guard — redirects if unauthenticated
│   ├── dashboard/+page.svelte      # Overview: coverage score, recent activity
│   ├── sources/
│   │   ├── +page.svelte            # Source library
│   │   └── upload/+page.svelte     # Upload flow (PDF, URL, audio)
│   ├── wiki/
│   │   ├── +page.svelte            # Wiki index
│   │   └── [slug]/+page.svelte     # Individual wiki article
│   ├── graph/+page.svelte          # Full-screen 3D knowledge graph
│   ├── ask/+page.svelte            # Q&A interface with citations
│   ├── procurement/
│   │   ├── +page.svelte            # Contract list + risk overview
│   │   ├── upload/+page.svelte     # Contract upload
│   │   ├── [id]/+page.svelte       # Contract analysis detail
│   │   └── insights/+page.svelte   # Cross-contract intelligence
│   └── settings/
│       ├── +page.svelte            # Workspace settings
│       ├── members/+page.svelte    # Team management
│       └── providers/+page.svelte  # LLM provider configuration
```

### Key UI Components

**1. Source Upload Component**
- Drag-and-drop zone accepting PDF, MP3, MP4, URL
- Real-time processing status (pending → extracting → compiling → done)
- Live "articles created" counter as compilation happens

**2. Wiki Article View**
- Markdown rendered with backlinks highlighted
- "Sources" sidebar showing which documents contributed
- "Related articles" panel from wiki_links
- "Gaps flagged" banner if linting found issues
- Mini graph showing this article's neighbourhood

**3. Q&A Interface**
- Chat-style input
- Answers appear with inline citations `[1]` linking to source
- "Cited from wiki" vs "Cited from raw source" badges
- Confidence indicator
- "Search in graph" button to visualise answer context

**4. Contract Analysis Panel**
- Risk gauge (1–10 dial)
- Clause cards with colour-coded risk chips
- Negotiation tactics accordion
- Missing clauses checklist
- "View in graph" button
- Export to JSON / Markdown

**5. LLM Provider Configuration**
- Provider selector: OpenAI / Anthropic / Ollama / LM Studio / Custom
- Base URL field (pre-filled with defaults: `http://localhost:11434/v1` for Ollama, `http://localhost:1234/v1` for LM Studio)
- Model name field (free text, e.g. `llama3.1`, `mistral`, `nomic-embed-text`)
- Separate selectors for chat model and embedding model
- "Test connection" button — sends a ping to the configured endpoint and shows latency
- Saved per tenant in `llm_config`

**6. Knowledge Graph (Full Page)**
- 3D canvas filling the viewport
- Left toolbar: filter by type, risk level, date range
- Right panel: node detail drawer (slides in on click)
- Top bar: search with fly-to animation
- Bottom: "Gap alerts" counter, coverage score

---

## 9. Backend Architecture

### Service Structure

```
backend/
├── api/                            # FastAPI application
│   ├── main.py
│   ├── routers/
│   │   ├── ingest.py               # Source upload endpoints
│   │   ├── query.py                # Q&A endpoints
│   │   ├── wiki.py                 # Wiki CRUD
│   │   ├── contracts.py            # Procurement co-pilot
│   │   └── graph.py                # Graph data endpoints
│   └── middleware/
│       └── tenant_auth.py
├── workers/
│   ├── ingestion_worker.py         # Celery worker
│   ├── compiler_agent.py           # Wiki compilation
│   ├── procurement_agent.py        # Contract analysis
│   └── linting_agent.py            # Nightly linter
├── services/
│   ├── pdf_extractor.py            # PyMuPDF + pdfplumber + OCR
│   ├── chunker.py                  # Smart chunking
│   ├── llm_provider.py             # Pluggable LLM + embedding abstraction
│   ├── vector_store.py             # pgvector operations
│   └── graph_builder.py            # Node/edge management
└── prompts/
    ├── compiler_system.txt
    ├── procurement_system.txt
    ├── linter_system.txt
    └── qa_system.txt
```

### LLM Provider Abstraction

All LLM and embedding calls go through a single `LLMProvider` class so the rest of the codebase never talks to a specific vendor directly. The provider is instantiated per-request using the tenant's `llm_config`.

```python
# backend/services/llm_provider.py
import os
from openai import OpenAI

PROVIDER_DEFAULTS = {
    "openai":    {"base_url": "https://api.openai.com/v1", "api_key_env": "OPENAI_API_KEY"},
    "ollama":    {"base_url": "http://localhost:11434/v1",  "api_key": "ollama"},
    "lm_studio": {"base_url": "http://localhost:1234/v1",   "api_key": "lm-studio"},
    "custom":    {"base_url": None,                         "api_key": "custom"},
}

class LLMProvider:
    def __init__(self, config: dict):
        chat_provider = config.get("chat_provider", "openai")
        defaults = PROVIDER_DEFAULTS[chat_provider]

        self.client = OpenAI(
            base_url=config.get("chat_base_url") or defaults["base_url"],
            api_key=config.get("api_key") or os.getenv(
                defaults.get("api_key_env", ""), defaults.get("api_key", "local")
            )
        )
        self.chat_model = config.get("chat_model", "gpt-4o")

        embed_provider = config.get("embedding_provider", "openai")
        embed_defaults = PROVIDER_DEFAULTS[embed_provider]
        self.embed_client = OpenAI(
            base_url=config.get("embedding_base_url") or embed_defaults["base_url"],
            api_key=os.getenv(
                embed_defaults.get("api_key_env", ""), embed_defaults.get("api_key", "local")
            )
        )
        self.embedding_model = config.get("embedding_model", "text-embedding-3-small")

    def chat(self, messages: list, **kwargs) -> str:
        response = self.client.chat.completions.create(
            model=self.chat_model,
            messages=messages,
            **kwargs
        )
        return response.choices[0].message.content

    def embed(self, text: str) -> list[float]:
        response = self.embed_client.embeddings.create(
            model=self.embedding_model,
            input=text
        )
        return response.data[0].embedding
```

> **Ollama models to know:** `llama3.1` or `mistral` for chat, `nomic-embed-text` or `mxbai-embed-large` for embeddings.
>
> **Tool use note:** The procurement co-pilot uses structured JSON output via tool/function calling. This works natively with OpenAI and with Ollama models that support it (`llama3.1`, `qwen2.5`). If the configured model does not support tool use, the agent falls back to prompted JSON extraction.

### Ingestion Flow (Detailed)

```python
# workers/ingestion_worker.py

@celery_app.task
def ingest_source(source_id: str, tenant_id: str):
    source = get_source(source_id)
    
    # Step 1: Extract text
    if source.type == 'pdf' or source.type == 'contract':
        raw = pdf_extractor.extract(source.storage_path)
    elif source.type == 'url':
        raw = url_extractor.extract(source.url)
    elif source.type == 'audio':
        raw = whisper_transcriber.transcribe(source.storage_path)
    
    # Step 2: Chunk
    if source.type == 'contract':
        chunks = chunker.clause_aware_chunk(raw)     # by clause boundary
    else:
        chunks = chunker.overlap_chunk(raw, size=800, overlap=100)
    
    # Step 3: Embed and store raw chunks
    for i, chunk in enumerate(chunks):
        embedding = embedder.embed(chunk['text'])
        store_raw_chunk(tenant_id, source_id, chunk, embedding, i)
    
    # Step 4: Compile to wiki
    compiler_agent.compile(tenant_id, source_id, chunks)
    
    # Step 5: If contract, run procurement analysis
    if source.type == 'contract':
        procurement_agent.analyse(tenant_id, source_id, raw)
    
    # Step 6: Update graph
    graph_builder.update(tenant_id)
    
    # Step 7: Mark source as compiled
    update_source_status(source_id, 'compiled')
```

### Query Flow

```python
# api/routers/query.py

async def query(question: str, tenant_id: str) -> QueryResponse:
    
    # Step 1: Embed the question
    q_embedding = embedder.embed(question)
    
    # Step 2: Search wiki articles first (pre-synthesised)
    wiki_hits = vector_store.similarity_search(
        embedding=q_embedding,
        table='wiki_articles',
        tenant_id=tenant_id,
        top_k=3,
        threshold=0.78
    )
    
    # Step 3: Search raw chunks as fallback/supplement
    chunk_hits = vector_store.similarity_search(
        embedding=q_embedding,
        table='raw_chunks',
        tenant_id=tenant_id,
        top_k=5,
        threshold=0.72
    )
    
    # Step 4: Build context window (wiki first, chunks second)
    context = build_context(wiki_hits, chunk_hits)
    
    # Step 5: Generate cited answer
    answer = llm.generate(
        system=QA_SYSTEM_PROMPT,
        context=context,
        question=question,
        require_citations=True
    )
    
    # Step 6: Store in query history
    store_query(tenant_id, question, answer)
    
    return QueryResponse(answer=answer.text, citations=answer.citations)
```

---

## 10. Authentication & Multi-Tenancy

### Clerk Integration

```typescript
// src/hooks.server.ts
import { withClerkHandler } from '@clerk/sveltekit/server';

export const handle = withClerkHandler();
```

Route protection lives in the `(app)` group's layout server file:

```typescript
// src/routes/(app)/+layout.server.ts
import { redirect } from '@sveltejs/kit';
import type { LayoutServerLoad } from './$types';

export const load: LayoutServerLoad = async ({ locals }) => {
  const { userId } = locals.auth();
  if (!userId) throw redirect(303, '/sign-in');
  return { userId };
};
```

### Tenant Resolution

Each Clerk user has a `publicMetadata.tenant_id` set at org creation. The tenant_id flows through every API call as a JWT claim, and Supabase RLS enforces isolation automatically.

```typescript
// lib/supabase-server.ts
export function createTenantClient(tenantId: string) {
  return createClient(SUPABASE_URL, SUPABASE_ANON_KEY, {
    global: {
      headers: { 'x-tenant-id': tenantId }
    }
  });
}
```

### Org Invite Flow

1. Owner creates org → Clerk org created → tenant row inserted
2. Owner invites email → Clerk sends invite
3. User accepts → webhook fires → `tenant_users` row inserted
4. User's JWT gains `tenant_id` claim

---

## 11. Phase-by-Phase Build Plan

### Phase 0 — Foundation (Days 1–7)

**Goal:** Running stack, auth, database, first upload

| Day | Task | Output |
|-----|------|--------|
| 1 | Scaffold SvelteKit app, install Clerk, configure Supabase | Auth works end-to-end |
| 2 | Design and run all SQL migrations, enable RLS | Schema live |
| 3 | Build source upload UI (drag-drop, Supabase Storage) | Files upload successfully |
| 4 | Set up FastAPI backend, Celery + Redis for job queue | Workers running |
| 5 | Build PDF extractor (PyMuPDF + pdfplumber + OCR fallback) | Text extracted from 5 real contracts |
| 6 | Build chunker (overlap + clause-aware) | Chunks stored in DB |
| 7 | Integrate OpenAI embeddings, store in pgvector | Similarity search working |

### Phase 1 — Core RAG (Days 8–18)

**Goal:** Ask a question, get a cited answer from uploaded sources

| Day | Task | Output |
|-----|------|--------|
| 8–9 | Build compiler agent (GPT-4o), write first wiki articles | Articles written from PDF |
| 10 | Build wiki article viewer (markdown render, citations) | Articles readable in UI |
| 11 | Build Q&A endpoint (wiki + raw chunk hybrid retrieval) | Basic Q&A works |
| 12 | Build Q&A UI (chat interface, citation display) | Full Q&A experience |
| 13 | Build wiki index page and backlink display | Wiki navigable |
| 14 | Write wiki_links insertion in compiler | Links created between articles |
| 15 | Build nightly linting agent (runs manually for now) | Gap report generated |
| 16 | Display gap alerts in dashboard | Gaps visible to user |
| 17–18 | Testing, fix edge cases, polish loading states | Phase 1 stable |

### Phase 2 — 3D Graph (Days 19–26)

**Goal:** Interactive 3D knowledge graph of the entire knowledge base

| Day | Task | Output |
|-----|------|--------|
| 19 | Install react-force-graph-3d, build graph data API | Graph endpoint returns nodes + edges |
| 20 | Render basic 3D graph (spheres for all nodes) | Graph visible |
| 21 | Custom node geometry by type (cube, tetrahedron, etc.) | Visual types working |
| 22 | Node colours by type, size by connection count | Graph reads semantically |
| 23 | Click node → slide-in detail panel | Interaction working |
| 24 | Gap nodes pulse red, hover tooltip with risk info | Gaps highlighted |
| 25 | Search → fly-to animation; filter toolbar | Navigation working |
| 26 | Graph performance optimisation (level of detail, node limit) | Smooth at 500+ nodes |

### Phase 3 — Procurement Co-Pilot (Days 27–40)

**Goal:** Upload contract PDF → full risk analysis → 3D graph integration

| Day | Task | Output |
|-----|------|--------|
| 27–28 | Build procurement agent (Anthropic tool use, structured JSON) | Clauses extracted from real contract |
| 29 | Risk scoring matrix, map raw output to risk levels | Risk scores assigned |
| 30 | Store analyses in DB, create graph nodes for supplier + clauses | Contract in graph |
| 31–32 | Build contract analysis UI (risk gauge, clause cards, tactics) | Full contract view |
| 33 | Build contract list page with risk overview | All contracts visible |
| 34 | Cross-contract insights agent (consolidation, renewals) | Insight cards generated |
| 35 | Workflow suggestions display (priority cards, due dates) | Suggestions visible |
| 36 | "Missing clause" checklist UI | Missing clauses flagged |
| 37 | Procurement graph integration (contracts link to concept articles) | Unified graph |
| 38–40 | Testing with 10 real contracts, edge case handling | Phase 3 stable |

### Phase 4 — Self-Hosting & Community (Days 41–50)

**Goal:** One-command deploy, contributor-ready repo, public release

| Day | Task | Output |
|-----|------|--------|
| 41 | Write `docker-compose.yml` covering app, backend, Redis, Postgres, pgvector | One-command local dev stack |
| 42 | Write production `Dockerfile` for Next.js app and FastAPI backend | Images build cleanly |
| 43 | Write `.env.example` with all required env vars documented | Clear setup guide |
| 44 | Write `CONTRIBUTING.md` (code style, PR process, issue templates) | Contributor-ready repo |
| 45 | Write full `README.md` (what it is, screenshots, one-line deploy) | Public-facing project page |
| 46 | Onboarding flow (guided tour, sample data for new installs) | Smooth first-run experience |
| 47 | Email notifications (gap alerts, expiring contracts, weekly digest) via self-hosted or Resend | Optional notification layer |
| 48 | Admin dashboard (tenant health, usage, errors) | Operator visibility |
| 49 | Load testing, final bug fixes, deploy reference to Vercel + Fly.io + Railway | Deployment guides written |
| 50 | Cut v1.0.0 release, write changelog, publish to GitHub | Project is live |

---

## 12. File & Folder Structure

```
/
├── src/
│   ├── routes/                     # SvelteKit file-based routing
│   │   ├── (auth)/
│   │   │   ├── sign-in/+page.svelte
│   │   │   └── sign-up/+page.svelte
│   │   ├── (app)/
│   │   │   ├── +layout.svelte
│   │   │   ├── +layout.server.ts
│   │   │   ├── dashboard/+page.svelte
│   │   │   ├── sources/+page.svelte
│   │   │   ├── wiki/+page.svelte
│   │   │   ├── graph/+page.svelte
│   │   │   ├── ask/+page.svelte
│   │   │   ├── procurement/+page.svelte
│   │   │   └── settings/+page.svelte
│   │   └── api/                    # SvelteKit server routes (BFF layer)
│   │       ├── ingest/+server.ts
│   │       ├── query/+server.ts
│   │       ├── wiki/+server.ts
│   │       ├── contracts/+server.ts
│   │       ├── graph/+server.ts
│   │       └── webhooks/+server.ts
│   ├── lib/
│   │   ├── components/
│   │   │   ├── ui/                 # shadcn-svelte base components
│   │   │   ├── knowledge-graph/
│   │   │   │   ├── KnowledgeGraph3D.svelte
│   │   │   │   ├── NodeDetailPanel.svelte
│   │   │   │   ├── GraphFilters.svelte
│   │   │   │   └── GraphSearch.svelte
│   │   │   ├── wiki/
│   │   │   │   ├── ArticleView.svelte
│   │   │   │   ├── ArticleIndex.svelte
│   │   │   │   └── BacklinkPanel.svelte
│   │   │   ├── procurement/
│   │   │   │   ├── ContractUpload.svelte
│   │   │   │   ├── ClauseCard.svelte
│   │   │   │   ├── RiskGauge.svelte
│   │   │   │   ├── NegotiationTactics.svelte
│   │   │   │   └── InsightCard.svelte
│   │   │   └── shared/
│   │   │       ├── SourceUpload.svelte
│   │   │       ├── QueryInterface.svelte
│   │   │       ├── CitationBadge.svelte
│   │   │       └── ProcessingStatus.svelte
│   │   ├── supabase.ts
│   │   ├── clerk.ts
│   │   └── utils.ts
│   └── hooks.server.ts             # Clerk auth handler
├── backend/                        # FastAPI + Python workers
│   ├── api/
│   ├── workers/
│   ├── services/
│   └── prompts/
├── supabase/
│   ├── migrations/
│   └── functions/
│       ├── nightly-linter/
│       └── process-source/
├── .env.local
├── docker-compose.yml              # Redis, local Postgres for dev
├── package.json
├── README.md
├── CONTRIBUTING.md
└── LICENSE
```

---

## 13. API Reference

### Core Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/ingest` | Upload source (returns job ID) |
| GET | `/api/ingest/{job_id}` | Check ingestion status |
| POST | `/api/query` | Ask a question (returns answer + citations) |
| GET | `/api/wiki` | List all wiki articles for tenant |
| GET | `/api/wiki/{slug}` | Get single article + backlinks |
| GET | `/api/graph` | Get all nodes + edges for 3D graph |
| POST | `/api/contracts` | Upload contract PDF |
| GET | `/api/contracts/{id}` | Get contract analysis |
| GET | `/api/contracts/insights` | Cross-contract intelligence report |
| POST | `/api/lint` | Trigger linting run (manual) |
| GET | `/api/lint/report` | Latest linting report |

### Query Request/Response

```typescript
// POST /api/query
{
  "question": "What are our termination clauses?",
  "mode": "wiki_first"              // or "raw_only" or "contracts_only"
}

// Response
{
  "answer": "Based on your contracts, termination requires 90 days notice [1] except in cases of material breach where 30 days is sufficient [2].",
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
  "mode_used": "wiki",
  "latency_ms": 1240
}
```

---

## 14. Self-Hosting & Deployment

### One-Command Local Dev

```bash
git clone https://github.com/your-org/wikisense
cd wikisense
cp .env.example .env.local   # fill in your API keys
docker compose up
```

All services (Next.js, FastAPI, Celery worker, Redis, Postgres + pgvector) start together.

### Environment Variables Required

| Variable | Description |
|----------|-------------|
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk auth |
| `CLERK_SECRET_KEY` | Clerk auth |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase service role (backend only) |
| `OPENAI_API_KEY` | Required if using OpenAI for chat or embeddings |
| `ANTHROPIC_API_KEY` | Required if using Anthropic (Claude) for the procurement agent |
| `OLLAMA_BASE_URL` | Optional — defaults to `http://localhost:11434/v1` when Ollama is selected |
| `REDIS_URL` | Celery broker |
| `DATABASE_URL` | Postgres connection string |

### Running Fully Locally (No Cloud API Keys)

To run with no external API keys at all, install [Ollama](https://ollama.com) and pull two models:

```bash
ollama pull llama3.1          # chat / wiki compiler / Q&A
ollama pull nomic-embed-text  # embeddings
```

Then set each tenant's `llm_config` to:

```json
{
  "chat_provider": "ollama",
  "chat_model": "llama3.1",
  "embedding_provider": "ollama",
  "embedding_model": "nomic-embed-text"
}
```

Quality will be lower than GPT-4o but the entire pipeline works offline. LM Studio can be used as a drop-in replacement — just change the `base_url` to `http://localhost:1234/v1`.

### Deployment Options

| Option | Frontend | Backend | Database | Notes |
|--------|----------|---------|----------|-------|
| **Vercel + Fly.io** | Vercel | Fly.io | Supabase | Recommended for most |
| **Railway** | Railway | Railway | Railway Postgres | Simplest all-in-one |
| **Self-hosted** | VPS (nginx) | Docker | Postgres on VPS | Full control |

### Clerk vs Self-Hosted Auth

Clerk is used for auth and org management. If you prefer fully self-hosted auth, Clerk can be replaced with [Lucia](https://lucia-auth.com/) or [NextAuth.js](https://next-auth.js.org/). The `tenant_id` claim just needs to flow through the JWT — the rest of the system is auth-provider agnostic.

---

## 15. Learning Roadmap

### Week 1 — PDF Mastery
- Install PyMuPDF, extract text from 5 different contracts
- Use pdfplumber to extract tables from a contract
- Identify a scanned PDF and run pytesseract on it
- Goal: confidently extract clean text from any PDF

### Week 2 — RAG Foundations
- Build a minimal RAG pipeline from scratch (no LangChain yet)
- Embed 50 sentences, query by similarity, understand cosine distance
- Add LangChain text splitters, compare chunk sizes on a real contract
- Goal: understand RAG deeply, not as a black box

### Week 3 — Structured LLM Output
- Read Anthropic's tool use documentation end-to-end
- Build the clause extraction tool call from scratch
- Parse the JSON output and render it in a basic UI
- Goal: reliable structured output from Claude on real contracts

### Week 4 — Vector Search at Scale
- Set up pgvector in Supabase, migrate from ChromaDB
- Benchmark search quality: compare wiki-first vs raw-chunk retrieval
- Understand HNSW indexes vs IVFFlat for your data size
- Goal: production-quality retrieval

### Week 5 — 3D Visualisation
- Complete the react-force-graph-3d tutorial
- Render 100 nodes with custom geometry in Three.js
- Build the click-to-detail interaction
- Goal: smooth, informative 3D graph

---

## 16. Risk Register

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Poor OCR on scanned contracts | High | High | pytesseract fallback + manual upload warning |
| Wiki compilation costs spiral (GPT-4o per chunk) | Medium | High | Cache article updates, only re-compile changed sections |
| 3D graph performance with 1000+ nodes | Medium | Medium | Level-of-detail rendering, cluster at low zoom, paginate |
| Tenant data isolation failure | Low | Critical | RLS enforced at DB level, penetration test before launch |
| Claude API rate limits on contract analysis | Medium | Medium | Queue with Celery, retry backoff, show progress UI |
| Clause extraction misses critical clause | Medium | High | Show confidence score, warn "review by solicitor recommended" |
| Customer uploads a contract in a foreign language | Medium | Low | Auto-detect language, pass to Claude with language context |
| Self-hosted deployment misconfigures RLS | Low | High | Ship a database health-check script that validates all RLS policies are active |

---

## Implementation Notes

### Start Here (Day 1 Commands)

```bash
# Bootstrap
npm create svelte@latest wikisense -- --template skeleton --types typescript
cd wikisense
npx shadcn-svelte@latest init

# Auth
npm install @clerk/sveltekit

# Database
npm install @supabase/supabase-js

# Graph
npm install 3d-force-graph three @types/three

# Data fetching
npm install @tanstack/svelte-query

# Vercel adapter
npm install -D @sveltejs/adapter-vercel

# Python backend (separate directory)
pip install fastapi uvicorn celery redis pymupdf pdfplumber
pip install anthropic openai langchain-text-splitters pytesseract
pip install supabase pgvector pillow
```

### First Real Test

Before writing any UI, validate the core pipeline manually:

1. Pick a real supplier contract PDF
2. Run PyMuPDF on it, print the extracted text — is it clean?
3. Chunk it, print the chunks — do clause boundaries make sense?
4. Call Claude with the procurement system prompt — is the JSON output correct?
5. Calculate the cost for that one contract (tokens in + tokens out × price)

If that works, everything else is plumbing.

---

*Document version: 2.0 | Open Source*