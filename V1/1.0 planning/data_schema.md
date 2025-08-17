# Data Schema & API Integration – Shot Evolution Project

## 🎯 Schema Philosophy
Design for on-demand fetching with intelligent caching. Start simple, scale smart.

---

## 📊 NBA API Integration

### Primary Endpoints:

#### 1. Shot Chart Detail
```
Endpoint: shotchartdetail
URL: https://stats.nba.com/stats/shotchartdetail
Params:
  - PlayerID: "2544"
  - Season: "2020-21" 
  - SeasonType: "Regular Season"
  - ContextMeasure: "FGA"
```

#### 2. Player Career Stats
```
Endpoint: playercareerstats  
URL: https://stats.nba.com/stats/playercareerstats
Params:
  - PlayerID: "2544"
  - PerMode: "PerGame"
```

#### 3. Common Player Info
```
Endpoint: commonplayerinfo
URL: https://stats.nba.com/stats/commonplayerinfo
Params:
  - PlayerID: "2544"
```

---

## 🗃️ Local Cache Schema (SQLite)

### Tables Structure:

#### players
```sql
CREATE TABLE players (
    id INTEGER PRIMARY KEY,
    nba_player_id TEXT UNIQUE NOT NULL,
    full_name TEXT NOT NULL,
    first_name TEXT,
    last_name TEXT,
    birthdate DATE,
    height TEXT,
    weight TEXT,
    position TEXT,
    jersey_number TEXT,
    team_abbreviation TEXT,
    team_name TEXT,
    years_experience INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### player_seasons
```sql
CREATE TABLE player_seasons (
    id INTEGER PRIMARY KEY,
    player_id INTEGER,
    season TEXT NOT NULL,  -- "2020-21"
    team_abbreviation TEXT,
    games_played INTEGER,
    minutes_per_game REAL,
    points_per_game REAL,
    field_goals_made REAL,
    field_goals_attempted REAL,
    field_goal_percentage REAL,
    three_point_made REAL,
    three_point_attempted REAL,
    three_point_percentage REAL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (player_id) REFERENCES players (id)
);
```

#### shot_data
```sql
CREATE TABLE shot_data (
    id INTEGER PRIMARY KEY,
    player_id INTEGER,
    season TEXT NOT NULL,
    shot_zone TEXT,  -- "paint", "mid_range", "corner_3", "above_break_3"
    shots_made INTEGER,
    shots_attempted INTEGER,
    shot_percentage REAL,
    avg_distance REAL,
    total_points INTEGER,
    raw_data TEXT,  -- JSON blob of original NBA API response
    processed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (player_id) REFERENCES players (id)
);
```

#### narrative_cache
```sql
CREATE TABLE narrative_cache (
    id INTEGER PRIMARY KEY,
    player_id INTEGER,
    season TEXT,
    rule_triggered TEXT,
    narrative_text TEXT,
    highlight_zone TEXT,
    template_vars TEXT,  -- JSON
    confidence_score REAL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (player_id) REFERENCES players (id)
);
```

#### cache_metadata
```sql
CREATE TABLE cache_metadata (
    id INTEGER PRIMARY KEY,
    player_id INTEGER,
    data_type TEXT,  -- "shots", "career", "info"
    last_fetched TIMESTAMP,
    expires_at TIMESTAMP,
    status TEXT,  -- "fresh", "stale", "error"
    error_message TEXT,
    FOREIGN KEY (player_id) REFERENCES players (id)
);
```

---

## 📋 Data Models (Python/TypeScript)

### Player Model
```python
from pydantic import BaseModel
from typing import List, Optional
from datetime import datetime

class Player(BaseModel):
    nba_player_id: str
    full_name: str
    first_name: Optional[str]
    last_name: Optional[str]
    birthdate: Optional[datetime]
    height: Optional[str]
    weight: Optional[str]
    position: Optional[str]
    jersey_number: Optional[str]
    team_abbreviation: Optional[str]
    team_name: Optional[str]
    years_experience: Optional[int]
```

### Shot Zone Data
```python
class ShotZoneData(BaseModel):
    zone: str  # "paint", "mid_range", "corner_3", "above_break_3"
    made: int
    attempted: int
    percentage: float
    points: int
    avg_distance: Optional[float]

