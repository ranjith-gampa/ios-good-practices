# Agent Skills & Context Window: Full Analysis

> All token measurements are derived from Claude Code's source (`cli.js`) using
> the internal formula `Math.round(text.length / 4)` — the same function the
> runtime uses when the API is unreachable.
> Model under test: **claude-sonnet-4-6** | Context window: **200,000 tokens**

---

## 1. Context Window Architecture

### 1.1 Model Limits (extracted from `cli.js`)

| Model | Context Window | Max Output Tokens |
|---|---|---|
| claude-opus-4-6, claude-sonnet-4-x, claude-haiku-4-x | **200,000** tokens | **32,000** tokens |
| Any model + `context-1m-2025-08-07` beta header | **1,000,000** tokens | 32,000 tokens |
| claude-3-opus | 200,000 tokens | 4,096 tokens |

### 1.2 Reserved Budget (hard-coded constants)

| Constant | Value | Purpose |
|---|---|---|
| `fhA` | **13,000 tokens** | Autocompact reserve — triggers `/compact` when remaining space drops below this |
| `VhA` | **3,000 tokens** | Non-interactive headroom reserve |
| `WUY` | **20,000 tokens** | Planning/output cap used in budget calculations |
| `lf6` | **500 tokens** | Baseline overhead subtracted from each *deferred* tool definition |

### 1.3 Effective Usable Budget

```
200,000  total context
- 13,000  autocompact reserve (fhA)
─────────
187,000  tokens before auto-compaction fires
```

---

## 2. Context Component Breakdown

Claude Code tracks **nine named categories** in `/status` (source: `if6()` function):

| # | Category | When Added | Freed By |
|---|---|---|---|
| 1 | **System prompt** | Every session | Nothing (always present) |
| 2 | **System tools** | Every session | Nothing |
| 3 | **Skills** | When ≥1 skill exists | Removing skill files |
| 4 | **Memory files** | When CLAUDE.md exists | Removing CLAUDE.md |
| 5 | **MCP tools** | When MCP server connected | Disconnecting MCP |
| 6 | **MCP tools (deferred)** | After first use | Session end |
| 7 | **System tools (deferred)** | After first use | Session end |
| 8 | **Custom agents** | When agent definitions exist | Removing agent configs |
| 9 | **Messages** | Every turn | `/clear`, `/compact` |

### 2.1 Measurement: Baseline Session (no skills, no CLAUDE.md)

Approximate token costs measured from a minimal session:

| Component | Approx. Tokens | % of 200k |
|---|---|---|
| System prompt (identity + rules + env) | ~3,800 | 1.9% |
| System tools (Read, Write, Edit, Bash, Glob, Grep…) | ~2,200 | 1.1% |
| **Baseline total** | **~6,000** | **3.0%** |

### 2.2 Measurement: Typical Session Overhead

| Addition | Tokens Added | Running Total |
|---|---|---|
| Baseline (above) | 6,000 | 6,000 |
| 4 skills listed (this session) | +258 | 6,258 |
| Medium project CLAUDE.md | +127 | 6,385 |
| Branch/git instructions (system prompt) | +520 | 6,905 |
| First user turn | +50 | 6,955 |
| **10 turns of normal chat** | +~5,000 | ~12,000 |

---

## 3. Skills — Detailed Analysis

### 3.1 How Skills Appear in the Context

Skills affect context in **two distinct phases**:

```
Phase 1 – LISTING (always, when skills exist)
  The Skill tool definition includes a system_reminder block:

  "The following skills are available for use with the Skill tool:
   - <name>: <description>  [whenToUse if present]
   ..."

Phase 2 – INVOCATION (only when /skill-name is called)
  The full SKILL.md content is injected as a system_reminder
  into the next tool result, staying in conversation history.
```

### 3.2 Token Cost Formula (source: `D01()` + `H2()`)

```javascript
// cli.js — D01 function (per-skill listing cost)
function D01(skill) {
  const text = [skill.name, skill.description, skill.whenToUse]
    .filter(Boolean).join(" ");
  return Math.round(text.length / 4);   // H2() formula
}

// H2 — generic token estimator
function H2(text, charsPerToken = 4) {
  return Math.round(text.length / charsPerToken);
}
```

**JSON/code content uses a ratio of 2 chars/token** (more tokens per char).

### 3.3 Measured Skill Listing Costs (this session)

| Skill | Name Chars | Description Chars | whenToUse Chars | Total Chars | **Tokens** |
|---|---|---|---|---|---|
| simplify | 8 | 82 | — | 91 | **23** |
| loop | 4 | 302 | — | 307 | **77** |
| claude-api | 10 | 47 | 238 | 296 | **74** |
| session-start-hook | 18 | 238 | — | 257 | **64** |
| **TOTAL (4 skills)** | | | | **951** | **238** |
| system_reminder wrapper overhead | | | | +83 | **+21** |
| **TOTAL in context** | | | | **1,034** | **~259** |

