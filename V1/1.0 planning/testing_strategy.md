# Testing Strategy – Shot Evolution Project

## 🎯 Testing Philosophy
Ensure narrative accuracy, data integrity, and smooth user experience across all player types and career stages.

---

## 🧪 Test Player Profiles

### Tier 1: Primary Test Players
Essential players that cover different career archetypes and shooting evolution patterns.

#### 1. LeBron James (ID: 2544)
**Profile**: Long career, dramatic shooting evolution
- **Early Career**: Paint-dominant, limited range
- **Prime**: Developed consistent three-point shot
- **Late Career**: Corner specialist, high efficiency
- **Key Tests**: Range extension, efficiency improvement, role adaptation

#### 2. Stephen Curry (ID: 201939)  
**Profile**: Three-point revolution pioneer
- **Early Career**: Traditional guard shooting
- **Prime**: Unprecedented three-point volume and range
- **Innovation**: Pull-up threes, logo shots
- **Key Tests**: Volume explosion, range extension, corner vs above-break distribution

#### 3. Shaquille O'Neal (ID: 708)
**Profile**: Paint-dominant throughout career
- **Consistent Pattern**: 70%+ paint shots across all seasons
- **Limited Evolution**: Minimal three-point attempts
- **Key Tests**: Paint dominance rule, narrative consistency, volume changes

#### 4. Dirk Nowitzki (ID: 1717)
**Profile**: Mid-range master to three-point adaptation
- **Early Career**: Post-up, mid-range specialist
- **Evolution**: Developed three-point shot later in career
- **Key Tests**: Mid-range fadeaway, late-career adaptation

### Tier 2: Secondary Test Players

#### 5. Jayson Tatum (ID: 1627759)
**Profile**: Modern player, analytics-influenced
- **Characteristics**: High three-point volume from rookie year
- **Key Tests**: Modern shooting patterns, early specialization

#### 6. Tim Duncan (ID: 1495)  
**Profile**: Consistent fundamentals player
- **Characteristics**: Steady mid-range and paint presence
- **Key Tests**: Minimal evolution narrative, consistency over time

#### 7. Russell Westbrook (ID: 201566)
**Profile**: Volume shooter with efficiency challenges
- **Characteristics**: High attempts, varying efficiency
- **Key Tests**: Volume explosion, efficiency fluctuations

---

## 📊 Data Validation Tests

### Test Case 1: Shot Zone Classification
```python
def test_shot_zone_classification():
    test_cases = [
        # Paint shots
        {"x": 0, "y": 50, "distance": 3, "expected": "paint"},
        {"x": 30, "y": 80, "distance": 5, "expected": "paint"},
        
        # Mid-range shots  
        {"x": 100, "y": 150, "distance": 15, "expected": "mid_range"},
        {"x": -80, "y": 200, "distance": 18, "expected": "mid_range"},
        
        # Corner threes
        {"x": 220, "y": 90, "distance": 22, "expected": "corner_3"},
        {"x": -220, "y": 90, "distance": 22, "expected": "corner_3"},
        
        # Above break threes
        {"x": 0, "y": 240, "distance": 25, "expected": "above_break_3"},
        {"x": 100, "y": 230, "distance": 26, "expected": "above_break_3"}
    ]
    
    for case in test_cases:
        result = classify_shot_zone(case["x"], case["y"], case["distance"])
        assert result == case["expected"], f"Failed for {case}"
```

### Test Case 2: Percentage Calculations
```python
def test_percentage_calculations():
    shot_data = {
        "paint": {"made": 120, "attempted": 200},
        "mid_range": {"made": 80, "attempted": 160}, 
        "corner_3": {"made": 45, "attempted": 100},
        "above_break_3": {"made": 90, "attempted": 300}
    }
    
    # Test individual zone percentages
    assert calculate_percentage(120, 200) == 60.0
    assert calculate_percentage(0, 100) == 0.0
    assert calculate_percentage(50, 0) == 0.0  # Handle division by zero
    
    # Test total calculations
    totals = calculate_totals(shot_data)
    assert totals["made"] == 335
    assert totals["attempted"] == 760
    assert abs(totals["percentage"] - 44.08) < 0.01
```

### Test Case 3: Career Phase Detection
```python
def test_career_phase_detection():
    test_cases = [
        {"season_num": 1, "total_seasons": 20, "expected": "early_career"},
        {"season_num": 3, "total_seasons": 15, "expected": "early_career"},
        {"season_num": 8, "total_seasons": 18, "expected": "prime"},
        {"season_num": 16, "total_seasons": 18, "expected": "late_career"},
        {"season_num": 5, "total_seasons": 6, "expected": "late_career"}  # Short career
    ]
    
    for case in test_cases:
        result = determine_career_phase(case["season_num"], case["total_seasons"])
        assert result == case["expected"], f"Failed for {case}"
```

---

## 🎭 Narrative Testing

### Rule Trigger Tests

