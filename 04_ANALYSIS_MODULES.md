# Analysis Modules

## Overview

Analysis modules process downloaded data to extract intelligence, patterns, and insights. These modules work on stored data without requiring live Telegram API access.

## 1. Enhanced Data Analyzer

**File:** `ghavest/modules/enhanced_data_analyzer.py`

Comprehensive data analysis engine for processing stored messages.

### Key Methods

```python
class EnhancedDataAnalyzer(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def _analyze_group_data(group_id, args)
        # Orchestrate all analyses

    async def _load_group_messages(group_id) -> List[Dict]
        # Load messages from database

    async def _analyze_urls_from_stored_data(group_id, messages)
        # Extract and categorize URLs

    async def _analyze_forwarding_from_stored_data(group_id, messages)
        # Analyze message forwarding

    async def _analyze_reactions_from_stored_data(group_id, messages)
        # Analyze reactions and engagement

    async def _export_to_gephi_format(group_id, format_type)
        # Export network data

    async def _generate_visual_data_analysis(group_id, messages)
        # Create visualizations

    async def _create_user_interaction_network(group_id, messages)
        # Build interaction graph

    async def _extract_selectors_and_intel(group_id, messages)
        # Extract PII and intelligence

    async def _extract_gps_data_from_media(group_id)
        # Extract location data from EXIF

    async def _analyze_user_message_patterns(group_id, messages)
        # Analyze posting patterns

    async def _extract_named_entities(group_id, messages)
        # NER analysis

    async def _analyze_ideological_indicators(group_id, messages)
        # Detect ideological content

    async def _perform_threat_assessment(group_id, messages)
        # Assess security threats
```

### Analysis Capabilities

#### URL Analysis
- Extract all URLs from messages
- Categorize by type (t.me, external, etc.)
- Track URL frequency and distribution
- Identify suspicious domains

**Output:**
```python
{
    'url': str,
    'type': str,  # 'telegram', 'external', 'shortened'
    'category': str,  # 'channel', 'user', 'bot', 'website'
    'frequency': int,
    'first_seen': datetime,
    'last_seen': datetime,
    'messages': List[int]  # Message IDs containing URL
}
```

#### Forwarding Analysis
- Track message forwarding chains
- Identify forwarding sources and destinations
- Analyze message propagation networks
- Calculate forwarding metrics

**Output:**
```python
{
    'source_group_id': int,
    'destination_group_id': int,
    'message_id': int,
    'forward_count': int,
    'forwarded_date': datetime,
    'original_sender': int,
    'forwarding_chain': List[int]
}
```

#### Reaction Analysis
- Analyze emoji reactions
- Calculate engagement metrics
- Track reaction patterns
- Identify popular content

**Output:**
```python
{
    'message_id': int,
    'emoji': str,
    'count': int,
    'users': List[int],
    'engagement_rate': float
}
```

#### User Interaction Network
- Build graph of user interactions
- Identify key influencers
- Analyze communication patterns
- Detect communities

**Output:**
```python
{
    'nodes': [
        {'id': int, 'label': str, 'size': int}
    ],
    'edges': [
        {'source': int, 'target': int, 'weight': int}
    ],
    'metrics': {
        'density': float,
        'clustering_coefficient': float,
        'average_degree': float
    }
}
```

#### Selector/Intel Extraction
- Phone numbers
- Email addresses
- IP addresses
- Cryptocurrency addresses
- Credit card numbers (masked)
- Social security numbers (masked)

**Patterns:**
```python
{
    'phone': r'\+?1?\d{9,15}',
    'email': r'[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}',
    'ipv4': r'\b(?:\d{1,3}\.){3}\d{1,3}\b',
    'crypto_btc': r'\b[13][a-km-zA-HJ-NP-Z1-9]{25,34}\b',
    'crypto_eth': r'\b0x[a-fA-F0-9]{40}\b'
}
```

#### GPS Data Extraction
- Extract EXIF location data from photos
- Parse GPS coordinates
- Generate location maps
- Identify location patterns

**Output:**
```python
{
    'file_id': str,
    'latitude': float,
    'longitude': float,
    'altitude': float,
    'timestamp': datetime,
    'accuracy': float
}
```

#### User Message Patterns
- Posting frequency analysis
- Time-of-day patterns
- Activity trends
- Behavioral analysis

**Output:**
```python
{
    'user_id': int,
    'total_messages': int,
    'average_per_day': float,
    'peak_hours': List[int],
    'activity_trend': str,  # 'increasing', 'decreasing', 'stable'
    'message_length_avg': float
}
```

#### Named Entity Recognition
- Identify persons, organizations, locations
- Extract dates and events
- Build entity relationships
- Track entity mentions

**Output:**
```python
{
    'entity': str,
    'type': str,  # 'PERSON', 'ORG', 'LOC', 'DATE'
    'frequency': int,
    'context': List[str],
    'first_mention': datetime
}
```

#### Ideological Indicators
- Detect hate speech
- Identify extremism indicators
- Detect conspiracy theories
- Analyze political content

**Keywords:**
```python
{
    'hate_speech': [...],
    'extremism': [...],
    'conspiracy': [...],
    'political': [...]
}
```

#### Threat Assessment
- Identify violent intent
- Detect capability indicators
- Assess security threats
- Flag suspicious content

**Threat Levels:**
- LOW: General discussion
- MEDIUM: Concerning language
- HIGH: Explicit threats
- CRITICAL: Imminent threat

## 2. Enhanced URL Scraper

**File:** `ghavest/modules/enhanced_url_scraper.py`

Specialized URL extraction and analysis.

### Key Methods

