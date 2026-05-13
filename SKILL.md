---
name: fitness-workout-tracking
description: >
  Track gym workouts and body composition data in a local SQLite database.
  Covers: database schema design (workouts/exercises/bodystats), natural
  language parsing of Chinese workout descriptions, iCalendar/docx extraction
  from calendar exports, query/analysis tool, and ongoing logging workflow.
trigger: user describes a completed gym session, asks about tracking progress,
  shows interest in logging workouts or body data, or shares exercise records
  from a calendar or wearable export.
---

# Fitness & Workout Tracking

Manage gym training records in a local SQLite database. Designed for users who send workout descriptions in natural Chinese (口头禅格式) and want structured querying, weight progression tracking, and body composition overlay.

## Schema

Three tables in `~/健身记录/gym_log.db`:

### `workouts`
| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER PK | Auto-increment |
| date | TEXT | YYYY-MM-DD |
| day_of_week | TEXT | 周一~周日 |
| time_slot | TEXT | 早上/上午/下午/晚上 |
| focus | TEXT | Auto-detected training focus |
| duration | TEXT | Session duration if available |
| note | TEXT | Free-text notes |
| source | TEXT | 'user' or 'import' |

### `exercises`
| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER PK | |
| workout_id | INTEGER FK → workouts.id | |
| exercise_name | TEXT | Parsed exercise name |
| sets | INTEGER | |
| reps | INTEGER | |
| weight_value | REAL | Original weight as entered |
| weight_unit | TEXT | 'kg' or 'lb' |
| weight_kg | REAL | Normalized to kg for analysis |
| rest_sec | INTEGER | Optional |
| sort_order | INTEGER | Order within workout |

### `bodystats`
| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER PK | |
| date | TEXT UNIQUE | |
| weight_kg | REAL | Body weight |
| bodyfat_pct | REAL | Body fat percentage |
| muscle_mass | REAL | Muscle mass |
| bmi | REAL | Calculated from weight/height² |

## Natural Language Parsing

The parser (`save_workout.py`) accepts Chinese workout descriptions in multiple formats:

### Supported formats (examples)
```
杠铃卧推4*10*60kg
杠铃卧推 4×10×60kg
杠铃卧推：4组，10次，60kg
杠铃卧推：4组×10次×60kg
杠铃卧推 60kg 4×10
杠铃卧推 4组 10次 50kg
```

### Parser strategy
1. Use `re.findall()` with pattern `([\\u4e00-\\u9fff\\w\\-]+)\\s*(\\d+)[*×xX](\\d+)[*×xX](\\d+\\.?\\d*)\\s*(kg|lb)?` — catches all `name*sets*reps*weight` patterns in one pass regardless of spacing.
2. Fallback: Chinese format `name\\s*(\\d+)组\\s*(\\d+)次\\s*(\\d+)kg`
3. Skip non-exercise tokens: '练', '练了', '训练', '今天', '做了' etc.
4. Skip exercise-looking words that contain '练' but no movement verb (推/拉/举/蹲/弯/卷/抬/转/夹/收/展).

### Handling the user's elaborate log format

The user often sends workout descriptions in a rich format with embedded annotations:

```text
1. 杠铃卧推 胸大肌整体 60kg / 50kg 4x6 / 1x8 1840 kg [昵称示例] 主炮连续轰炸
```

Key elements to parse:
- **Compound weight schemes**: `60kg / 50kg 4×6 / 1×8` = main work (4×6@60) + back-off (1×8@50)
- **Total volume**: `1840 kg` at end — provided by user, can cross-validate
- **Personal nicknames**: `[昵称示例]` — store in the `note` column of exercises table
- **Target muscle**: `胸大肌整体` — context for focus detection

**Storage convention for back-off/drop sets**:
- Main set entry: `自由杠铃卧推` with the primary set/reps/weight
- Back-off entry: `自由杠铃卧推(退阶组)` with the back-off set/reps/weight
- Supplemental entry: `哑铃上斜推举(补)` for extra sets after main volume
- Preserve the user's nickname in the exercise `note` column

**When the user provides total volume** (e.g. "1840 kg"), still calculate it independently for validation. If the numbers match, mention it; if they differ (due to rounding), note the minor discrepancy.

### Focus auto-detection
Heuristic based on keywords in input text. Critical: distinguish "下拉" in "高位下拉" (back) from "龙门架绳索下拉" (triceps) — the latter should not trigger "练背".