#### Test Case 1: Three-Point Surge Detection
```python
def test_three_point_surge():
    # Previous season: 100 three-point attempts
    prev_season = {"three_point_shots": {"attempted": 100}}
    
    # Current season: 130 three-point attempts (+30%)
    curr_season = {"three_point_shots": {"attempted": 130}}
    
    rule = ThreePointSurge()
    assert rule.check_trigger(curr_season, prev_season) == True
    
    # Edge case: exactly 20% increase
    curr_season = {"three_point_shots": {"attempted": 120}}
    assert rule.check_trigger(curr_season, prev_season) == True
    
    # No trigger: 15% increase (below threshold)
    curr_season = {"three_point_shots": {"attempted": 115}}
    assert rule.check_trigger(curr_season, prev_season) == False
```

#### Test Case 2: Paint Dominance Detection
```python
def test_paint_dominance():
    season_data = {
        "paint_shots": {"attempted": 300},
        "total_shots": {"attempted": 500}  # 60% paint shots
    }
    
    rule = PaintDominance()
    assert rule.check_trigger(season_data, None) == True
    
    # Edge case: exactly 50%
    season_data["paint_shots"]["attempted"] = 250
    assert rule.check_trigger(season_data, None) == True
    
    # No trigger: 45% paint shots
    season_data["paint_shots"]["attempted"] = 225
    assert rule.check_trigger(season_data, None) == False
```

### Narrative Quality Tests

#### Test Case 1: Template Variable Substitution
```python
def test_template_substitution():
    template = "{year}: Started bombing from beyond the arc - {three_pct}% from three"
    variables = {"year": "2015-16", "three_pct": "38.2"}
    
    result = substitute_template(template, variables)
    expected = "2015-16: Started bombing from beyond the arc - 38.2% from three"
    assert result == expected
```

#### Test Case 2: Narrative Consistency
```python
def test_narrative_consistency():
    # Test that consecutive seasons don't contradict each other
    narrative_timeline = [
        {"season": "2015-16", "rule": "three_point_surge", "text": "Started bombing from three"},
        {"season": "2016-17", "rule": "three_point_surge", "text": "Continued three-point barrage"}
    ]
    
    # Should combine into single statement for 2015-2017
    combined = combine_consecutive_narratives(narrative_timeline)
    assert len(combined) == 1
    assert "2015-2017" in combined[0]["text"]
```

---

## 🎨 UI/UX Testing

### Visual Regression Tests

#### Test Case 1: Heatmap Rendering
```typescript
// Jest + Testing Library
describe('ShotHeatmap', () => {
  it('renders correct number of shot markers', () => {
    const mockShots = generateMockShots(100);
    render(<ShotHeatmap shots={mockShots} width={800} height={600} />);
    
    // Should render maximum 500 shot markers for performance
    const shotMarkers = screen.getAllByTestId('shot-marker');
    expect(shotMarkers).toHaveLength(Math.min(100, 500));
  });

  it('applies correct colors for made/missed shots', () => {
    const shots = [
      { x: 0, y: 100, made: true },
      { x: 50, y: 100, made: false }
    ];
    
    render(<ShotHeatmap shots={shots} width={800} height={600} />);
    
    const madeShot = screen.getByTestId('shot-0');
    const missedShot = screen.getByTestId('shot-1');
    
    expect(madeShot).toHaveStyle('fill: #22c55e'); // Green for made
    expect(missedShot).toHaveStyle('fill: #ef4444'); // Red for missed
  });
});
```

#### Test Case 2: Timeline Controls
```typescript
describe('TimelineControls', () => {
  it('updates season when slider moves', () => {
    const mockOnChange = jest.fn();
    const seasons = ['2018-19', '2019-20', '2020-21'];
    
    render(
      <TimelineControls 
        seasons={seasons}
        currentSeason="2018-19"
        onSeasonChange={mockOnChange}
        isPlaying={false}
        onPlayToggle={jest.fn()}
        onSpeedChange={jest.fn()}
      />
    );
    
    const slider = screen.getByRole('slider');
    fireEvent.change(slider, { target: { value: '2' } });
    
    expect(mockOnChange).toHaveBeenCalledWith('2020-21');
  });

  it('auto-advances when playing', async () => {
    const mockOnChange = jest.fn();
    const seasons = ['2018-19', '2019-20', '2020-21'];
    
    render(
      <Timeline 
        seasons={seasons}
        currentSeason="2018-19"
        onSeasonChange={mockOnChange}
        isPlaying={true}
        speed={100} // Fast for testing
      />
    );
    
    // Should advance to next season after timeout
    await waitFor(() => {
      expect(mockOnChange).toHaveBeenCalledWith('2019-20');
    }, { timeout: 200 });
  });
});
```

