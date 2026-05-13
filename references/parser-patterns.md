# Workout Parser Reference

## Chinese Exercise Regex Patterns

### Primary pattern (findall — handles space-separated input)
```python
pattern = r'([\u4e00-\u9fff\w\-]+)\s*(\d+)[*×xX](\d+)[*×xX](\d+\.?\d*)\s*(kg|lb|kG|LB)?'
```

This catches: `杠铃卧推4*10*60kg`, `杠铃卧推 4×10×60kg`, `杠铃卧推 4*10*60kg`

### Chinese format (fallback)
```python
pattern = r'([\u4e00-\u9fff\w\-]+?)\s*(\d+)组[，,\s]*(\d+)(?:次|个)?[，,\s]*(\d+\.?\d*)\s*(kg|lb)?'
```

Catches: `杠铃卧推4组，10次，60kg`, `杠铃卧推 4组 10次 60kg`

### Exercise name embedded weight (for cleanup)
```python
re.search(r'(\d+\.?\d*)\s*(kg)', exercise_name)
```

Used when weight_kg is NULL but the exercise_name contains e.g. "自由杠铃卧推 胸大肌 50kg"

## Body Data Patterns

```python
# Weight
re.search(r'体重[约]?(\d+\.?\d*)\s*kg', text)
re.search(r'(\d+\.?\d*)\s*kg', text)  # fallback

# Body fat
re.search(r'体脂[约率]?(\d+\.?\d*)\s*%', text)
re.search(r'(\d+\.?\d*)\s*%', text)  # fallback

# Muscle mass
re.search(r'肌肉[量约]?(\d+\.?\d*)\s*kg', text)
```

## iCalendar/DOCX Extraction

```python
# Extract VEVENT blocks
re.findall(r'BEGIN:VEVENT(.*?)END:VEVENT', text, re.DOTALL)

# Extract SUMMARY (avoiding other VCALENDAR fields)
field_pattern = r'(SERVICEVERIFIED|SERVICETYPE|DTEND|DTSTART|SUMMARY|CLASS|...)'
summary_m = re.search(r'SUMMARY:(.*?)(?=' + field_pattern + r'|$)', block)

# Extract DESCRIPTION
desc_m = re.search(r'DESCRIPTION:(.*?)(?=' + field_pattern + r'|$)', block)
desc = desc.replace('\\n', '\n')  # unescape line breaks

# Filter events
if not ('练' in summary or '健身' in summary):
    continue
```

## Key SQL Queries

### Weight progression (max per session)
```sql
SELECT w.date, MAX(e.weight_kg) as max_weight, e.sets, e.reps
FROM exercises e
JOIN workouts w ON e.workout_id = w.id
WHERE e.exercise_name LIKE '%杠铃卧推%' AND e.weight_kg IS NOT NULL
GROUP BY w.id
ORDER BY w.date;
```

### Top exercises by frequency
```sql
SELECT exercise_name, COUNT(*) as cnt
FROM exercises
GROUP BY exercise_name
ORDER BY cnt DESC
LIMIT 10;
```

### Monthly workout count
```sql
SELECT substr(date,1,7) as month, COUNT(*) as cnt
FROM workouts
GROUP BY month
ORDER BY month;
```

### Body part distribution
```sql
SELECT
    CASE
        WHEN focus LIKE '%胸%' AND focus LIKE '%肱三头%' THEN 'Chest+Tris'
        WHEN focus LIKE '%背%' AND focus LIKE '%肱二头%' THEN 'Back+Bis'
        WHEN focus LIKE '%胸%' THEN 'Chest'
        WHEN focus LIKE '%背%' THEN 'Back'
        WHEN focus LIKE '%腿%' THEN 'Legs'
        WHEN focus LIKE '%腹%' THEN 'Abs'
        WHEN focus LIKE '%肩%' THEN 'Shoulders'
        ELSE 'Other'
    END as part,
    COUNT(*) as cnt
FROM workouts
GROUP BY part
ORDER BY cnt DESC;
```

### Exercise detail for a specific workout
```sql
SELECT e.exercise_name, e.sets, e.reps, e.weight_value, e.weight_unit
FROM exercises e
JOIN workouts w ON e.workout_id = w.id
WHERE w.date = '2026-05-11'
ORDER BY e.sort_order;
```

### Body stats trend
```sql
SELECT date, weight_kg, bodyfat_pct, muscle_mass
FROM bodystats
ORDER BY date;
```

