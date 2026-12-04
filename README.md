<div align="center">

<img src="frontend/public/icon.svg" width="72" height="72" alt="Yentellect Logo" />

# Yentellect

### Socratic Research Workbench & Spectral Cognitive Engine

> *"Most AI makes you more informed. Yentellect makes you think better."*

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-5eb0ef.svg?style=flat-square)](LICENSE)
[![Next.js 14](https://img.shields.io/badge/Frontend-Next.js_14_%2B_TypeScript-0c0d12.svg?style=flat-square&logo=nextdotjs)](frontend/package.json)
[![FastAPI + LangGraph](https://img.shields.io/badge/Backend-FastAPI_%2B_LangGraph-0c0d12.svg?style=flat-square&logo=fastapi)](backend/pyproject.toml)
[![MCP SSE 2.0](https://img.shields.io/badge/Protocol-Native_MCP_SSE-5eb0ef.svg?style=flat-square)](frontend/public/bridge-server.mjs)
[![Backend Tests](https://img.shields.io/badge/Pytest-82%2F82_Passing-10b981.svg?style=flat-square)](backend/tests)
[![Live Lens Eval](https://img.shields.io/badge/Lens_Eval-12%2F12_Live_Pass-10b981.svg?style=flat-square)](frontend/eval/audit-rerun.md)

**[Try Live Web App](https://cog-research.vercel.app)** · **[UI Tour](#visual-tour)** · **[Use Cases](#real-world-use-cases)** · **[Math & Cognitive Engine](#mathematical--cognitive-foundations)** · **[MCP Agent Bridge](#mcp-bridge--three-tier-ai-engine)** · **[Quick Start](#quick-start)**

<br />

<img src="docs/screenshots/01-workbench-hero.png" alt="Yentellect Three-Pane Research Workbench" width="100%" />

*Three-pane Socratic Research Workbench displaying the Navier–Stokes Millennium Prize Problem rendered with KaTeX alongside structured Analogical Lens connection cards and the Saved Connections drawer.*

</div>

---

## Why Yentellect?

Most AI research tools behave like passive autocomplete engines: you paste a PDF, ask for a summary, and walk away with surface-level prose trapped inside an ephemeral chat log.

**Yentellect** is built specifically for PhD researchers, scientists, and engineers who work across mathematical, physical, biological, and computational boundaries. Rather than replacing your reasoning with generic answers, it pairs a **local-first IDE workbench** with **Socratic reasoning lenses**, **spectral graph theory**, **Vector Symbolic Architectures (VSA)**, and a native **Model Context Protocol (MCP)** bridge to autonomous coding agents.

| Capability | Typical AI Chat Wrapper | Yentellect Research Workbench |
| :--- | :--- | :--- |
| **Core Epistemology** | Generic summaries & fluency-first replies | **Analogical** & **Systems** lenses enforcing explicit relational mappings, failure boundaries (`breaks`), and falsifiable tests |
| **Knowledge Topology** | Flat list of disconnected chat threads | Weighted concept graph monitored via spectral gap ($\lambda_2$), random-walk entropy ($H_c$, $h_{\text{rate}}$), and 5 cognitive regimes |
| **Breaking Silos** | User must notice hidden gaps manually | **Fiedler harmonic potential** ($f = D^{-1/2}\psi_2$) detects bottlenecks and computes maximally mixing cross-domain bridges |
| **Concept Synthesis** | Ad-hoc word mashups | Degree-preserving graph coarsening ($u \oplus v$) coupled with **Fauconnier & Turner 4-Space Conceptual Blending** |
| **Research Workspace** | Plain chat box | **CodeMirror 6 + KaTeX** LaTeX editor, local IndexedDB library, multi-platform paper/dataset importer, `Ctrl/Cmd+K` palette |
| **Coding Agent Integration** | Copy-paste snippets between browser & IDE | **Native MCP SSE server** (`:8787/mcp`) letting Claude Code, Cline, and Cursor read live equations and write discoveries back |
| **Ownership & Privacy** | Account wall + vendor server lock-in | **Zero-login Guest Mode**, browser IndexedDB storage (`yentellect.library.v1`), client-direct **BYOK**, and local **Ollama / OpenCode** inference |

---

## Visual Tour

Explore the live interfaces across the workbench, 3D spectral graph, MCP bridge, and Socratic dialogue studio:

<table align="center">
  <tr>
    <td width="50%" valign="top">
      <a href="docs/screenshots/08-codemirror-katex-split.png">
        <img src="docs/screenshots/08-codemirror-katex-split.png" alt="Split CodeMirror 6 and KaTeX Preview" />
      </a>
      <br />
      <strong>CodeMirror 6 + Live KaTeX Split Editor</strong><br />
      <sub>Author research notes in Markdown with inline/display LaTeX (<code>$...$</code>, <code>$$...$$</code>), switch between Read / Split / Edit modes, and highlight any passage via the Floating Selection Toolbar to probe with a Socratic lens.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="docs/screenshots/02-command-palette.png">
        <img src="docs/screenshots/02-command-palette.png" alt="Command Palette" />
      </a>
      <br />
      <strong>Unified Command Palette (<code>Ctrl/Cmd + K</code>)</strong><br />
      <sub>Fuzzy search across 23+ workbench commands organized into category pills (<code>Research</code>, <code>Writing</code>, <code>Lenses</code>, <code>Views</code>, <code>Shortcuts</code>) with alias matching for <em>arxiv</em>, <em>latex</em>, <em>split</em>, and <em>spectral</em>.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/screenshots/03-multi-platform-importer.png">
        <img src="docs/screenshots/03-multi-platform-importer.png" alt="Multi-Platform Research and Dataset Importer" />
      </a>
      <br />
      <strong>Multi-Platform Research &amp; Dataset Importer</strong><br />
      <sub>Ingest arXiv IDs/URLs, Crossref DOIs, bioRxiv/medRxiv preprints, PubMed/PMC articles, web publications, PDF uploads, Markdown notes, and CSV/TSV/JSON datasets straight into Dexie IndexedDB.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="docs/screenshots/04-spectral-graph-3d.png">
        <img src="docs/screenshots/04-spectral-graph-3d.png" alt="3D Cognitive Lattice and Spectral Diagnostics HUD" />
      </a>
      <br />
      <strong>3D Cognitive Lattice &amp; Spectral Telemetry HUD</strong><br />
      <sub>Interactive Three.js force graph embedded right inside an editor tab (<code>Ctrl+G</code>) displaying active concepts (<i>V</i><sup>+</sup>), session orbs, VSA fusion geodesics, live regime diagnostics (<code>λ₂</code>, <code>H_c</code>, <code>h_rate</code>), and pulsing emerald Fiedler bridges.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/screenshots/05-spectral-bridge-inspector.png">
        <img src="docs/screenshots/05-spectral-bridge-inspector.png" alt="Spectral Bridge Node Inspector" />
      </a>
      <br />
      <strong>Fiedler Bridge Candidate &amp; Node Inspector</strong><br />
      <sub>Clicking any vertex opens structural metadata, confidence decay, fusion ancestry, or exact Fiedler harmonic potential guidance (e.g., bridging <em>Guide RNA Targeting ↔ Kolmogorov Cascade</em> with gap <code>Δf = 0.546</code>).</sub>
    </td>
    <td width="50%" valign="top">
      <a href="docs/screenshots/06-ai-engine-mcp-modal.png">
        <img src="docs/screenshots/06-ai-engine-mcp-modal.png" alt="AI Engine BYOK and MCP Integration Modal" />
      </a>
      <br />
      <strong>Three-Tier AI Engine &amp; Native MCP Modal</strong><br />
      <sub>Switch seamlessly between Hosted Cloud AI, zero-leak browser-direct BYOK (Claude 3.5, GPT-4o, DeepSeek R1, Gemini), Local Ollama/OpenCode, or 1-click MCP setup for Claude Code, Cline, and Cursor.</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <a href="docs/screenshots/07-socratic-dialogue-session.png">
        <img src="docs/screenshots/07-socratic-dialogue-session.png" alt="Socratic Cognitive Dialogue Studio" width="78%" />
      </a>
      <br />
      <strong>Interactive Socratic Dialogue Studio (<code>/session</code>)</strong><br />
      <sub>Multi-turn LangGraph Socratic engine powered by real-time 8-dimensional behavioral NLP signal extraction, thinking-mode classification, and topology-aware prompts that steer dialogues across compartmentalized silos.</sub>
    </td>
  </tr>
</table>

---

## Real-World Use Cases

### 1. Cross-Disciplinary Literature Synthesis (PhD & Theoretical Research)
- **Workflow**: Load an arXiv preprint or drop a local PDF into the workbench, switch to **Read** or **Split** view with live KaTeX equations, highlight a dense theorem or PDE (like Navier–Stokes vortex stretching `(u · ∇)u`), and click **`Analogical`** in the Floating Selection Toolbar.
- **Outcome**: Instead of a generic textbook explanation, the Analogical Lens generates structured `Mapping` tables (≥3 role-to-role correspondences), isolates what **Transfers**, explicitly warns where the analogy **Breaks**, and proposes a **Falsifiable Test**. Useful connections are saved with **`Keep connection`** into your drawer and 2D/3D graphs.

### 2. Escaping Conceptual Silos via Spectral Bridge Discovery
- **Workflow**: As you explore topics across separate disciplines (e.g. Fluid Dynamics, Machine Learning, Genomics, Thermodynamics), the backend constructs your weighted graph $G = (V, E, W)$ and evaluates $\lambda_2(\mathcal{L}_{\text{sym}})$ in real time.
- **Outcome**: When your knowledge graph enters a **`COMPARTMENTALIZED`** state ($\lambda_2 < 0.15$), the **Spectral Bridge HUD** pinpoints the non-adjacent pair $(u^*, v^*)$ at opposite extremes of the Fiedler potential—maximally accelerating graph mixing upon connection—and lets you synthesize an emergent blend via Fauconnier & Turner's 4-Space Conceptual Blending engine (`POST /graph/synthesize`).

### 3. Co-Reasoning with Autonomous Coding Agents (`MCP`)
- **Workflow**: Run `bridge.bat` (or `frontend/public/bridge-server.mjs`) to activate the native Model Context Protocol server at `http://127.0.0.1:8787/mcp`, and attach Claude Code, Cline, or Cursor. As you edit KaTeX derivations inside the browser workbench, `DocEditorPane` automatically mirrors active document context to the local bridge.
- **Outcome**: Your coding agent calls `yentellect_get_current_paper` to inspect the exact boundary conditions and equations you are studying, calls `yentellect_ask_lens` to examine algorithmic bottlenecks through Systems or Analogical thinking, implements clean NumPy/PyTorch numerical verifications, and persists new cross-domain links back into your research graph via `yentellect_add_connection`.

### 4. Local-First STEM Lab Notebook & Dataset Workbench
- **Workflow**: Launch Yentellect directly in Guest Mode (or via `desktop.bat` as a standalone desktop window on Windows). Import experimental `.csv`/`.tsv`/`.json` datasets for automatic schema & preview table extraction alongside Markdown research notes.
- **Outcome**: Everything persists locally in browser IndexedDB (`yentellect.library.v1`). Pair with client-side **BYOK** or **Ollama / Local AI** so proprietary preprints, lab datasets, and unpublished conjectures never touch external application servers.

---

## System Architecture

```mermaid
flowchart TB
    subgraph Browser["Browser / Desktop App (Next.js 14 · TypeScript)"]
        UI["Three-Pane Workbench<br/>CodeMirror 6 · KaTeX · 2D/3D ForceGraph"]
        Dexie[("Dexie IndexedDB<br/>yentellect.library.v1")]
        TSVSA["Client VSA Module<br/>512-dim Circular Conv"]
        UI <--> Dexie
        UI <--> TSVSA
    end

    subgraph Inference["Three-Tier AI Engine"]
        Cloud["Hosted Cloud AI<br/>POST /api/lens (Groq / Gemini)"]
        BYOK["Client-Side BYOK<br/>Anthropic · OpenAI · OpenRouter · DeepSeek"]
        LocalAI["Local Machine AI<br/>Ollama (:11434) · OpenCode Zen"]
    end

    subgraph Bridge["Native MCP Bridge (Bun :8787)"]
        SSE["SSE + JSON-RPC 2.0 Server<br/>http://127.0.0.1:8787/mcp"]
        Sync["POST /api/active-paper<br/>Live Editor Mirror"]
        Agents["Autonomous Coding Agents<br/>Claude Code · Cline · Cursor · Codex"]
        Agents <--> SSE
        SSE <--> Sync
    end

    subgraph Backend["Cognitive Backend (FastAPI · Python 3.11+)"]
        LG["LangGraph 9-State Machine<br/>/sessions/start · /turn · /end"]
        NLP["8D Behavioral Signal Extractor<br/>spaCy / NLTK + Regex Fallback"]
        Spectral["Spectral Graph & Orchestrator<br/>H_c · h_rate · λ₂ · Fiedler Bridge · u ⊕ v"]
        Synth["ConceptSynthesizer<br/>4-Space Conceptual Blending LLM"]
        DB[("SQLite (yentellect.db)<br/>or Supabase PostgreSQL")]
        LG <--> NLP
        LG <--> Spectral
        Spectral <--> Synth
        LG & Spectral <--> DB
    end

    UI <--> Inference
    UI -- "Autosave Context" --> Sync
    UI -- "REST / Bearer or Guest Token" --> Backend
```

### Core Platform Capabilities

- **IDE Workbench Shell (`frontend/components/workbench/`)**: Resizable splitters persisted to `yentellect.layout.v1`, single command registry (`lib/workbench/commands.ts`), `Cmd/Ctrl+K` palette with 6 category tabs, `Cmd/Ctrl+B` Explorer, `Cmd/Ctrl+J` Connections Drawer, `Cmd/Ctrl+Shift+L` Lens Chat, `Cmd/Ctrl+G` 3D Graph Tab, and `Cmd/Ctrl+1..5` Lens switching.
- **Multi-Format Research Ingestion (`lib/workbench/import-client.ts` + `/api/import/*`)**: Classifies and parses **arXiv** (`id` or `abs/pdf` URLs), **Crossref DOIs**, **bioRxiv / medRxiv** preprints, **PubMed / PMC** IDs, **Web / Journal Articles**, **PDF** uploads (`pdf-parse`), **Markdown/Text**, and tabular **CSV/TSV/JSON** datasets.
- **Socratic Lens Engine (`frontend/lib/lens/`)**:
  - **Active Lenses**: **Analogical** (structural mapping tables + breakdown limits + verification test) and **Systems** (causal stocks/flows/variables, signed links `+/-` with delays, reinforcing/balancing feedback loops, leverage points, and untested assumptions).
  - **Beta Thinking Modes** (`frontend/lib/modes.ts`, toggleable in Settings): **Convergent**, **Divergent**, **Metacognitive**, and **Default Mode Network (DMN)**.
  - **Strict Zod Verification & Config Honesty (`schema.ts`, `run.ts`)**: Enforces valid structured JSON with 1 validation retry, scrubs secret substrings from errors, and explicitly surfaces degraded fallbacks rather than silently faking structured connections.

---

## Mathematical & Cognitive Foundations

Yentellect moves beyond ad-hoc similarity scores by modeling your concept graph $G = (V, E, W)$ as a weighted Markov random walk paired with Vector Symbolic Representations.

### 1. Multiscale Random-Walk Observables (`backend/graph.py`)

To avoid "ghost node inflation" from isolated nodes and cleanly represent internal concept reinforcement, Yentellect restricts evaluation to the **active support** $V^+ = \{u \in V : d(u) > 0\}$ and uses the stub-weight adjacency convention $W_{uu} = 2\,w_{\text{loop}}(u)$ (counting both incident half-edge stubs of undirected self-loops). Given weighted degree $d(u) = \sum_{v \in V^+} W_{uv}$, total volume $D = \sum_{u \in V^+} d(u)$, stationary distribution $\pi(u) = d(u)/D$, and Markov transition matrix $P_{uv} = W_{uv}/d(u)$:

<details>
<summary><strong>Expand exact mathematical definitions (Stationary Entropy, Entropy Rate, Spectral Gap, Coarsening &amp; VSA)</strong></summary>

1. **Stationary Distributional Complexity ($t \to \infty$, Salience Balance)**:
   $$H_c(G) = -\sum_{u \in V^+} \pi(u) \log_2 \pi(u)$$

2. **Local Transition Entropy Rate ($t = 1$, Branching Complexity)**:
   $$h_{\text{rate}}(G) = -\sum_{u \in V^+} \pi(u) \sum_{v \in V^+} P_{uv} \log_2 P_{uv}$$

3. **Symmetric Normalized Laplacian Spectral Gap (Global Mixing & Multi-Cluster Spectrum)**:
   $$\mathcal{L}_{\text{sym}} = I - D_{\text{deg}}^{-1/2} W D_{\text{deg}}^{-1/2}, \quad \lambda_2(\mathcal{L}_{\text{sym}}) \in [0, 2], \quad (\lambda_2, \dots, \lambda_5)$$
   All three observables ($H_c$, $h_{\text{rate}}$, $\lambda_2$) are mathematically invariant to adding disconnected nodes and invariant under uniform positive edge-weight decay $W \mapsto \gamma W$ ($\gamma > 0$).

4. **Degree-Preserving Concept Coarsening ($u \oplus v$)**:
   Merging $u$ and $v$ into $z$ accumulates external weights $w_{zx} = w_{ux} + w_{vx}$ and converts internal affinity into self-loop volume $w_{\text{loop}}(z) = w_{\text{loop}}(u) + w_{\text{loop}}(v) + w_{uv}$. This strictly conserves total degree volume ($D' = D$) and produces the exact analytical entropy drop:
   $$\Delta H_c = -\left(\pi(u) + \pi(v)\right) h_2\!\left(\frac{\pi(u)}{\pi(u) + \pi(v)}\right) \le 0$$

5. **Fiedler Spectral Bridge Recommendation (`backend/orchestrator.py`)**:
   Using the Fiedler eigenvector $\psi_2$ associated with $\lambda_2(\mathcal{L}_{\text{sym}})$, Yentellect computes the harmonic potential $f = D_{\text{deg}}^{-1/2}\psi_2$ and identifies the non-adjacent pair maximizing bottleneck separation:
   $$(u^*, v^*) = \arg\max_{\substack{u, v \in V^+ \\ W_{uv} = 0}} |f(u) - f(v)|$$

6. **Vector Symbolic Architecture (VSA / Holographic Reduced Representations)**:
   Both Python (`backend/core/vsa.py`) and TypeScript (`frontend/lib/combination/vsa.ts`) share deterministic seeded 512-dimensional mode vectors (`Jenkins` + `Mulberry32`) and circular convolution operators (`bind`, `unbind`, `bundle`, cosine `similarity`) to encode multi-mode sessions and cross-session conceptual similarity.

</details>

### 2. Cognitive Regime State Machine (`backend/orchestrator.py`)

`CognitiveGraphOrchestrator` tracks temporal derivatives ($\Delta H_c, \Delta h_{\text{rate}}, \Delta \lambda_2$) across sessions and classifies your active knowledge topology into five operational regimes—and injects these diagnostics directly into the Socratic LLM system prompt (`backend/core/session.py`):

| Cognitive Regime | Mathematical Trigger | Epistemic Meaning & Socratic Guidance |
| :--- | :--- | :--- |
| **`INACTIVE`** | $\|V^+\| < 2$ | Fewer than two connected concepts exist; prompts initial exploration. |
| **`COMPARTMENTALIZED`** | $\text{components} > 1 \;\lor\; \lambda_2 < 0.15$ | Siloed clusters separated by a bottleneck cut; triggers **Fiedler Bridge Healing**. |
| **`FIXATED`** | $H_c / \log_2 m < 0.55$ | Salience collapsed onto a few dominant hubs; prompts **Divergent** exploration. |
| **`RIGID_ROUTINE`** | $h_{\text{rate}} / \log_2 m < 0.35$ | Well connected globally, but locally deterministic transitions; prompts **Analogical** reframing. |
| **`INTEGRATED`** | Above all thresholds | Balanced salience ($H_c$), flexible transitions ($h_{\text{rate}}$), and strong cross-domain mixing ($\lambda_2$). |

### 3. 8-Dimensional Behavioral NLP Signal Extractor (`backend/core/signals.py`)

During interactive dialogues (`/session`), Yentellect extracts 8 normalized `[0, 1]` linguistic markers mapped to cognitive neuroscience correlates (`Models`: DLPFC, Frontopolar Brodmann 10, Anterior PFC, PCC/mPFC) to classify modes (`Convergent`, `Divergent`, `Analogical`, `Metacognitive`, `Systems`, `DMN`):
- `type_token_ratio` (lexical diversity) · `question_density` (inquiry curiosity) · `hedge_word_rate` (uncertainty calibration) · `self_correction_rate` (online executive monitoring) · `cross_domain_refs` (conceptual bridging distance) · `first_person_rate` (DMN self-reference) · `sentence_complexity` (syntactic working-memory load) · `ideational_fluency` (unique concept density).

---

## Empirical Validation & Benchmark Results

All mathematical identities, spectral bridge improvements, and LLM outputs are backed by automated test suites and empirical verification scripts inside the repository:

| Evaluation Suite | Scenario / Target | Measured Result | Reference Artifact |
| :--- | :--- | :--- | :--- |
| **Fiedler Cut Optimization** | Compartmentalized Two-Silo Benchmark Graph | Fiedler bridge yields **$\Delta \lambda_2 = +0.05122$** vs. intra-domain **$-0.00009$** (**$>560\times$ higher mixing gain**) | [`eval_concept_synthesis.py`](backend/eval/eval_concept_synthesis.py) · [`eval_results.json`](backend/eval/eval_results.json) |
| **Raw Cross-Domain Healing** | 3-Cluster Graph (*Genomics · Deep Learning · Thermodynamics*) | Recommends *Guide RNA Spacer Targeting ↔ Carnot Cycle Efficiency Limit* ($\Delta f = 0.3838$); raises **$\lambda_2: 0.00268 \to 0.11919$**, yields *Carnot-Guided RNA Thermodynamic Efficiency* | [`verify_combination_mechanism_raw_data.py`](backend/eval/verify_combination_mechanism_raw_data.py) · [`raw_data_combination_verification.json`](backend/eval/raw_data_combination_verification.json) |
| **Coarsening Entropy Identity** | 5 Historical Breakthroughs (*PINNs, Genetic Algorithms, Von Neumann Quantum Entropy, Predictive Processing, Hopfield Networks*) | Analytical vs. empirical $\Delta H_c = -0.40741$ bits matches to **$5.6 \times 10^{-17}$ bits** (and $1.67 \times 10^{-16}$ bits on raw verification) | [`concept_combination_benchmarks.json`](backend/data/concept_combination_benchmarks.json) |
| **Live LLM Socratic Lens Eval** | 6 Seminal Papers × 2 Lenses (Groq `openai/gpt-oss-120b`) | **12/12 (100%) pass** with **0 fallbacks & 0 errors**; **24/24 (100%)** hardened human rubric score (structural validity, non-obviousness, actionability, honesty) | [`audit-rerun.md`](frontend/eval/audit-rerun.md) · [`report.md`](frontend/eval/report.md) |
| **Backend Unit & Invariant Suite** | Exact closed-form spectra ($K_5, C_6, P_3, S_N$), VSA invariants, signal extractor, session lifecycle | **82/82 tests passing** (`pytest backend/tests/`) | [`backend/tests/`](backend/tests) |

---

## MCP Bridge & Three-Tier AI Engine

### Connect Your Coding Agent (`http://127.0.0.1:8787/mcp`)

Start the lightweight Bun SSE bridge locally (Windows one-liner or cross-platform script):

```bash
bun frontend/public/bridge-server.mjs
```

Or on Windows Command Prompt using the standalone launcher:

```cmd
curl -sL https://cog-research.vercel.app/bridge.bat -o bridge.bat && bridge.bat
```

Connect your agent with one command or JSON snippet:

- **Claude Code CLI**:
  ```bash
  claude mcp add yentellect http://127.0.0.1:8787/mcp
  ```
- **Cline / Cursor / Claude Desktop** (`cline_mcp_settings.json` / `.cursor/mcp.json`):
  ```json
  {
    "mcpServers": {
      "yentellect": {
        "url": "http://127.0.0.1:8787/mcp"
      }
    }
  }
  ```

### Exposed MCP Tools

| MCP Tool | Purpose |
| :--- | :--- |
| `yentellect_get_current_paper` | Reads the active document, abstract, conjecture, and governing KaTeX equations currently open in the editor. |
| `yentellect_get_socratic_connections` | Retrieves structured Analogical & Systems connections, confidence scores, and insights. |
| `yentellect_ask_lens` | Invokes Analogical or Systems Socratic reasoning on an arbitrary excerpt or the active paper. |
| `yentellect_add_connection` | Injects agent-discovered cross-domain analogies back into the workbench knowledge graph. |
| `yentellect_search_concepts` | Searches stored concepts and synthesized nodes across domains. |

### Three-Tier AI Inference Architecture

1. **Hosted Cloud AI**: Fast server-side inference via Groq (`openai/gpt-oss-120b` / `llama-3.3-70b-versatile`) or Gemini 2.0 Flash with comma-separated multi-key rotation and failover.
2. **Bring Your Own Key (BYOK)**: Direct browser-to-vendor `fetch()` to **Anthropic** (Claude 3.5 Sonnet), **OpenAI** (GPT-4o / o1), **OpenRouter** (DeepSeek R1), **Groq**, **Google Gemini**, or any **Custom OpenAI-Compatible** endpoint. API keys remain strictly in your browser `localStorage` and never pass through Yentellect servers.
3. **Local Machine AI**: Connect directly from the browser to **Ollama** (`http://127.0.0.1:11434`), **LM Studio**, **vLLM**, or **OpenCode Zen** (`bridge.bat`).

---

## Quick Start

### Option 1: Try Instantly in Your Browser (Zero-Login Guest Mode)
Open **[cog-research.vercel.app](https://cog-research.vercel.app)** — or run the frontend locally—without creating an account.
- **What works immediately as Guest**: CodeMirror 6 + KaTeX editor, Demo Paper (`Navier–Stokes`), Markdown/TXT/CSV/JSON local imports, Crossref DOI & PubMed imports, client-side **BYOK** and **Local Machine** Lenses, Saved Connections drawer, local **Dexie IndexedDB** storage (`yentellect.library.v1`), interactive `/session` dialogues, and the 3D Knowledge Graph (`Ctrl+G`).
- **Optional Supabase Sign-In**: Server-proxied Next.js routes (`/api/lens` hosted cloud inference, `/api/import/arxiv`, `/api/import/article`, `/api/import/pdf`) and cross-device PostgreSQL sync authenticate via optional Supabase credentials (see [`.env.example`](.env.example) & [`frontend/.env.example`](frontend/.env.example)).

### Option 2: Windows Native Desktop App (`desktop.bat` / PWA)
Launch Yentellect as a dedicated borderless desktop window (via Edge/Chrome App Mode):
```cmd
git clone https://github.com/rishibagale/yentellect.git
cd yentellect
desktop.bat
```
Or install from Chrome / Edge as a **Progressive Web App (PWA)** using [`frontend/public/manifest.json`](frontend/public/manifest.json) via the browser address-bar install icon.

### Option 3: Full Local Stack (Frontend + Spectral Cognitive Backend)

**1. Start the Next.js 14 Workbench (`http://localhost:3000`)**
```bash
git clone https://github.com/rishibagale/yentellect.git
cd yentellect/frontend
cp .env.example .env.local   # Configure API/BYOK keys or NEXT_PUBLIC_API_URL=http://localhost:8000
npm install
npm run dev
```

**2. Start the Python Cognitive & Spectral Backend (`http://localhost:8000`)**
```bash
cd yentellect
cp .env.example .env         # Optional: add GROQ_API_KEY; falls back cleanly to SQLite locally
uv sync --project backend --all-extras
uv run --project backend python -m spacy download en_core_web_sm
uv run --project backend uvicorn backend.api.main:app --reload --port 8000
```

---

## Repository Layout & Verification

```text
yentellect/
├── desktop.bat                         # Windows standalone Desktop App Mode launcher
├── LICENSE                             # Apache License 2.0
├── frontend/                           # Next.js 14 Research Workbench (TypeScript)
│   ├── app/                            # `/`, `/session`, `/profile`, `/history`, `/settings`, `/api/*`
│   ├── components/workbench/           # Shell, DocEditorPane (CodeMirror+KaTeX), LensPanel, CommandPalette, KnowledgeGraph
│   ├── lib/lens/                       # Prompt specs, Zod schemas, provider presets, rotation/failover
│   ├── lib/combination/                # 512-dim TypeScript VSA math mirror
│   ├── eval/ & scripts/                # Live LLM evaluation harness & graded benchmark reports
│   └── public/                         # MCP SSE server (`bridge-server.mjs`), `bridge.bat`, PWA `manifest.json`
├── backend/                            # FastAPI + LangGraph Cognitive Engine (Python 3.11+)
│   ├── graph.py & orchestrator.py      # Multiscale random-walk observables (H_c, h_rate, λ₂), Coarsening, Fiedler Bridge
│   ├── core/                           # 4-Space ConceptSynthesizer, 8D Signals, Mode Classifier, VSA, LangGraph session
│   ├── api/routes/                     # REST endpoints (`/sessions/*`, `/graph/*`, `/profile/*`, `/dashboard/*`)
│   ├── db/                             # SQLite (`yentellect.db`) & Supabase PostgreSQL adapters + RLS policies
│   ├── eval/ & data/                   # Empirical validation harnesses & historical breakthrough benchmarks
│   └── tests/                          # 82 unit, spectral invariant, VSA, and session lifecycle tests
└── docs/screenshots/                   # Live UI captures showcased in this README
```

### Run Verification Suites

```bash
# 1. Run backend mathematical, VSA, graph, and session lifecycle tests (82 tests)
pytest -o addopts="" backend/tests/ -v

# 2. Verify spectral bridge optimization & analytical coarsening precision
python backend/eval/eval_concept_synthesis.py
python backend/eval/verify_combination_mechanism_raw_data.py

# 3. Frontend TypeScript check & production build
cd frontend
npx tsc --noEmit && npm run build

# 4. Run live Socratic Lens evaluation harness (set your provider key in frontend/.env.local)
./node_modules/.bin/tsx.cmd scripts/eval-lenses.ts --out audit-check.md --delay-ms 15000
```

---

## License

Licensed under the **[Apache License, Version 2.0](LICENSE)** © 2024–2026 Rishi Bagale.

You are free to use, fork, modify, distribute, and build commercial or academic tools on top of Yentellect in accordance with the Apache 2.0 terms (including patent grant and notice preservation).