### Body data parsing
```
体重XXkg 体脂XX% -> weight_kg=XX.X, bodyfat_pct=XX.X
体重XX.Xkg 体脂XX.X% 肌肉XX.Xkg -> all three fields
```

## iCalendar / Docx Extraction

When extracting from calendar exports:

1. DOCX files are ZIP archives. Extract `word/document.xml`, then extract `<w:t>` tags.
2. Parse `BEGIN:VEVENT...END:VEVENT` blocks. Use regex to get SUMMARY and DESCRIPTION fields.
3. `DESCRIPTION:` may have `\\n` line breaks — replace with `\n`.
4. Filter events by keywords: '练', '健身'.
5. The description field may contain Chinese exercise descriptions that need further parsing.

## Domain Analysis & Interpretation

### Never call a weight drop "regression" without checking equipment first
This is the #1 trap. A user going from 60kg to 50kg is NOT necessarily weaker — they may have switched:
- **Smith machine** (guided bar path, less stabilizer demand) → **free barbell** (more core/shoulder stability required)
- **Barbell** → **Dumbbell** (each side must stabilize independently)
- **Different rep schemes** (5×5 at 60kg vs 4×10 at 50kg — total volume may be equal or higher)
- **Different tempo** (controlled negatives vs touch-and-go)

Always check the **full exercise name** in the database. If it includes qualifiers like "自由杠铃卧推", "史密斯杠铃卧推", "哑铃", or context in the name like "胸大肌 (整体厚度/核心稳定)", flag the difference before commenting on "regression".

### How to present weight progression comparisons
```diff
- BAD: "你掉回50kg了"
+ GOOD: "4月改成自由杠铃卧推后，50kg起步 → 3周就冲到了60kg×4×10，进步很快"
```

### Body composition + training overlay
When the user sends body stat data, compare against recent training volume:
- Body fat dropping + main lifts going up → successful recomp
- Body fat dropping + lifts stalling → possibly in a deficit, check recovery
- Weight stable + lifts progressing → muscle gain + fat loss offsetting

