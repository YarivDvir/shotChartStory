# Component Architecture – Shot Evolution Project

## 🏗️ Component Philosophy
Build modular, reusable components that tell a story. Each component has a single responsibility in the narrative journey.

---

## 📱 Application Structure

### App Router Structure
```
/app
├── page.tsx                    # Landing page
├── player/[id]/page.tsx        # Player overview & timeline
├── player/[id]/chapters/page.tsx # Chapter-based view
└── layout.tsx                  # Root layout
```

### Component Hierarchy
```
App
├── LandingPage
│   ├── HeroSection
│   ├── PlayerSearch
│   └── FeaturedPlayers
├── PlayerPage
│   ├── PlayerHeader
│   ├── PlayerOverview
│   ├── Timeline
│   │   ├── SeasonSlider
│   │   ├── PlayButton
│   │   ├── HeatmapContainer
│   │   │   ├── CourtSVG
│   │   │   ├── ShotHeatmap
│   │   │   └── ZoneHighlight
│   │   └── NarrativeBox
│   └── SupportingCharts
│       ├── TrendChart
│       ├── DistanceChart
│       └── EfficiencyMap
└── ChapterView
    ├── ChapterNavigation
    ├── ChapterHeatmap
    └── ChapterNarrative
```

---

## 🎭 Core Components

### 1. Landing Page Components

#### HeroSection
```typescript
interface HeroSectionProps {
  onPlayerSelect: (playerId: string) => void;
}

const HeroSection: React.FC<HeroSectionProps> = ({ onPlayerSelect }) => {
  return (
    <section className="min-h-screen flex flex-col justify-center items-center bg-gradient-to-br from-blue-900 to-black">
      <div className="text-center space-y-8">
        <h1 className="text-6xl font-bold text-white">
          Shot Evolution
        </h1>
        <p className="text-xl text-gray-300 max-w-2xl">
          Discover the shooting journey of NBA legends through interactive data storytelling
        </p>
        <PlayerSearch onSelect={onPlayerSelect} />
      </div>
      <CourtAnimation /> {/* Subtle background animation */}
    </section>
  );
};
```

#### PlayerSearch  
```typescript
interface PlayerSearchProps {
  onSelect: (playerId: string) => void;
  placeholder?: string;
}

const PlayerSearch: React.FC<PlayerSearchProps> = ({ onSelect, placeholder = "Search NBA player..." }) => {
  const [query, setQuery] = useState("");
  const [suggestions, setSuggestions] = useState<Player[]>([]);
  const [isLoading, setIsLoading] = useState(false);

  const debouncedSearch = useCallback(
    debounce(async (searchQuery: string) => {
      if (searchQuery.length < 2) return;
      setIsLoading(true);
      try {
        const results = await searchPlayers(searchQuery);
        setSuggestions(results);
      } finally {
        setIsLoading(false);
      }
    }, 300),
    []
  );

  return (
    <div className="relative w-full max-w-md">
      <div className="relative">
        <SearchIcon className="absolute left-3 top-3 h-5 w-5 text-gray-400" />
        <input
          type="text"
          value={query}
          onChange={(e) => {
            setQuery(e.target.value);
            debouncedSearch(e.target.value);
          }}
          placeholder={placeholder}
          className="w-full pl-10 pr-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-blue-500 focus:border-transparent"
        />
      </div>
      
      {suggestions.length > 0 && (
        <SuggestionsList 
          suggestions={suggestions}
          onSelect={onSelect}
        />
      )}
    </div>
  );
};
```

### 2. Player Page Components

#### PlayerHeader
```typescript
interface PlayerHeaderProps {
  player: Player;
  careerSummary: CareerSummary;
}

const PlayerHeader: React.FC<PlayerHeaderProps> = ({ player, careerSummary }) => {
  return (
    <div className="bg-white shadow-lg rounded-lg p-6 mb-8">
      <div className="flex items-center space-x-6">
        <PlayerImage 
          src={player.imageUrl} 
          alt={player.fullName}
          className="w-24 h-24 rounded-full"
        />
        <div className="flex-1">
          <h1 className="text-3xl font-bold text-gray-900">{player.fullName}</h1>
          <div className="flex space-x-4 mt-2">
            <TeamBadge team={player.currentTeam} />
            <span className="text-gray-600">{player.position}</span>
            <span className="text-gray-600">{careerSummary.yearsActive}</span>
          </div>
        </div>
        <CareerStats stats={careerSummary} />
      </div>
    </div>
  );
};
```

