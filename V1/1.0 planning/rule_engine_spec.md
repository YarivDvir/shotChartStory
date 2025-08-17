# Rule Engine Specification – Shot Evolution Project

## 🧠 Core Philosophy
Transform raw shooting data into compelling narrative by detecting meaningful changes in player shooting patterns across seasons.

---

## 📏 Change Detection Thresholds

### Significant Change Triggers:
- **+/- 15%** change in shot attempts from any zone
- **+/- 10%** change in shooting percentage from any zone  
- **+/- 20%** change in total shot distance
- **New zone emergence**: 0% → 5%+ attempts
- **Zone abandonment**: 15%+ → <5% attempts

---

## 🎯 Core Rules (8 Primary Rules)

### Rule 1: Paint Dominance
**Trigger**: Paint attempts > 50% of total shots
**Templates**:
- `"{year}: Lived in the paint, bulldozing through defenders"`
- `"{year}: Old-school approach - most damage came near the rim"`
- `"{year}: Paint monster - {paint_pct}% of shots came from close range"`

**Highlight Zone**: Paint area (red highlight)

### Rule 2: Three-Point Surge  
**Trigger**: 3PT attempts increase by 20%+ from previous season
**Templates**:
- `"{year}: Started bombing from beyond the arc"`  
- `"{year}: Embraced the modern game - {three_pct}% from three"`
- `"{year}: Range explosion - launched {three_attempts} threes"`

**Highlight Zone**: All three-point zones (blue highlight)

### Rule 3: Corner Specialist
**Trigger**: Corner 3s > 40% of all three-point attempts  
**Templates**:
- `"{year}: Found his money spots in the corners"`
- `"{year}: Corner assassin - {corner_pct}% of threes from the corners"`
- `"{year}: Mastered the shortest three-point shot"`

**Highlight Zone**: Corner three areas (blue glow)

### Rule 4: Mid-Range Fadeaway
**Trigger**: Mid-range attempts decrease by 25%+ 
**Templates**:
- `"{year}: Abandoned the mid-range game"`
- `"{year}: Modern evolution - fewer contested twos"`
- `"{year}: Analytics-driven approach - mid-range down {mid_change}%"`

**Highlight Zone**: Mid-range area (fade out animation)

### Rule 5: Pull-Up Revolution
**Trigger**: Pull-up attempts > 30% of total shots (if data available)
**Templates**:
- `"{year}: Became a pull-up threat from anywhere"`
- `"{year}: Created his own shot off the dribble"`
- `"{year}: Pull-up game reached new levels"`

**Highlight Zone**: Multiple zones (gradient highlight)

### Rule 6: Efficiency Spike
**Trigger**: Overall FG% improves by 5%+ with similar shot distribution
**Templates**:
- `"{year}: Same spots, better results - efficiency jumped"`
- `"{year}: Shot selection maturity paid off"`
- `"{year}: Peak shooting performance at {fg_pct}%"`

**Highlight Zone**: All active zones (green glow)

### Rule 7: Volume Explosion
**Trigger**: Total shot attempts increase by 25%+
**Templates**:
- `"{year}: Took on a bigger offensive load"`
- `"{year}: Green light season - {attempts} shots per game"`
- `"{year}: Became the primary offensive weapon"`

**Highlight Zone**: Entire court (intensity increase)

### Rule 8: Range Extension
**Trigger**: Average shot distance increases by 3+ feet
**Templates**:
- `"{year}: Extended his range significantly"`
- `"{year}: Started pulling up from way downtown"`
- `"{year}: Range went from {old_distance} to {new_distance} feet"`

**Highlight Zone**: Extended three-point area (expanding circle animation)

---

## 🔄 Rule Processing Logic

### Priority System:
1. **Career-defining changes** (Rule 2, 4, 8) - highest priority
2. **Style specialization** (Rule 3, 5) - medium priority  
3. **Volume/efficiency** (Rule 6, 7) - lower priority
4. **Basic dominance** (Rule 1) - baseline priority

### Conflict Resolution:
- **Maximum 1 rule per season** in narrative
- **Most significant change wins** (highest % change)
- **Career arc context** - early career vs prime vs late career

