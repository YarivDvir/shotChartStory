# Technical Architecture – Shot Evolution Project

## 🏗️ System Overview
**Philosophy**: Start lean with on-demand data fetching, scale smart when needed.  
**Core Pattern**: User selects player → Fetch from NBA API → Cache locally → Transform to narrative + visuals.

---

## 📊 Data Flow Architecture

```
User Input (Player Selection)
          ↓
    NBA API Gateway
          ↓
   Local Cache Check
    (SQLite/JSON)
          ↓
   Data Transformation
          ↓
   Rule Engine Processing
          ↓
   Frontend Visualization
   (Heatmap + Narrative)
```

---

## 🎯 On-Demand Data Strategy

### Phase 1: MVP (On-Demand Only)
- **No pre-built database** of all players
- **Real-time fetching** from NBA API per player request
- **Local caching** for recently viewed players (24-48h TTL)
- **Session storage** for current user journey

### Benefits:
- Fast MVP development
- Minimal storage requirements
- Always fresh data
- No need to maintain massive datasets

### Implementation:
```javascript
// Cache Strategy
const playerCache = {
  'lebron-james-2544': {
    data: {...},
    timestamp: 1704067200,
    ttl: 86400 // 24 hours
  }
}
```

---

## 🏛️ Backend Architecture

### FastAPI Structure
```
/backend
├── /api
│   ├── /routes
│   │   ├── players.py      # Player search & basic info
│   │   ├── shots.py        # Shot data fetching
│   │   └── narrative.py    # Rule engine processing
│   ├── /services
│   │   ├── nba_client.py   # NBA API integration
│   │   ├── cache_manager.py # Local caching logic
│   │   └── rule_engine.py  # Narrative generation
│   └── /models
│       ├── player.py       # Player data models
│       └── shot.py         # Shot data models
├── /cache              # SQLite/JSON cache storage
└── main.py
```

### Key Services:

#### NBA Client (`nba_client.py`)
```python
class NBAClient:
    async def get_shot_chart_detail(player_id, season):
        # Fetch from NBA Stats API
        # Handle rate limiting
        # Return standardized format
    
    async def get_player_career_stats(player_id):
        # Basic career information
```

#### Cache Manager (`cache_manager.py`)
```python
class CacheManager:
    def get_player_data(player_id):
        # Check cache validity
        # Return cached or None
    
    def store_player_data(player_id, data):
        # Store with TTL
        # Cleanup old entries
```

---

## 🎨 Frontend Architecture

### React + TypeScript Structure
```
/frontend/src
├── /components
│   ├── /common
│   │   ├── PlayerSearch.tsx
│   │   └── LoadingSpinner.tsx
│   ├── /player
│   │   ├── PlayerOverview.tsx
│   │   └── PlayerHeader.tsx
│   ├── /timeline
│   │   ├── Timeline.tsx
│   │   ├── HeatmapContainer.tsx
│   │   ├── SeasonSlider.tsx
│   │   └── PlayButton.tsx
│   ├── /narrative
│   │   ├── NarrativeBox.tsx
│   │   └── ChapterView.tsx
│   └── /visualization
│       ├── ShotHeatmap.tsx      # D3.js integration
│       ├── CourtSVG.tsx         # Basketball court
│       └── AnimationEngine.tsx  # Season transitions
├── /hooks
│   ├── usePlayerData.ts         # Data fetching
│   ├── useTimeline.ts           # Timeline state
│   └── useNarrative.ts          # Narrative processing
├── /services
│   ├── api.ts                   # Backend communication
│   └── cache.ts                 # Browser caching
└── /types
    ├── player.ts
    └── shot.ts
```

### State Management Strategy
- **React Query** for server state & caching
- **Zustand** for client state (timeline, UI state)
- **Local Storage** for user preferences

---

## 🔄 Data Processing Pipeline

### 1. Raw NBA Data → Standardized Format
```javascript
// NBA API Response (complex)
{
  "shotChartDetail": [...],
  "leagueAverages": [...],
  "playerInfo": {...}
}

// Transformed Format (clean)
{
  "player_id": "2544",
  "seasons": {
    "2020-21": {
      "shots": [
        {
          "x": 25, "y": 90,
          "made": true,
          "distance": 23,
          "zone": "corner_3"
        }
      ],
      "summary": {
        "paint_attempts": 120,
        "mid_range_attempts": 80,
        "three_pt_attempts": 200
      }
    }
  }
}
```

### 2. Rule Engine Processing
```javascript
// Input: Season data
// Output: Narrative triggers
{
  "2020-21": {
    "triggers": [
      {
        "rule": "three_point_surge",
        "text": "Started bombing from the corners",
        "highlight_zone": "corner_3"
      }
    ]
  }
}
```

---

## 🚀 Performance Considerations

### Caching Strategy
1. **Browser Cache**: Session data, UI preferences
2. **Backend Cache**: Player shot data (SQLite)
3. **CDN Cache**: Static assets, player images

### Optimization
- **Lazy loading** of season data
- **Progressive enhancement** of visualizations
- **Debounced API calls** on player search
- **Compressed JSON** for large shot datasets

### Scalability Plan
```
Phase 1: On-demand (MVP)
    ↓
Phase 2: Popular players pre-cached
    ↓
Phase 3: Full database + analytics
```

---

## 🔌 External Integrations

### NBA Stats API
- **Rate Limiting**: 60 requests/minute
- **Endpoints Used**:
  - `shotchartdetail` - Shot locations
  - `playercareerstats` - Career summary
  - `commonplayerinfo` - Basic info
- **Error Handling**: Graceful fallbacks, retry logic

### Future Integrations
- **Player Images**: Official NBA media
- **Social Sharing**: Twitter, Instagram APIs
- **Analytics**: Google Analytics for usage tracking

---

## 🛡️ Security & Reliability

### API Security
- **Rate limiting** on our API
- **Input validation** for player searches
- **CORS** configuration for frontend

### Error Handling
- **Graceful degradation** if NBA API is down
- **Cached fallbacks** for popular players
- **User-friendly error messages**

### Monitoring
- **API response times**
- **Cache hit rates**
- **User journey completion rates**

---

## 📦 Deployment Strategy

### Development
```
Frontend: Vite dev server (localhost:3000)
Backend: FastAPI dev server (localhost:8000)
Cache: Local SQLite file
```

### Production
```
Frontend: Vercel/Netlify
Backend: Railway/Render
Cache: PostgreSQL or managed SQLite
CDN: Cloudflare
```

---

## 🔄 Migration Path (Future Scaling)

### When to Scale:
- **1000+ unique players** requested
- **High repeat traffic** on same players
- **Performance issues** with on-demand fetching

### Scale Strategy:
1. **Pre-cache top 100 players**
2. **Daily batch jobs** for popular players
3. **Analytics-driven** caching decisions
4. **Database migration** tools ready

---

**Key Principle**: Build for today's needs, architect for tomorrow's scale.