#### Timeline (Main Component)
```typescript
interface TimelineProps {
  playerData: CareerData;
  onSeasonChange: (season: string) => void;
}

const Timeline: React.FC<TimelineProps> = ({ playerData, onSeasonChange }) => {
  const [currentSeason, setCurrentSeason] = useState(playerData.seasons[0].season);
  const [isPlaying, setIsPlaying] = useState(false);
  const [playSpeed, setPlaySpeed] = useState(1000); // ms per season

  const currentSeasonData = playerData.seasons.find(s => s.season === currentSeason);
  const currentNarrative = playerData.narrativeTimeline.find(n => n.season === currentSeason);

  useEffect(() => {
    if (isPlaying) {
      const interval = setInterval(() => {
        setCurrentSeason(prev => {
          const currentIndex = playerData.seasons.findIndex(s => s.season === prev);
          if (currentIndex < playerData.seasons.length - 1) {
            return playerData.seasons[currentIndex + 1].season;
          } else {
            setIsPlaying(false);
            return prev;
          }
        });
      }, playSpeed);
      
      return () => clearInterval(interval);
    }
  }, [isPlaying, playSpeed, playerData.seasons]);

  return (
    <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
      {/* Controls */}
      <div className="lg:col-span-3">
        <TimelineControls
          seasons={playerData.seasons.map(s => s.season)}
          currentSeason={currentSeason}
          isPlaying={isPlaying}
          onSeasonChange={setCurrentSeason}
          onPlayToggle={setIsPlaying}
          onSpeedChange={setPlaySpeed}
        />
      </div>
      
      {/* Heatmap */}
      <div className="lg:col-span-2">
        <HeatmapContainer
          seasonData={currentSeasonData}
          narrative={currentNarrative}
        />
      </div>
      
      {/* Narrative */}
      <div className="lg:col-span-1">
        <NarrativeBox
          narrative={currentNarrative}
          season={currentSeason}
          playerName={playerData.player.fullName}
        />
      </div>
    </div>
  );
};
```

### 3. Visualization Components

#### HeatmapContainer
```typescript
interface HeatmapContainerProps {
  seasonData: SeasonShotData;
  narrative?: NarrativeEntry;
  className?: string;
}

const HeatmapContainer: React.FC<HeatmapContainerProps> = ({ 
  seasonData, 
  narrative, 
  className 
}) => {
  const containerRef = useRef<HTMLDivElement>(null);
  const [dimensions, setDimensions] = useState({ width: 800, height: 600 });

  // Responsive sizing
  useEffect(() => {
    const updateDimensions = () => {
      if (containerRef.current) {
        const { width } = containerRef.current.getBoundingClientRect();
        setDimensions({
          width: Math.min(width, 800),
          height: (Math.min(width, 800) * 0.75) // 4:3 ratio
        });
      }
    };

    updateDimensions();
    window.addEventListener('resize', updateDimensions);
    return () => window.removeEventListener('resize', updateDimensions);
  }, []);

  return (
    <div 
      ref={containerRef}
      className={`relative bg-gray-50 rounded-lg overflow-hidden ${className}`}
    >
      <svg
        width={dimensions.width}
        height={dimensions.height}
        viewBox={`0 0 ${dimensions.width} ${dimensions.height}`}
        className="w-full h-full"
      >
        <CourtSVG 
          width={dimensions.width} 
          height={dimensions.height} 
        />
        <ShotHeatmap
          shots={seasonData.rawShots}
          width={dimensions.width}
          height={dimensions.height}
        />
        {narrative && (
          <ZoneHighlight
            zone={narrative.highlightZone}
            width={dimensions.width}
            height={dimensions.height}
          />
        )}
      </svg>
      
      <SeasonLabel 
        season={seasonData.season}
        team={seasonData.team}
      />
    </div>
  );
};
```

#### ShotHeatmap (D3 Integration)
```typescript
interface ShotHeatmapProps {
  shots: ShotData[];
  width: number;
  height: number;
  intensity?: number;
}

const ShotHeatmap: React.FC<ShotHeatmapProps> = ({ 
  shots, 
  width, 
  height, 
  intensity = 1 
}) => {
  const svgRef = useRef<SVGSVGElement>(null);

  useEffect(() => {
    if (!svgRef.current || !shots.length) return;

    const svg = d3.select(svgRef.current);
    svg.selectAll("*").remove(); // Clear previous render

    // Convert NBA coordinates to SVG coordinates
    const xScale = d3.scaleLinear()
      .domain([-250, 250]) // NBA court X range
      .range([0, width]);
    
    const yScale = d3.scaleLinear()
      .domain([-50, 420]) // NBA court Y range (half court)
      .range([height, 0]);

    // Create heatmap using contours
    const contours = d3.contours()
      .size([width, height])
      .bandwidth(30)
      .thresholds(10);

    // Density data preparation
    const densityData = new Array(width * height);
    for (let i = 0; i < densityData.length; i++) densityData[i] = 0;

    shots.forEach(shot => {
      const x = Math.floor(xScale(shot.x));
      const y = Math.floor(yScale(shot.y));
      if (x >= 0 && x < width && y >= 0 && y < height) {
        densityData[y * width + x] += shot.made ? 2 : 1; // Weight made shots higher
      }
    });

    // Render contours
    svg.selectAll("path")
      .data(contours(densityData))
      .enter().append("path")
      .attr("d", d3.geoPath())
      .attr("fill", (d, i) => {
        const intensity = d.value / d3.max(contours(densityData), d => d.value);
        return d3.interpolateReds(intensity * 0.7); // Semi-transparent
      })
      .attr("opacity", 0.6);

    // Add individual shots as small circles
    svg.selectAll("circle")
      .data(shots.slice(0, 500)) // Limit for performance
      .enter().append("circle")
      .attr("cx", d => xScale(d.x))
      .attr("cy", d => yScale(d.y))
      .attr("r", 2)
      .attr("fill", d => d.made ? "#22c55e" : "#ef4444")
      .attr("opacity", 0.4)
      .on("mouseover", function(event, d) {
        // Tooltip on hover
        showShotTooltip(event, d);
      });

  }, [shots, width, height, intensity]);

  return <g ref={svgRef} />;
};
```