```python
class EnhancedUrlScraper(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def _scrape_urls_from_group(group_id)
        # Extract URLs from messages

    async def _categorize_urls()
        # Classify by type

    async def _store_url_data()
        # Save to database
```

### URL Categories

- **Telegram URLs:** t.me/channel, t.me/user, t.me/bot
- **External URLs:** HTTP/HTTPS links
- **Shortened URLs:** bit.ly, tinyurl, etc.
- **File URLs:** Direct file downloads
- **Email URLs:** mailto: links

## 3. Enhanced Forwarding Analyzer

**File:** `ghavest/modules/enhanced_forwarding_analyzer.py`

Analyzes message forwarding patterns and networks.

### Key Methods

```python
class EnhancedForwardingAnalyzer(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def _analyze_forwarding_network(group_id)
        # Build forwarding graph

    async def _track_message_propagation(message_id)
        # Follow message through network

    async def _calculate_forwarding_metrics()
        # Compute statistics

    async def _identify_forwarding_sources()
        # Find original sources
```

### Forwarding Metrics

```python
{
    'total_forwards': int,
    'unique_sources': int,
    'unique_destinations': int,
    'average_forward_time': timedelta,
    'most_forwarded_message': int,
    'forwarding_velocity': float  # forwards per hour
}
```

## 4. Enhanced Reaction Analyzer

**File:** `ghavest/modules/enhanced_reaction_analyzer.py`

Analyzes message reactions and engagement.

### Key Methods

```python
class EnhancedReactionAnalyzer(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def _analyze_reaction_patterns(group_id)
        # Analyze emoji usage

    async def _calculate_engagement_metrics(group_id)
        # Compute engagement rates

    async def _compare_engagement_across_groups()
        # Cross-group comparison
```

### Engagement Metrics

```python
{
    'total_reactions': int,
    'unique_emojis': int,
    'most_common_emoji': str,
    'engagement_rate': float,  # reactions / messages
    'average_reactions_per_message': float,
    'reaction_diversity': float
}
```

## 5. Enhanced Visualization Generator

**File:** `ghavest/modules/enhanced_visualization_generator.py`

Creates visual representations of analyzed data.

### Key Methods

```python
class EnhancedVisualizationGenerator(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def _generate_group_visualizations(group_id, args)
        # Create all visualizations

    async def _generate_graphs_and_charts(group_id, analysis_data, output_path)
        # Create matplotlib charts

    async def _create_message_activity_chart(group_id, message_patterns, output_path)
        # Timeline chart

    async def _create_engagement_chart(group_id, reaction_data, output_path)
        # Engagement metrics

    async def _create_url_distribution_chart(group_id, url_data, output_path)
        # URL frequency chart

    async def _create_threat_assessment_chart(group_id, threat_data, output_path)
        # Threat level chart

    async def _generate_social_graphs(group_id, analysis_data, output_path)
        # NetworkX visualizations

    async def _generate_maps(group_id, analysis_data, output_path)
        # Folium maps

    async def _generate_text_reports(group_id, analysis_data, output_path)
        # PDF reports
```

### Visualization Types

1. **Charts & Graphs**
   - Message activity timeline
   - Engagement metrics
   - URL distribution
   - Threat assessment
   - User activity patterns

2. **Network Graphs**
   - User interaction network
   - Forwarding network
   - Message propagation
   - Community detection

3. **Maps**
   - GPS location map
   - User distribution
   - Activity hotspots
   - Interactive Folium maps

4. **Text Reports**
   - Executive summary
   - Detailed findings
   - Statistics tables
   - Recommendations

## Analysis Pipeline

```
1. Load Messages
   └─> Retrieve from database

2. URL Analysis
   └─> Extract URLs
   └─> Categorize
   └─> Store results

3. Forwarding Analysis
   └─> Track forwarding chains
   └─> Build network
   └─> Calculate metrics

4. Reaction Analysis
   └─> Extract reactions
   └─> Calculate engagement
   └─> Identify patterns

5. User Interaction Network
   └─> Build interaction graph
   └─> Calculate metrics
   └─> Identify communities

6. Selector/Intel Extraction
   └─> Extract PII
   └─> Categorize
   └─> Store securely

7. GPS Data Extraction
   └─> Parse EXIF
   └─> Extract coordinates
   └─> Generate maps

8. User Pattern Analysis
   └─> Analyze posting patterns
   └─> Identify trends
   └─> Calculate metrics

9. Named Entity Recognition
   └─> Extract entities
   └─> Classify types
   └─> Build relationships

10. Ideological Analysis
    └─> Detect indicators
    └─> Classify content
    └─> Generate report

11. Threat Assessment
    └─> Identify threats
    └─> Assess severity
    └─> Generate alerts

12. Visualization
    └─> Generate charts
    └─> Create networks
    └─> Build maps
    └─> Generate reports
```

## Configuration Parameters

```ini
[ANALYSIS]
# Analysis options
analyze_urls = true
analyze_forwarding = true
analyze_reactions = true
analyze_user_patterns = true
extract_selectors = true
extract_gps_data = true
named_entity_recognition = true
ideological_analysis = true
threat_assessment = true

# Export options
export_gephi = true
export_csv = true
export_json = true

# Visualization options
generate_charts = true
generate_networks = true
generate_maps = true
generate_reports = true
```

## CLI Commands

```bash
# Run all analyses
python -m ghavest analyze --config config.ini --group_id "*"

# Specific analyses
python -m ghavest analyze --config config.ini \
    --group_id "*" \
    --url_analysis \
    --forwarding_analysis \
    --reaction_analysis

# Export formats
python -m ghavest analyze --config config.ini \
    --group_id "*" \
    --export_gephi \
    --export_csv
```

---

**Next:** [Database System](05_DATABASE_SYSTEM.md)