### Recent workouts with exercise details
```sql
SELECT w.date, w.focus,
       GROUP_CONCAT(e.exercise_name || ' ' || e.sets||'×'||e.reps, ', ') as detail
FROM workouts w
LEFT JOIN exercises e ON e.workout_id = w.id
GROUP BY w.id
ORDER BY w.date DESC
LIMIT 10;
```

## Focus Detection Keywords

```python
chest:     ['胸', '卧推', '夹胸', '推举', '臂屈伸']
back:      ['背', '划船', '引体向上', '高位下拉', '坐姿划船']
           # 注意: '下拉' alone can be false positive (龙门架绳索下拉 = triceps)
           # Only trigger '下拉' if '绳索下拉' and '龙门架' NOT in text
legs:      ['腿', '深蹲', '硬拉', '倒蹬', '髋']
abs:       ['腹', '卷腹', '抬腿', '转体', '举腿']
shoulders: ['肩', '推举', '飞鸟', '面拉']
biceps:    ['二头', '弯举']
triceps:   ['三头', '下压', '臂屈伸']
arms:      ['手臂']
```

## Data Validation

- Upper body weight should be < 200kg. Set NULL on outliers > 200kg.
- Leg exercises (深蹲/硬拉/倒蹬) may have higher weight but still < 400kg. Set NULL on > 400kg.
- Clean known garbage: '成绩', '容量', '总容量', '笔记', '亮点', '建议', plus exercise_name from filtering
- Strip zero-width chars: `\\u200b`, `\\xa0`
- Strip numbered prefixes: `^\\d+[\\.\\、\\s)]*\\s*`

## User's Elaborate Log Format (Rich Notation)

The user records workouts with a specific annotated style:

```
N. 动作名 目标肌肉 重量方案 总容量 [昵称] 备注文字
```

### Full example
```
1. 杠铃卧推 胸大肌整体 60kg / 50kg 4x6 / 1x8 1840 kg [昵称示例] 主炮连续轰炸，高压水位持平。
2. 哑铃上斜推举 上胸/核心 44kg (总) 3x10 / 1x9 1716 kg [昵称示例2] 22kg双持硬磕，上胸厚度质变。
3. 蝴蝶机夹胸 胸肌中缝 66kg 4组 x 8次 2112 kg [昵称示例3] 突破预设，66kg极压绞杀中缝！
4. 自重双杠臂屈伸 下胸/三头 约 72kg 4组 x 10次 2904 kg [昵称示例4] 3吨级载荷，榨干推力系统残余。
5. 绳索下压 三头肌外侧 15.9kg 4组 x 12次 763.2 kg [昵称示例5] 15.9kg清空燃料，完美闭环。
```

### How to parse this format

This format is too complex for regex auto-parsing. Use **manual SQL insertion** with the following mapping:

| Element | Database column | Example |
|---------|----------------|---------|
| Movement name | `exercise_name` | "自由杠铃卧推" |
| Target muscle | Focus detection | "练胸+肱三头" |
| Main weight/scheme | `weight_kg`, `sets`, `reps` | 60, 4, 6 |
| Back-off weight/scheme | Separate entry with `(退阶组)` suffix | 50, 1, 8 |
| Total volume | Validate vs calculation, display in response | 1840kg |
| Nickname | `note` column on exercise | "[示例昵称]" |
| Full narrative | `note` column or workout-level note | "主炮连续轰炸..." |

### Back-off set naming convention
- Main sets: original exercise name
- Back-off/drop sets: `{name}(退阶组)` — e.g. "自由杠铃卧推(退阶组)"
- Supplemental sets: `{name}(补)` — e.g. "哑铃上斜推举(补)"

### Response presentation format
When presenting this data back to the user, use a table format:

```
| # | 动作 | 方案 | 容量 |
|---|:---|:---:|---:|
| 🔥 | **自由杠铃卧推** | 4×6@60kg + 1×8@50kg退阶 | 1840kg |
| 🔥 | **哑铃上斜推举** | 3×10@44kg总 + 1×9补 | 1716kg |
| 💥 | **蝴蝶机夹胸** | 4×8@66kg | 2112kg |
| 💪 | **自重双杠臂屈伸** | 4x10@72kg | 2904kg |
| ✅ | **绳索下压** | 4×12@15.9kg | 763kg |

**总容量: 9,335kg ≈ 9.3吨**
```

Always include:
- Emoji indicator per exercise
- Total session volume prominently displayed
- Compare against previous similar session if data exists