#### NarrativeBox
```typescript
interface NarrativeBoxProps {
  narrative?: NarrativeEntry;
  season: string;
  playerName: string;
}

const NarrativeBox: React.FC<NarrativeBoxProps> = ({ 
  narrative, 
  season, 
  playerName 
}) => {
  const [isVisible, setIsVisible] = useState(false);

  useEffect(() => {
    setIsVisible(false);
    const timer = setTimeout(() => setIsVisible(true), 300);
    return () => clearTimeout(timer);
  }, [narrative]);

  if (!narrative) {
    return (
      <div className="bg-gray-100 rounded-lg p-6 h-48 flex items-center justify-center">
        <p className="text-gray-500">No significant changes this season</p>
      </div>
    );
  }

  return (
    <div className="bg-white rounded-lg shadow-lg p-6 space-y-4">
      <div className="flex items-center justify-between">
        <h3 className="text-lg font-semibold text-gray-900">{season}</h3>
        <RuleTypeBadge type={narrative.ruleTriggered} />
      </div>
      
      <div className={`transition-opacity duration-500 ${isVisible ? 'opacity-100' : 'opacity-0'}`}>
        <p className="text-gray-700 leading-relaxed text-lg">
          {narrative.text}
        </p>
      </div>
      
      {narrative.stats && (
        <StatsHighlight stats={narrative.stats} />
      )}
      
      <div className="pt-4 border-t border-gray-200">
        <p className="text-sm text-gray-500">
          Zone Focus: <span className="font-medium">{narrative.highlightZone}</span>
        </p>
      </div>
    </div>
  );
};
```

### 4. Control Components

#### TimelineControls
```typescript
interface TimelineControlsProps {
  seasons: string[];
  currentSeason: string;
  isPlaying: boolean;
  onSeasonChange: (season: string) => void;
  onPlayToggle: (playing: boolean) => void;
  onSpeedChange: (speed: number) => void;
}

const TimelineControls: React.FC<TimelineControlsProps> = ({
  seasons,
  currentSeason,
  isPlaying,
  onSeasonChange,
  onPlayToggle,
  onSpeedChange
}) => {
  const currentIndex = seasons.indexOf(currentSeason);

  return (
    <div className="bg-white rounded-lg shadow p-6 space-y-4">
      {/* Play Controls */}
      <div className="flex items-center justify-center space-x-4">
        <button
          onClick={() => onSeasonChange(seasons[Math.max(0, currentIndex - 1)])}
          disabled={currentIndex === 0}
          className="p-2 rounded-full bg-gray-100 hover:bg-gray-200 disabled:opacity-50"
        >
          <ChevronLeftIcon className="w-5 h-5" />
        </button>
        
        <button
          onClick={() => onPlayToggle(!isPlaying)}
          className="p-3 rounded-full bg-blue-500 hover:bg-blue-600 text-white"
        >
          {isPlaying ? (
            <PauseIcon className="w-6 h-6" />
          ) : (
            <PlayIcon className="w-6 h-6" />
          )}
        </button>
        
        <button
          onClick={() => onSeasonChange(seasons[Math.min(seasons.length - 1, currentIndex + 1)])}
          disabled={currentIndex === seasons.length - 1}
          className="p-2 rounded-full bg-gray-100 hover:bg-gray-200 disabled:opacity-50"
        >
          <ChevronRightIcon className="w-5 h-5" />
        </button>
      </div>

      {/* Season Slider */}
      <div className="space-y-2">
        <div className="flex justify-between text-sm text-gray-500">
          <span>{seasons[0]}</span>
          <span className="font-medium text-gray-900">{currentSeason}</span>
          <span>{seasons[seasons.length - 1]}</span>
        </div>
        <input
          type="range"
          min={0}
          max={seasons.length - 1}
          value={currentIndex}
          onChange={(e) => onSeasonChange(seasons[parseInt(e.target.value)])}
          className="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer slider"
        />
      </div>

      {/* Speed Control */}
      <div className="flex items-center space-x-2">
        <span className="text-sm text-gray-500">Speed:</span>
        <select
          onChange={(e) => onSpeedChange(parseInt(e.target.value))}
          className="text-sm border border-gray-300 rounded px-2 py-1"
        >
          <option value={2000}>Slow</option>
          <option value={1000}>Normal</option>
          <option value={500}>Fast</option>
        </select>
      </div>
    </div>
  );
};
```

