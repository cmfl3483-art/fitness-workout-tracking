# fitness-workout-tracking

Track gym workouts and body composition in a local SQLite database. Designed for natural language parsing of Chinese workout descriptions, with query/analysis tools and progression tracking.

## Features

- **Natural Language Parsing** — Parse Chinese workout descriptions like `杠铃卧推4*10*60kg`
- **Rich Format Support** — Handle complex entries with compound weights, back-off sets, nicknames
- **Progression Tracking** — Query weight progression, monthly volume, body part distribution
- **Body Composition** — Track weight, body fat %, muscle mass over time
- **Calendar Import** — Extract workouts from iCalendar/DOCX exports

## Quick Start

```bash
# Create database
python3 create_db.py

# Log a workout
python3 save_workout.py "杠铃卧推 4*10*60kg 杠铃划船 4*10*50kg"

# Query progression
python3 query_tool.py progression 杠铃卧推

# Summary
python3 query_tool.py summary
```

## Structure

```
├── SKILL.md              # Full documentation and reference
├── references/
│   ├── equipment-context-analysis.md   # Smith vs free bar comparison
│   ├── parser-patterns.md              # Regex patterns and parsing guide
│   └── leg-workout-patterns.md         # Example leg day patterns
└── README.md
```

## Database Schema

Three tables: `workouts`, `exercises`, `bodystats` — all in `gym_log.db`.

## Equipment Awareness

The system understands the difference between Smith machine and free barbell — a weight "drop" when switching from Smith to free bar is expected, not regression.

## Use Cases

- Log workouts in natural Chinese
- Track weight progression over time
- Monitor training frequency per body part
- Overlay body composition with training volume
- Import from calendar exports (iCalendar/DOCX)

## License

MIT