class SeasonShotData(BaseModel):
    player_id: str
    season: str
    team: str
    zones: List[ShotZoneData]
    total_shots: ShotZoneData
    games_played: int
    minutes_per_game: float
```

### Processed Career Data
```python
class CareerData(BaseModel):
    player: Player
    seasons: List[SeasonShotData]
    career_summary: dict
    narrative_timeline: List[dict]
    chapters: dict
```

---

## 🔄 Data Transformation Pipeline

### Raw NBA API → Standardized Format

#### Input: NBA shotchartdetail response
```json
{
  "parameters": {...},
  "resultSets": [
    {
      "name": "Shot_Chart_Detail",
      "headers": ["GRID_TYPE", "GAME_ID", "GAME_EVENT_ID", "PLAYER_ID", "PLAYER_NAME", "TEAM_ID", "TEAM_NAME", "PERIOD", "MINUTES_REMAINING", "SECONDS_REMAINING", "EVENT_TYPE", "ACTION_TYPE", "SHOT_TYPE", "SHOT_ZONE_BASIC", "SHOT_ZONE_AREA", "SHOT_ZONE_RANGE", "SHOT_DISTANCE", "LOC_X", "LOC_Y", "SHOT_ATTEMPTED_FLAG", "SHOT_MADE_FLAG"],
      "rowSet": [
        ["Shot Chart Detail", 22100001, 1, 2544, "LeBron James", 1610612747, "Los Angeles Lakers", 1, 11, 47, "Made Shot", "Running Layup Shot", "2PT Field Goal", "Restricted Area", "Center(C)", "Less Than 8 ft.", 1, 0, 10, 1, 1],
        ...
      ]
    }
  ]
}
```

#### Output: Processed format
```json
{
  "player_id": "2544",
  "season": "2020-21",
  "team": "LAL",
  "raw_shots": [
    {
      "x": 0,
      "y": 10, 
      "made": true,
      "distance": 1,
      "zone": "paint",
      "shot_type": "layup",
      "period": 1,
      "game_id": "22100001"
    }
  ],
  "zone_summary": {
    "paint": {"made": 245, "attempted": 425, "percentage": 57.6, "points": 490},
    "mid_range": {"made": 95, "attempted": 225, "percentage": 42.2, "points": 190},
    "corner_3": {"made": 48, "attempted": 95, "percentage": 50.5, "points": 144},
    "above_break_3": {"made": 92, "attempted": 285, "percentage": 32.3, "points": 276}
  },
  "totals": {
    "made": 480,
    "attempted": 1030,
    "percentage": 46.6,
    "points": 1100,
    "avg_distance": 13.2
  }
}
```

### Zone Classification Logic
```python
def classify_shot_zone(x, y, distance, shot_zone_basic):
    """Convert NBA zones to our simplified zones"""
    if shot_zone_basic in ["Restricted Area", "In The Paint (Non-RA)"]:
        return "paint"
    elif distance >= 23.75 or (distance >= 22 and abs(x) > 220):  # Corner 3s
        if abs(x) > 220:  # Corner logic
            return "corner_3"
        else:
            return "above_break_3"
    else:
        return "mid_range"
```

---

## 💾 Caching Strategy

### Cache Levels:

#### 1. Browser Cache (Frontend)
```typescript
interface CacheEntry {
  data: any;
  timestamp: number;
  ttl: number;  // Time to live in milliseconds
}

class BrowserCache {
  set(key: string, data: any, ttl: number = 3600000) {
    const entry: CacheEntry = {
      data,
      timestamp: Date.now(),
      ttl
    };
    localStorage.setItem(key, JSON.stringify(entry));
  }
  
  get(key: string): any | null {
    const item = localStorage.getItem(key);
    if (!item) return null;
    
    const entry: CacheEntry = JSON.parse(item);
    if (Date.now() - entry.timestamp > entry.ttl) {
      localStorage.removeItem(key);
      return null;
    }
    return entry.data;
  }
}
```

#### 2. Backend Cache (SQLite)
```python
class CacheManager:
    def __init__(self, db_path: str):
        self.db_path = db_path
    
    async def get_player_shots(self, player_id: str, season: str):
        # Check if data exists and is fresh
        query = """
        SELECT * FROM shot_data sd
        JOIN cache_metadata cm ON sd.player_id = cm.player_id
        WHERE sd.player_id = ? AND sd.season = ? 
        AND cm.expires_at > datetime('now')
        """
        # Return cached data if fresh, None if stale
    
    async def store_player_shots(self, player_id: str, season: str, data: dict):
        # Store shot data + update cache metadata
        pass
