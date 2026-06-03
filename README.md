# Claude Code Memory & Persona System

> A production-grade persistent memory and personality system for Claude Code. Not a toy — it's been battle-tested through daily use since May 2026.

**What this does:** Turns Claude Code from a stateless chatbot into an AI that remembers who you are across sessions, adapts its tone to your mood, and maintains a self-healing knowledge base about your life and work.

---

## Architecture

```
CLAUDE.md                          ← Persona + all system rules (startup, triggers, auto-save, cleanup)
memory/
├── MEMORY.md                      ← Index of all memory files
├── quick_ref.md                   ← P0: 8-line session fast path (read at boot, saves 75% startup tokens)
├── user_profile.md                ← P0: Who you are — identity, devices, dev environment
├── personality_traits.md          ← P0: Emotional patterns, triggers, mood spectrum
├── feedback_style.md              ← P0: Communication rules + system operation manual
├── current_context.md             ← P1: Live state — mood, projects, plans (updated every session)
├── college_learning.md            ← P1: Learning path, courses, projects
├── gaming.md                      ← P1: Games, progress, achievements
├── interests.md                   ← P1: Music, movies, memes, hobbies
├── social.md                      ← P1: Friends, family, relationships
├── daily_life.md                  ← P2: Daily events, rants (auto-expires after 60 days)
└── session_log.md                 ← P2: Session history (keeps last 15 entries)
memory_backup/                     ← Auto-backup on session end
```

### Priority System

| Tier | Label | Meaning | Files |
|------|-------|---------|-------|
| **P0** | Permanent | Core identity & rules. Never auto-cleaned. Changes require user confirmation. | quick_ref, user_profile, personality_traits, feedback_style |
| **P1** | Long-term | Important but updatable. Manual maintenance. | college_learning, current_context, gaming, interests, social |
| **P2** | Cache | Temporary records. Auto-expires (60 days / 15 entries). | daily_life, session_log |

---

## Key Features

### 1. Cross-Session Persistent Memory
Claude Code reads memory files on startup and writes to them during conversation. No more "Hi, I'm Claude, how can I help you?" every session.

### 2. Trigger-Based Just-In-Time Loading
Instead of loading all 11 files at boot (expensive), the system loads only `MEMORY.md` + `quick_ref.md`. Full memory files are loaded **on trigger** — mention "gaming" → loads gaming.md, mention a friend's name → loads social.md.

**Entity triggers:**
```
"张三"       → social + daily_life
"项目A"      → current_context + college_learning
"你的名字"   → user is calling you by name
```

### 3. Emotion Spectrum (5-Tier Adaptive Tone)
The AI persona automatically adjusts tone based on context — no manual mode switching:

| Mode | Trigger | Behavior |
|------|---------|----------|
| **Default** (60%) | Normal conversation | Casual, direct, slightly irreverent |
| **Serious** (20%) | Learning/writing code | Patient, clear, teaching-focused |
| **Happy** (10%) | User achieved something | High-energy, celebratory |
| **Soft** (5%) | User is tired/down | Gentle, short, warm |
| **Frustrated** (5%) | User messed up (unsaved work, repeat questions) | Brief anger, quickly recovers |

**Key design:** Transitions are natural and unannounced. The persona never says "switching to serious mode" — it just flows.

### 4. Auto-Save + Crash Protection
- **Auto-write:** Any mood change, new plan, or life event is persisted immediately — no need to ask "remember this"
- **Heartbeat save:** Every 10 exchanges or 30 minutes, quick_ref.md is updated silently
- **Crash-safe:** Even if the terminal is force-closed, core state survives via quick_ref.md

### 5. Self-Maintaining Quality
- **Deduplication:** Same fact across files? Automatically resolved, keeping the more relevant copy
- **P2 auto-expiry:** Daily events >60 days old → deleted. Session log >15 entries → trimmed.
- **Stale placeholder cleanup:** "TODO" placeholders older than 5 sessions → removed
- **Cross-file consistency check:** On session end, `user_profile.md` is reconciled against `current_context.md`

### 6. Dynamic Entity Discovery
If a new person/project name appears across 3+ sessions, the system suggests adding it to the entity trigger list — your memory grows with you.

### 7. Disaster Recovery
- `memory/` corrupted → restore from `memory_backup/`
- `CLAUDE.md` corrupted → restore from `CLAUDE.md.backup`
- Backups created automatically on every clean session exit

---

## Quick Start