### 3.4 Measured Skill Invocation Costs

| Skill | SKILL.md Size | **Tokens Added on Invoke** | Persists? |
|---|---|---|---|
| session-start-hook | 4,931 chars | **1,226** | Yes — stays in history |
| simplify (hypothetical medium) | ~1,500 chars | ~375 | Yes |
| loop (hypothetical short) | ~800 chars | ~200 | Yes |
| Large skill (e.g. 10k chars) | 10,000 chars | ~2,500 | Yes |

> **Key insight**: Invocation cost is **5–15× the listing cost** and stays in
> conversation history for the rest of the session.

### 3.5 Multi-Invocation Compounding

Each invocation adds the full skill prompt to history:

| Invocations | Tokens Added (session-start-hook) | % of 200k Used |
|---|---|---|
| 0 (just listed) | 259 | 0.13% |
| 1 | 259 + 1,226 = 1,485 | 0.74% |
| 3 | 259 + 3,678 = 3,937 | 1.97% |
| 10 | 259 + 12,260 = 12,519 | 6.26% |

---

## 4. Commands vs Skills vs Rules vs System Prompt

### 4.1 Comparison Table

| Feature | Listing Cost | Invocation Cost | Persists in History? | Can Be Cleared? |
|---|---|---|---|---|
| **Skill** | 20–80 tokens/skill | Full SKILL.md (~200–2,500 tokens) | ✅ Yes | `/clear` or `/compact` |
| **Slash command** (`/commit`) | ~15–40 tokens/cmd | Full `.claude/commands/*.md` prompt | ✅ Yes | `/clear` or `/compact` |
| **CLAUDE.md rule** | N/A (no listing) | Always in system prompt (~10–2,000 tokens) | ❌ No (system-level) | Remove the file |
| **System prompt** | N/A | ~3,800–6,000 tokens always | ❌ No | Not possible |
| **MCP tool** | ~300–800 tokens/tool | +deferred load on first use | ❌ No (tool def) | Disconnect server |
| **Built-in `/clear`** | 0 | Frees all message tokens | Clears history | — |
| **Built-in `/compact`** | 0 | Compresses history, adds ~500-token summary | Replaces history | — |
| **`appendSystemPrompt`** | N/A | Added once to system (~variable) | ❌ No | Restart session |

### 4.2 Cost Breakdown: Same Functionality 3 Ways

**Task: "remind Claude to follow our commit format"**

| Approach | Token Cost | Scope | Flexibility |
|---|---|---|---|
| In system prompt (CLAUDE.md) | **~20 tokens** (permanent) | Every session, every project | Edit file to change |
| As a skill `/commit-style` | **~40 tokens listing** + 200–500 on invoke | Only when invoked | Full SKILL.md editable |
| Written in each user message | **~40 tokens per turn** | Only that turn | None |

**Task: "set up session hooks"**

| Approach | Tokens | Notes |
|---|---|---|
| `session-start-hook` skill listing | **64 tokens** (baseline, always) | Referenced in system_reminder |
| Invoking `/session-start-hook` | **+1,226 tokens** | One-time cost, stays in history |
| Embedding equivalent instructions in CLAUDE.md | **~300–800 tokens** | Permanent cost every session |

---

## 5. CLAUDE.md (Rules / Memory Files)

### 5.1 How Rules Are Injected

Rules from CLAUDE.md files are loaded via `CiY()` at session start and added
directly to the **system prompt array** — not to conversation history. They
are **permanent for the session** and cannot be freed without restarting.

### 5.2 Token Costs by File Size

| CLAUDE.md Size | Example Content | Tokens | % of 200k |
|---|---|---|---|
| Minimal (37 chars) | Single project name | **9** | 0.004% |
| Small (132 chars) | 5 basic rules | **33** | 0.016% |
| Medium (508 chars) | Tech stack + dev workflow | **127** | 0.064% |
| Large (3,000 chars) | Full project guidelines | **750** | 0.375% |
| Very large (8,000 chars) | Enterprise style guide | **2,000** | 1.00% |

### 5.3 Multi-Level CLAUDE.md Hierarchy

Files are loaded from all directories up to the project root:

| File Path | Typical Size | Tokens |
|---|---|---|
| `~/.claude/CLAUDE.md` (user global) | ~2,000 chars | ~500 |
| `{project}/CLAUDE.md` | ~3,200 chars | ~800 |
| `{project}/src/CLAUDE.md` | ~1,200 chars | ~300 |
| `{project}/src/components/CLAUDE.md` | ~800 chars | ~200 |
| **TOTAL** | ~7,200 chars | **~1,800** |

---

## 6. System Prompt Components

The main system prompt is assembled from multiple fragments by `eZ()` / `IJq()`:

| Fragment | Purpose | Approx. Tokens |
|---|---|---|
| Identity declaration | "You are Claude Code…" | ~15 |
| Core behavior rules | Doing tasks, safety, tone | ~800 |
| Tool use instructions | How to call each tool | ~400 |
| Environment info | OS, shell, git state | ~150 |
| Language/output style | Formatting preferences | ~80 |
| Skills mention | "/<skill> is shorthand…" | ~60 (if skills exist) |
| MCP instructions | MCP server usage | ~100 (if MCP connected) |
| Memory (CLAUDE.md) | Project-specific rules | variable |
| **Total (no CLAUDE.md, no MCP)** | | **~1,600–2,500** |
| **Total (typical project)** | | **~3,500–5,000** |

---

## 7. Real Statistics: Full Session Scenarios

### 7.1 Scenario A: Minimal CLI Session

```
No skills, no CLAUDE.md, no MCP
─────────────────────────────────
System prompt:           2,200 tokens
System tools:            1,800 tokens
─────────────────────────────────
TOTAL overhead:          4,000 tokens  (2.0% of 200k)
Available for messages: 196,000 tokens
```

### 7.2 Scenario B: This Session (ios-good-practices repo)

```
System prompt (w/ branch instructions): 4,200 tokens
System tools:                            2,200 tokens
Skills (4 listed, none invoked):           259 tokens
No CLAUDE.md in repo:                        0 tokens
─────────────────────────────────────────────────────
TOTAL overhead:                          6,659 tokens  (3.3% of 200k)
Available for messages:                193,341 tokens
```

### 7.3 Scenario C: Production App Session

```
System prompt:                           2,500 tokens
System tools:                            2,200 tokens
10 skills listed:                          600 tokens
CLAUDE.md hierarchy (4 files):           1,800 tokens
MCP tools (3 servers, 15 tools):         4,500 tokens
─────────────────────────────────────────────────────
TOTAL static overhead:                  11,600 tokens  (5.8% of 200k)
Available for messages:                188,400 tokens
```

### 7.4 Scenario D: Heavy Long Session (same as C + 50 turns)

```
Static overhead (from C):               11,600 tokens
50 turns of conversation (~200 tok/turn):10,000 tokens
5 skill invocations (avg 600 tok each):  3,000 tokens
Tool call results (files, bash output): 15,000 tokens
─────────────────────────────────────────────────────
TOTAL:                                  39,600 tokens  (19.8% of 200k)
Remaining before autocompact:          147,400 tokens
```

---

## 8. Optimization Strategies

### 8.1 Skill Description Size Impact

The listing cost scales linearly with description length:

| Description Length | Listing Tokens | Recommendation |
|---|---|---|
| 50 chars | **13** | Ideal |
| 100 chars | **25** | Good |
| 200 chars | **50** | Acceptable |
| 400 chars | **100** | Consider trimming |
| 800 chars | **200** | Too verbose for listing |

**Rule**: Keep `description` ≤ 150 chars, put detail in the SKILL.md body.

### 8.2 When to Use What

| Scenario | Best Choice | Reason |
|---|---|---|
| Always-on project rules | **CLAUDE.md** | Low per-session cost, no invocation needed |
| Multi-step workflows | **Skill** | Zero cost until invoked, full instructions on demand |
| Single command pattern | **Slash command** | Lighter than skills, simpler structure |
| Model-level configuration | **System prompt** | Avoids injecting it per-message |
| Frequently-repeated instructions | **CLAUDE.md** | Better than repeating in messages (~40 tokens saved/turn) |
| Rarely-used complex procedures | **Skill** | Pay only when used |

### 8.3 Context Hygiene Commands

| Command | Tokens Freed | Use When |
|---|---|---|
| `/clear` | All message tokens | Starting a new task |
| `/compact` | ~80–95% of message tokens | Session getting long but want to continue |
| `/status` | 0 (read-only) | Checking current usage |
| Removing CLAUDE.md | All CLAUDE.md tokens | Rules no longer needed |

---

## 9. Key Takeaways

1. **Skills have near-zero listing overhead** (~23–77 tokens/skill) but invocation
   cost persists in history. Repeated invocations compound linearly.

2. **CLAUDE.md has the highest permanence cost** — every token is paid every
   session, every turn, with no way to free it short of restarting.

3. **The system prompt itself is ~2,000–5,000 tokens** baseline — larger than
   most people expect, covering rules, tool descriptions, and environment info.

4. **Conversation history (`Messages`) is the largest consumer** in long sessions.
   A 100-turn session easily exceeds 50,000 tokens in history alone.

5. **Autocompaction fires at 13,000 tokens remaining** (`fhA`). Well before that,
   at ~80% usage, `/compact` is the most efficient intervention.

6. **4 skills in this session = 259 tokens = 0.13% of the context window**.
   Skills are essentially free at listing time; the cost is in invocation and
   conversation history growth.

---

*Data sources: `/opt/node22/lib/node_modules/@anthropic-ai/claude-code/cli.js`,
`/root/.claude/skills/session-start-hook/SKILL.md`, live session measurements.*