### Responsive Testing
```typescript
describe('Responsive Design', () => {
  it('adapts layout for mobile screens', () => {
    // Mock mobile viewport
    Object.defineProperty(window, 'innerWidth', { value: 375 });
    Object.defineProperty(window, 'innerHeight', { value: 667 });
    
    render(<PlayerPage playerId="2544" />);
    
    // On mobile, heatmap should be above narrative
    const heatmap = screen.getByTestId('heatmap-container');
    const narrative = screen.getByTestId('narrative-box');
    
    const heatmapRect = heatmap.getBoundingClientRect();
    const narrativeRect = narrative.getBoundingClientRect();
    
    expect(heatmapRect.top).toBeLessThan(narrativeRect.top);
  });
});
```

---

## ⚡ Performance Testing

### Load Testing
```typescript
describe('Performance', () => {
  it('handles large shot datasets efficiently', () => {
    const largeDataset = generateMockShots(10000); // 10k shots
    
    const startTime = performance.now();
    render(<ShotHeatmap shots={largeDataset} width={800} height={600} />);
    const endTime = performance.now();
    
    // Should render within 500ms
    expect(endTime - startTime).toBeLessThan(500);
  });

  it('limits memory usage with shot virtualization', () => {
    const shots = generateMockShots(50000); // 50k shots (extreme case)
    
    render(<ShotHeatmap shots={shots} width={800} height={600} />);
    
    // Should only render limited number of DOM elements
    const renderedShots = screen.getAllByTestId(/shot-/);
    expect(renderedShots.length).toBeLessThanOrEqual(500);
  });
});
```

### API Testing
```python
def test_api_rate_limiting():
    """Test that API calls respect rate limits"""
    client = NBAClient()
    
    # Make rapid requests
    start_time = time.time()
    for i in range(10):
        client.get_shot_chart_detail("2544", "2020-21")
    end_time = time.time()
    
    # Should take at least 10 seconds (1 request per second)
    assert end_time - start_time >= 9.0

def test_api_error_handling():
    """Test graceful handling of API errors"""
    client = NBAClient()
    
    # Test invalid player ID
    result = client.get_shot_chart_detail("invalid", "2020-21")
    assert result["error"] == "player_not_found"
    
    # Test invalid season
    result = client.get_shot_chart_detail("2544", "1990-91")
    assert result["error"] == "season_not_available"
```

---

## 🧪 Integration Testing

### End-to-End Player Journey
```typescript
describe('E2E Player Journey', () => {
  it('completes full player exploration flow', async () => {
    // 1. Land on homepage
    render(<App />);
    
    // 2. Search for player
    const searchInput = screen.getByPlaceholderText('Search NBA player...');
    await userEvent.type(searchInput, 'LeBron James');
    
    // 3. Select player from suggestions
    const suggestion = await screen.findByText('LeBron James');
    await userEvent.click(suggestion);
    
    // 4. Wait for player page to load
    await screen.findByText('LeBron James', { selector: 'h1' });
    
    // 5. Play timeline
    const playButton = screen.getByLabelText('Play timeline');
    await userEvent.click(playButton);
    
    // 6. Verify season progression
    const seasonLabel = screen.getByTestId('season-label');
    expect(seasonLabel).toBeInTheDocument();
    
    // 7. Check narrative updates
    const narrativeBox = screen.getByTestId('narrative-box');
    expect(narrativeBox).toHaveTextContent(/\d{4}-\d{2}/); // Season format
  });
});
```

---

## 📋 Test Automation

### CI/CD Pipeline Tests
```yaml
# .github/workflows/test.yml
name: Test Suite
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Setup Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run unit tests
        run: npm test
      
      - name: Run integration tests  
        run: npm run test:integration
      
      - name: Run E2E tests
        run: npm run test:e2e
      
      - name: Visual regression tests
        run: npm run test:visual
```

### Test Data Management
```python
# Generate consistent test data
def generate_test_player_data(player_profile: str):
    """Generate consistent test data for different player types"""
    profiles = {
        "paint_dominant": {
            "seasons": generate_paint_heavy_seasons(),
            "expected_rules": ["paint_dominance", "volume_explosion"]
        },
        "three_point_evolution": {
            "seasons": generate_evolving_three_point_seasons(),
            "expected_rules": ["three_point_surge", "range_extension"]
        },
        "consistent_shooter": {
            "seasons": generate_consistent_seasons(),
            "expected_rules": ["efficiency_spike"]
        }
    }
    
    return profiles[player_profile]
```

---

## ✅ Success Criteria

### MVP Quality Gates:
1. **Data Accuracy**: 95%+ correct shot zone classification
2. **Narrative Quality**: Manual review shows logical progression for test players  
3. **Performance**: Page loads under 3 seconds, heatmap renders under 1 second
4. **Responsive**: Works on mobile (375px) to desktop (1920px)
5. **Accessibility**: Passes WCAG AA standards
6. **Error Handling**: Graceful fallbacks for API failures

### Test Coverage Targets:
- **Unit Tests**: 90%+ code coverage
- **Integration Tests**: All major user flows covered
- **E2E Tests**: Complete player journey automated
- **Visual Tests**: Key components have screenshot comparisons

---

**Testing Philosophy**: Test the story, not just the code. Every test should validate that the narrative makes basketball sense.