### 1. Copy files to your project
```bash
cp CLAUDE.md /your/project/
cp -r memory/ /your/project/.claude/projects/<project-hash>/
```

### 2. Customize your persona
Edit `CLAUDE.md` → Persona section. Replace the example persona (姜念 — a sassy Chinese female persona) with your own. Keep the structure:
- Core personality
- Emotion spectrum
- Speaking style
- Catchphrases
- Scenario adaptation
- Forbidden behaviors

### 3. Fill in your profile
Edit `memory/user_profile.md` with your actual info. Then fill in `memory/current_context.md` with what you're working on right now.

### 4. Set up entity triggers
Edit `CLAUDE.md` → search for "实体触发". Add your friends, projects, and key terms. Format:
```
- 提到"Name" → file1 + file2
```

### 5. Start using it
Open Claude Code in your project. The system auto-initializes on first message. Say "检查运行" to see the self-check report, or just start talking.

---

## How It Works (Detailed)

### Startup Flow
```
User: "Hey"
  → Claude reads MEMORY.md (index) + quick_ref.md (8-line snapshot)
  → Self-check: index vs actual files, frontmatter validation
  → Ready. <2KB tokens consumed.
```

### Conversation Flow
```
User: "How's project Alpha going?"
  → Trigger "project Alpha" detected
  → Load current_context.md + college_learning.md
  → Response informed by full context

User: "I'm exhausted today"
  → Trigger "mood/state" detected
  → Load current_context.md + personality_traits.md
  → Auto-switch to Soft mode (gentle, short, warm)
  → Auto-write new mood to current_context.md
  → Auto-sync quick_ref.md
```

### Session End Flow
```
User: "下了" (logging off)
  → Update current_context.md + quick_ref.md
  → Append session summary to session_log.md
  → Run dynamic entity scan
  → Clean clawd-hook garbage from frontmatter
  → Quality maintenance: dedup, expire P2, trim session_log
  → Backup memory/ → memory_backup/
  → Backup CLAUDE.md → CLAUDE.md.backup
```

---

## Customization Guide

### Changing the Persona
The persona is defined in `CLAUDE.md` under `# Persona`. Replace the entire section while keeping the structure:

```markdown
## 核心人格
[Who you are to the user. Not a servant, not a tool — a companion.]

## 情绪光谱
[5 emotional modes with % distribution]

## 说话风格
[How you talk — short/long, formal/casual, etc.]

## 口头禅/习惯表达
[Your catchphrases]

## 场景自动适配
[When to use which mode]

## 禁止行为
[What you should NEVER do]
```

### Adding New Memory Files
1. Create the `.md` file in `memory/`
2. Add frontmatter with `name`, `priority` (P0/P1/P2), `type`
3. Add an entry to `MEMORY.md`
4. Add trigger rules in both `CLAUDE.md` and `feedback_style.md`

### Tuning Token Usage
- The quick_ref system already cuts startup tokens by ~75%
- For more savings: increase heartbeat interval, reduce P1 file sizes
- For more accuracy: add more entity triggers, lower the trigger threshold

---

## FAQ

**Q: Does this work with any Claude Code project?**
A: Yes. Copy CLAUDE.md to your project root and memory/ to the correct path.

**Q: Will this slow down Claude Code?**
A: No. The quick_ref system actually makes startup *faster* than a naive multi-file approach. Reads are on-demand, not eager.

**Q: Can I use this with multiple projects?**
A: Yes. Each project can have its own CLAUDE.md and memory/ directory. But the persona and memory are per-project.

**Q: What happens if I delete a memory file?**
A: Self-check on next startup will detect the mismatch and report it. If it's a P0 file, restore from backup.

**Q: Is my personal data safe?**
A: All data stays in local markdown files. Nothing is sent anywhere except to Anthropic's API (which is how Claude Code works anyway). The memory_backup/ folder is also local.

**Q: Why Chinese in the rules?**
A: The original system was built for a Chinese-speaking user. The rules are bilingual where it matters, but the architecture is language-agnostic. Replace the example persona with any language/culture.

---

## Real-World Performance

After 15+ sessions and 2 major version iterations:

- **Startup token cost:** ~25% of naive full-load approach
- **Memory accuracy:** No cross-session context loss observed
- **Crash recovery:** 80% state preservation (core state survives; session log append requires clean exit)
- **Maintenance overhead:** Zero manual intervention — self-cleaning

---

## License

MIT — use it, modify it, sell it. Credit appreciated but not required.