### Season Grouping:
- **Consecutive seasons** with same rule → combine into multi-year statement
- Example: `"2016-2018: Three-year evolution into a corner specialist"`

---

## 📚 Narrative Templates

### Template Variables:
```javascript
{
  year: "2020-21",
  paint_pct: "35",
  three_pct: "42", 
  corner_pct: "38",
  mid_change: "-15",
  fg_pct: "47.3",
  attempts: "18.2",
  old_distance: "12.1",
  new_distance: "16.8",
  team: "Lakers"
}
```

### Dynamic Context:
- **Early Career** (Years 1-4): Focus on development, learning
- **Prime** (Years 5-10): Peak performance, mastery
- **Late Career** (Years 11+): Adaptation, wisdom, role changes

### Tone Variations:
```javascript
// Aggressive/Explosive
"Started bombing from beyond the arc"
"Unleashed from three-point range"

// Technical/Analytical  
"Embraced modern shot distribution"
"Analytics-driven approach"

// Storytelling/Dramatic
"Found his money spots in the corners"
"Range explosion changed everything"
```

---

## 🏗️ Implementation Structure

### Rule Class:
```python
class ShootingRule:
    def __init__(self, name, trigger_func, templates, highlight_zone):
        self.name = name
        self.trigger_func = trigger_func
        self.templates = templates
        self.highlight_zone = highlight_zone
    
    def check_trigger(self, current_season, previous_season):
        return self.trigger_func(current_season, previous_season)
    
    def generate_text(self, season_data, template_vars):
        template = random.choice(self.templates)
        return template.format(**template_vars)
```

### Rule Engine:
```python
class RuleEngine:
    def __init__(self):
        self.rules = [PaintDominance(), ThreePointSurge(), ...]
    
    def process_career(self, player_seasons):
        narrative = []
        for season in player_seasons:
            triggered_rules = self.check_all_rules(season)
            if triggered_rules:
                best_rule = self.prioritize_rules(triggered_rules)
                narrative.append(best_rule.generate_narrative(season))
        return self.create_chapters(narrative)
```

---

## 📊 Data Requirements

### Minimum Data Points per Season:
```javascript
{
  "paint_shots": { "made": 120, "attempted": 250 },
  "mid_range_shots": { "made": 80, "attempted": 180 },
  "three_point_shots": { 
    "made": 140, "attempted": 380,
    "corner": { "made": 45, "attempted": 95 },
    "above_break": { "made": 95, "attempted": 285 }
  },
  "total_shots": { "made": 340, "attempted": 810 },
  "avg_shot_distance": 14.2
}
```

### Fallback Handling:
- **Missing corner 3 data**: Use general three-point rules
- **No shot distance**: Skip range-based rules
- **Limited seasons**: Focus on available data trends

---

## 🎭 Chapter Generation

### Career Phases:
```python
def determine_career_phase(season_number, total_seasons):
    if season_number <= 4:
        return "early_career"
    elif season_number <= total_seasons - 3:
        return "prime"
    else:
        return "late_career"
```

### Chapter Templates:
```javascript
{
  "early_career": {
    "title": "Finding His Range",
    "summary": "Early development and shot selection learning"
  },
  "prime": {
    "title": "Peak Performance", 
    "summary": "Mastery and offensive dominance"
  },
  "late_career": {
    "title": "Veteran Wisdom",
    "summary": "Adaptation and role evolution"
  }
}
```

---

## 🧪 Rule Validation

### Test Cases:
1. **Shaq**: Paint dominance throughout career
2. **Steph Curry**: Three-point revolution, range extension
3. **LeBron**: Evolution from paint to perimeter
4. **Dirk**: Mid-range mastery to three-point adaptation
5. **Duncan**: Consistent paint presence

### Success Criteria:
- ✅ **Logical narrative flow** across seasons
- ✅ **No contradictory statements** in consecutive years  
- ✅ **Meaningful insights** that match basketball knowledge
- ✅ **Variety in language** - not repetitive
- ✅ **Appropriate highlight zones** match narrative

---

**Core Principle**: Each rule should tell a meaningful basketball story, not just report statistics.