---

## 🎨 Styling Strategy

### TailwindCSS Configuration
```javascript
// tailwind.config.js
module.exports = {
  content: ['./src/**/*.{js,ts,jsx,tsx}'],
  theme: {
    extend: {
      colors: {
        court: {
          floor: '#d4a574',
          lines: '#ffffff',
          paint: '#fef3e4'
        },
        shot: {
          made: '#22c55e',
          missed: '#ef4444',
          paint: '#dc2626',
          midrange: '#16a34a',
          three: '#2563eb'
        }
      },
      animation: {
        'fade-in': 'fadeIn 0.5s ease-in-out',
        'slide-up': 'slideUp 0.3s ease-out',
        'glow': 'glow 2s ease-in-out infinite alternate'
      }
    }
  },
  plugins: []
}
```

### Component Variants
```typescript
// Component variants for consistent styling
const cardVariants = {
  base: "bg-white rounded-lg shadow-md",
  interactive: "bg-white rounded-lg shadow-md hover:shadow-lg transition-shadow cursor-pointer",
  highlighted: "bg-blue-50 border-2 border-blue-200 rounded-lg shadow-md"
};

const buttonVariants = {
  primary: "bg-blue-500 hover:bg-blue-600 text-white font-medium py-2 px-4 rounded-lg transition-colors",
  secondary: "bg-gray-100 hover:bg-gray-200 text-gray-700 font-medium py-2 px-4 rounded-lg transition-colors",
  ghost: "text-blue-500 hover:bg-blue-50 font-medium py-2 px-4 rounded-lg transition-colors"
};
```

---

## 📱 Responsive Design Strategy

### Breakpoint Behavior:
```typescript
// Mobile (< 768px)
- Single column layout
- Heatmap above narrative
- Simplified controls
- Touch-friendly buttons

// Tablet (768px - 1024px)  
- Two column: heatmap + narrative
- Condensed controls
- Medium chart sizes

// Desktop (> 1024px)
- Three column: heatmap + narrative + supporting charts
- Full control panel
- Large visualizations
```

### Mobile-Specific Components:
```typescript
const MobileTimeline: React.FC = () => {
  return (
    <div className="space-y-4">
      <MobileControls />
      <div className="space-y-6">
        <HeatmapContainer className="aspect-square" />
        <NarrativeBox />
      </div>
    </div>
  );
};
```

---

## ⚡ Performance Optimization

### Component Optimization:
```typescript
// Memoize expensive visualizations
const MemoizedHeatmap = React.memo(ShotHeatmap, (prevProps, nextProps) => {
  return (
    prevProps.shots.length === nextProps.shots.length &&
    prevProps.width === nextProps.width &&
    prevProps.height === nextProps.height
  );
});

// Lazy load supporting charts
const TrendChart = lazy(() => import('./TrendChart'));
const DistanceChart = lazy(() => import('./DistanceChart'));

// Virtual scrolling for large datasets
const VirtualizedShotList = () => {
  return (
    <FixedSizeList
      itemCount={shots.length}
      itemSize={40}
      height={400}
    >
      {ShotItem}
    </FixedSizeList>
  );
};
```

### State Management:
```typescript
// Zustand store for global state
interface AppState {
  currentPlayer: Player | null;
  currentSeason: string;
  isPlaying: boolean;
  playSpeed: number;
  narrativeData: NarrativeTimeline;
  setCurrentPlayer: (player: Player) => void;
  setCurrentSeason: (season: string) => void;
  togglePlay: () => void;
}

const useAppStore = create<AppState>((set) => ({
  currentPlayer: null,
  currentSeason: '',
  isPlaying: false,
  playSpeed: 1000,
  narrativeData: [],
  setCurrentPlayer: (player) => set({ currentPlayer: player }),
  setCurrentSeason: (season) => set({ currentSeason: season }),
  togglePlay: () => set(state => ({ isPlaying: !state.isPlaying }))
}));
```

---

**Key Principle**: Every component should enhance the story, not distract from it.