```

### Cache TTL Strategy:
- **Player basic info**: 7 days (rarely changes)
- **Season shot data**: 24 hours (during season), 30 days (off-season)
- **Narrative data**: 12 hours (can be regenerated)
- **Browser cache**: 1 hour (for UI responsiveness)

---

## 🔌 API Response Handling

### Error Handling:
```python
from enum import Enum

class APIError(Enum):
    RATE_LIMITED = "rate_limited"
    PLAYER_NOT_FOUND = "player_not_found"
    SEASON_NOT_AVAILABLE = "season_not_available"
    NETWORK_ERROR = "network_error"
    INVALID_RESPONSE = "invalid_response"

class DataFetcher:
    async def fetch_with_retry(self, url: str, params: dict, max_retries: int = 3):
        for attempt in range(max_retries):
            try:
                response = await self.client.get(url, params=params)
                if response.status_code == 429:  # Rate limited
                    await asyncio.sleep(2 ** attempt)  # Exponential backoff
                    continue
                return response.json()
            except Exception as e:
                if attempt == max_retries - 1:
                    raise APIError.NETWORK_ERROR
                await asyncio.sleep(1)
```

### Data Validation:
```python
def validate_shot_data(raw_data: dict) -> bool:
    """Validate that NBA API response has required fields"""
    required_fields = ["resultSets"]
    if not all(field in raw_data for field in required_fields):
        return False
    
    if not raw_data["resultSets"]:
        return False
        
    shot_data = raw_data["resultSets"][0]
    return len(shot_data.get("rowSet", [])) > 0
```

---

## 📈 Performance Optimization

### Database Indexes:
```sql
-- Fast player lookups
CREATE INDEX idx_players_nba_id ON players(nba_player_id);

-- Fast season queries  
CREATE INDEX idx_shot_data_player_season ON shot_data(player_id, season);

-- Cache expiration queries
CREATE INDEX idx_cache_expiry ON cache_metadata(expires_at, player_id);

-- Narrative lookups
CREATE INDEX idx_narrative_player_season ON narrative_cache(player_id, season);
```

### Query Optimization:
```python
# Efficient bulk season loading
async def load_player_career(self, player_id: str):
    query = """
    SELECT 
        ps.season,
        ps.team_abbreviation,
        ps.games_played,
        sd.shot_zone,
        sd.shots_made,
        sd.shots_attempted,
        sd.shot_percentage
    FROM player_seasons ps
    LEFT JOIN shot_data sd ON ps.player_id = sd.player_id AND ps.season = sd.season
    WHERE ps.player_id = ?
    ORDER BY ps.season
    """
    # Single query loads all career data
```

---

## 🧪 Data Quality & Testing

### Test Data Sets:
```python
TEST_PLAYERS = {
    "2544": "LeBron James",    # Long career, evolution
    "201939": "Stephen Curry", # Three-point revolution  
    "1627759": "Jayson Tatum", # Modern player
    "708": "Shaquille O'Neal"  # Paint dominant
}

def test_data_transformation():
    # Test shot zone classification
    # Test percentage calculations
    # Test career phase detection
    pass
```

### Data Integrity Checks:
```python
def validate_season_data(season_data: SeasonShotData) -> List[str]:
    errors = []
    
    # Shot totals should add up
    zone_total = sum(zone.attempted for zone in season_data.zones)
    if zone_total != season_data.total_shots.attempted:
        errors.append(f"Shot totals don't match: {zone_total} vs {season_data.total_shots.attempted}")
    
    # Percentages should be realistic
    for zone in season_data.zones:
        if zone.percentage > 1.0 or zone.percentage < 0:
            errors.append(f"Invalid percentage for {zone.zone}: {zone.percentage}")
    
    return errors
```

---

**Key Principle**: Keep raw data, transform smartly, cache intelligently.