### Reading the "plateau" correctly
A flat weight line across months doesn't mean no progress — check:
- **Reps**: maybe they went from 4×6 to 4×10 at the same weight (that's progress)
- **Form**: user may have refined technique (paused reps, longer ROM) at same weight
- **Fatigue management**: fewer sets at same weight could mean higher intensity

## Known Pitfalls

### Parser errors
- **Cross-product bug**: Some descriptions list total volume (sets×reps×weight) as "总容量2000kg" or list the weight then total volume, causing weight_kg to become the total volume product. Fix: validate weight_kg < 200kg for upper body, < 400kg for legs. Set NULL on outliers.
- **Exercise name contamination**: Descriptions like "自由杠铃卧推 胸大肌 (整体厚度/核心稳定) 50kg" have weight embedded in the name. Extract via `re.search(r'(\d+\.?\d*)\s*(kg)', name)` during cleanup.
- **"成绩" "容量" "亮点" "建议" "笔记"** are note/section-header artifacts, not exercises. Filter them out in post-processing.
- **Zero-width characters** (`\u200b`) and non-breaking spaces (`\xa0`) can appear in calendar export text. Strip them.

### Regex pitfalls
- `(?:x|X|*)` causes `re.error: nothing to repeat` — `*` alone in alternation is invalid. Use `(?:[×xX]|\*)` instead.
- `^` anchor in line-by-line match fails for multi-exercise inputs without punctuation separators. Use `re.findall()` instead.

### `save_workout.py` parser doesn't support `--date` argument

The script's `main()` does `text = ' '.join(sys.argv[1:])` — no argparse. If you pass `--date 2026-05-08`, those tokens become part of the text string and the workout saves with **today's date**, not the intended date.

**Workaround:** Use raw SQL via Python to insert historical workouts:
```python
c.execute("INSERT INTO workouts (date, day_of_week, focus) VALUES (?, ?, ?)",
          ("2026-05-08", "周五", "练腿"))
```

**User's common format not parseable:**
```python
# What the user says:
"直腿硬拉 (RDL) 腘绳肌/后侧链 80kg 4组 × 10次 3,200 kg [先发制人]"

# What the parser expects:
"直腿硬拉 4*10*80"
```
Issues:
- Parentheses `(RDL)` in exercise name break `[\u4e00-\u9fff\w\-]+`
- Weight before sets: `80kg 4×10` vs expected `4×10×80`
- Target muscle `腘绳肌/后侧链` embedded in name string (no separator)
- Comma in `3,200` breaks number parsing
- Nickname `[先发制人]` is ignored by parser

**Solution:** For the user's rich format, always use direct Python/SQL insertion instead of `save_workout.py`. The `save_workout.py` parser is only reliable for the terse format (`杠铃卧推4*10*60kg`).

### Never skip "无详细记录" workouts in date-of-last queries

When a user asks "when was my last [body part] day", do NOT skip sessions that only have an entry in `workouts` (with `focus` matching) but no rows in `exercises`. Those "无详细记录" entries still count as training sessions that affect recovery and scheduling.

**Example of the bug:**
- Workouts: May 1 (练腿, detailed), May 8 (练腿, 无详细记录)
- User asks "when did I last do legs"
- BAD answer: "May 1 (8 days ago)" ← skipped the May 8 entry
- GOOD answer: "May 8 (5 days ago)" ← includes the session even without details

**Query pattern to use:**

```sql
-- Count only workouts with detail exercises
SELECT w.date, COUNT(e.id) as exercise_count
FROM workouts w
LEFT JOIN exercises e ON e.workout_id = w.id
WHERE w.focus LIKE '%腿%'
GROUP BY w.id
ORDER BY w.date DESC;
-- A row with exercise_count=0 still means they trained that body part
```

When presenting training history, still mention "May 8 (无详细记录)" and note the last DETAILED session separately if they want specific exercise data.

### Environment
- **matplotlib does not install on Termux aarch64** — ninja wheel build fails. For charts, use HTML + Chart.js (CDN-based, no Python deps).
- On first use, user may need `pip install` for Python packages. Test with small timeout first.

## Query Patterns (from `query_tool.py`)

| Command | Description |
|---------|-------------|
| `summary` | Total stats, body part distribution, top exercises |
| `monthly` | Monthly workout count bar chart (text) |
| `progression <exercise>` | Weight over time for an exercise (max kg per session) |
| `volume <bodypart>` | Monthly training frequency for a body part |
| `recent [N]` | Last N workout summaries |
| `search <keyword>` | Search workout focus/notes |
| `body` | Body composition history |

Key SQL patterns:
```sql
-- Weight progression (max weight per session)
SELECT w.date, MAX(e.weight_kg)
FROM exercises e JOIN workouts w ON e.workout_id = w.id
WHERE e.exercise_name LIKE '%杠铃卧推%' AND e.weight_kg IS NOT NULL
GROUP BY w.id ORDER BY w.date;

-- Body part distribution
SELECT CASE WHEN focus LIKE '%胸%' THEN 'chest' ... END as part, COUNT(*)
FROM workouts GROUP BY part;

-- Top exercises
SELECT exercise_name, COUNT(*) FROM exercises
GROUP BY exercise_name ORDER BY COUNT(*) DESC;
```

## Workflow

### User sends a workout log

1. First check if the format matches `save_workout.py` patterns (terse `name*sets*reps*weight`). If yes, use the script.
2. **If the format includes parentheses** `(RDL)`, **weight before sets** (`80kg 4×10`), **commas in numbers** (`3,200`), **nicknames** `[xxx]`, or **target muscle names** — the parser WILL fail. Use direct Python/SQL insertion instead.
3. For the rich format, parse manually:
   - Extract exercise name (Chinese chars + optional `(English)` suffix)
   - Extract weight, sets, reps from patterns like `80kg 4×10` or `100kg 4组 × 10次`
   - Strip commas from total volume numbers: `3,200` → `3200`
   - Extract nicknames `[xxx]` and store in exercises.note column
4. Auto-detect focus from keywords
5. Insert into database via raw SQL (see `references/leg-workout-patterns.md` for example patterns)
6. Respond with confirmation and quick insight:
   - Total volume (sum of sets×reps×weight per exercise)
   - Compare to previous similar session (same weights higher? same weight more reps?)
   - Highlight any weight increases (e.g. "内收 50→54kg +4kg!")
   - Mention nickname themes to show you read their notes

### User sends body stats
1. Parse weight/bodyfat/muscle from text
2. Insert/update `bodystats` table
3. Respond with trend analysis if multiple data points exist

### User asks a question
1. Route to appropriate query (\`summary\`, \`progression\`, \`volume\`, etc.)
2. Format response with clear numbers and emoji indicators

## Linked Files

- `~/健身记录/gym_log.db` — Main database (auto-created)
- `~/健身记录/save_workout.py` — Natural language → database parser
- `~/健身记录/query_tool.py` — Analysis and query CLI
- `~/健身记录/import_history.py` — Bulk import from calendar export DOCX
- `~/健身记录/create_db.py` — Schema creation script
