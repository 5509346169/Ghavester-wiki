# Visualization & Reporting

## Overview

GhostHarvester provides comprehensive visualization and reporting capabilities to transform raw data into actionable intelligence.

## Enhanced Visualization Generator

**File:** `ghavest/modules/enhanced_visualization_generator.py`

Creates professional visualizations from analyzed data.

### Key Methods

```python
class EnhancedVisualizationGenerator(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def _generate_group_visualizations(group_id, args)
        # Create all visualizations for group

    async def _load_group_analysis_data(group_id) -> Dict
        # Load analysis results

    async def _generate_graphs_and_charts(group_id, analysis_data, output_path)
        # Create matplotlib charts

    async def _create_message_activity_chart(group_id, message_patterns, output_path)
        # Timeline visualization

    async def _create_engagement_chart(group_id, reaction_data, output_path)
        # Engagement metrics chart

    async def _create_url_distribution_chart(group_id, url_data, output_path)
        # URL frequency chart

    async def _create_threat_assessment_chart(group_id, threat_data, output_path)
        # Threat level visualization

    async def _generate_social_graphs(group_id, analysis_data, output_path)
        # NetworkX visualizations

    async def _generate_maps(group_id, analysis_data, output_path)
        # Folium interactive maps

    async def _generate_text_reports(group_id, analysis_data, output_path)
        # PDF text reports

    async def _generate_cross_group_visualizations(group_ids)
        # Comparative visualizations
```

### Visualization Types

#### 1. Message Activity Timeline
- X-axis: Time (hourly, daily, weekly)
- Y-axis: Message count
- Shows posting patterns and trends
- Identifies peak activity periods

**Output:** `message_activity_timeline.png`

#### 2. Engagement Metrics Chart
- Reactions per message
- Forward count distribution
- Comment frequency
- View count trends

**Output:** `engagement_metrics.png`

#### 3. URL Distribution Chart
- URL frequency histogram
- Top URLs by mention count
- URL type distribution
- External vs internal URLs

**Output:** `url_distribution.png`

#### 4. Threat Assessment Chart
- Threat level distribution
- Threat type breakdown
- Severity timeline
- Risk indicators

**Output:** `threat_assessment.png`

#### 5. User Interaction Network
- Nodes: Users
- Edges: Interactions (messages, replies, mentions)
- Node size: Activity level
- Edge weight: Interaction frequency
- Community detection with colors

**Output:** `user_interaction_network.png`

#### 6. Forwarding Network
- Nodes: Groups/channels
- Edges: Message forwarding
- Direction: Message flow
- Weight: Forward count

**Output:** `forwarding_network.png`

#### 7. Message Propagation Graph
- Nodes: Messages
- Edges: Forwarding relationships
- Shows message spread through network
- Identifies viral content

**Output:** `message_propagation.png`

#### 8. Interactive Maps
- Folium-based interactive maps
- GPS location markers
- Heatmaps of activity
- Cluster analysis
- Zoom and pan capabilities

**Output:** `location_map.html`

### Chart Libraries

```python
import matplotlib.pyplot as plt
import matplotlib.dates as mdates
import networkx as nx
import folium
import pandas as pd
from reportlab.lib.pagesizes import letter, A4
from reportlab.platypus import SimpleDocTemplate, Paragraph, Spacer, Table
from PIL import Image as PILImage
```

## Report Generator

**File:** `ghavest/modules/telegram_report_generator/telegram_html_report_generator.py`

Generates comprehensive HTML reports.

### Key Methods

```python
class TelegramReportGenerator(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def _generate_group_report(group_id)
        # Create report for group

    async def _load_group_data(group_id)
        # Load all group data

    async def _render_html_report(group_id, data)
        # Render HTML template

    async def _embed_visualizations(report_html, visualizations)
        # Embed charts and graphs

    async def _generate_statistics_table(group_id, data)
        # Create statistics table

    async def _generate_findings_table(analysis_data)
        # Create findings table
```

### Report Structure

```
Report/
├── index.html                    # Main report
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── script.js
│   └── images/
│       ├── charts/
│       ├── graphs/
│       └── maps/
├── data/
│   ├── messages.json
│   ├── users.json
│   ├── analysis.json
│   └── statistics.json
└── exports/
    ├── gephi/
    ├── csv/
    └── json/
```

### HTML Report Sections

1. **Executive Summary**
   - Key findings
   - Statistics overview
   - Risk assessment
   - Recommendations

2. **Group Information**
   - Group metadata
   - Member statistics
   - Activity overview
   - Timeline

3. **Message Analysis**
   - Total messages
   - Message activity chart
   - Top posters
   - Message patterns

4. **User Analysis**
   - User statistics
   - User interaction network
   - Top users
   - User profiles

5. **URL Analysis**
   - URL distribution
   - Top URLs
   - URL categories
   - External links

6. **Forwarding Analysis**
   - Forwarding network
   - Message propagation
   - Forwarding sources
   - Forwarding destinations

7. **Reaction Analysis**
   - Engagement metrics
   - Reaction distribution
   - Popular content
   - Engagement trends

8. **Threat Assessment**
   - Threat level distribution
   - Threat types
   - Risk indicators
   - Recommendations

9. **Intelligence Findings**
   - Extracted selectors
   - Named entities
   - Ideological indicators
   - Suspicious patterns

10. **Appendices**
    - Detailed statistics
    - Raw data tables
    - Methodology
    - References

## Export Modules

### 1. Pandas Rolling Exporter

**File:** `ghavest/exporter/pandas_rolling_exporter.py`

Exports data using Pandas for analysis.

```python
class PandasRollingExporter:
    async def export_to_csv(data, output_path)
        # Export to CSV

    async def export_to_excel(data, output_path)
        # Export to Excel

    async def export_to_json(data, output_path)
        # Export to JSON

    async def export_to_parquet(data, output_path)
        # Export to Parquet
```

### 2. Gephi Exporter

**File:** `ghavest/utils/gephi_exporter.py`

Exports network data for Gephi visualization.

```python
class GephiExporter:
    async def export_to_gexf(network_data, output_path)
        # Export to GEXF format

    async def export_to_graphml(network_data, output_path)
        # Export to GraphML format

    async def export_to_csv(network_data, output_path)
        # Export nodes and edges to CSV
```

### Export Formats

#### GEXF (Graph Exchange XML Format)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<gexf xmlns="http://www.gexf.net/1.2draft" version="1.2">
  <graph mode="static" defaultedgetype="directed">
    <nodes>
      <node id="1" label="User1" />
      <node id="2" label="User2" />
    </nodes>
    <edges>
      <edge id="1" source="1" target="2" weight="5" />
    </edges>
  </graph>
</gexf>
```

#### GraphML
```xml
<?xml version="1.0" encoding="UTF-8"?>
<graphml xmlns="http://graphml.graphdrawing.org/xmlns">
  <graph edgedefault="directed">
    <node id="1" />
    <node id="2" />
    <edge source="1" target="2" />
  </graph>
</graphml>
```

#### CSV Format
```csv
# nodes.csv
id,label,size,color
1,User1,100,#FF0000
2,User2,150,#00FF00

# edges.csv
source,target,weight,type
1,2,5,interaction
2,1,3,reply
```

## Report Templates

**File:** `ghavest/report_templates/`

Jinja2 templates for HTML report generation.

### Template Structure

```
report_templates/
├── default_index.html          # Main report template
├── default_report.html         # Report content template
├── sections/
│   ├── executive_summary.html
│   ├── group_info.html
│   ├── message_analysis.html
│   ├── user_analysis.html
│   ├── url_analysis.html
│   ├── forwarding_analysis.html
│   ├── reaction_analysis.html
│   ├── threat_assessment.html
│   └── intelligence_findings.html
└── assets/
    ├── css/
    │   └── style.css
    └── js/
        └── script.js
```

### Template Variables

```jinja2
{{ group_name }}              # Group name
{{ total_messages }}          # Message count
{{ total_users }}             # User count
{{ analysis_date }}           # Analysis timestamp
{{ threat_level }}            # Overall threat level
{{ key_findings }}            # Main findings
{{ statistics }}              # Statistics data
{{ charts }}                  # Chart images
{{ networks }}                # Network graphs
{{ maps }}                    # Interactive maps
```

## Notification System

**File:** `ghavest/notifier/`

Sends reports and alerts through various channels.

### Notifier Types

#### 1. Discord Notifier

**File:** `ghavest/notifier/discord_notifier.py`

```python
class DiscordNotifier:
    async def send_report(report_data, webhook_url)
        # Send report to Discord

    async def send_alert(alert_data, webhook_url)
        # Send alert notification

    async def send_statistics(stats_data, webhook_url)
        # Send statistics summary
```

#### 2. Elasticsearch Notifier

**File:** `ghavest/notifier/elastic_search_notifier.py`

```python
class ElasticsearchNotifier:
    async def index_report(report_data, index_name)
        # Index report in Elasticsearch

    async def index_alerts(alerts_data, index_name)
        # Index alerts

    async def query_reports(query, index_name)
        # Query indexed reports
```

#### 3. Telegram Notifier

**File:** `ghavest/modules/telegram_report_generator/telegram_report_sent_telegram.py`

```python
class TelegramReportNotifier:
    async def send_report_to_telegram(report_data, chat_id)
        # Send report via Telegram

    async def send_alert_to_telegram(alert_data, chat_id)
        # Send alert via Telegram

    async def send_file_to_telegram(file_path, chat_id)
        # Send file via Telegram
```

## Statistics Generator

**File:** `ghavest/modules/telegram_stats_generator.py`

Generates comprehensive statistics reports.

### Key Methods

```python
class TelegramStatsGenerator(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def _generate_group_statistics(group_id)
        # Generate stats for group

    async def _calculate_message_statistics(group_id)
        # Message count, average, trends

    async def _calculate_user_statistics(group_id)
        # User count, activity, engagement

    async def _calculate_engagement_statistics(group_id)
        # Reactions, forwards, comments

    async def _calculate_activity_statistics(group_id)
        # Peak hours, trends, patterns

    async def _generate_cross_group_statistics()
        # Comparative statistics
```

### Statistics Output

```python
{
    'group_id': int,
    'group_name': str,
    'total_messages': int,
    'total_users': int,
    'average_message_length': float,
    'messages_per_day': float,
    'peak_hour': int,
    'engagement_rate': float,
    'forwarding_rate': float,
    'reaction_rate': float,
    'url_frequency': float,
    'threat_level': str,
    'analysis_date': datetime
}
```

## Configuration

```ini
[VISUALIZATION]
# Chart generation
generate_charts = true
chart_format = png
chart_dpi = 300
chart_style = seaborn

# Network visualization
generate_networks = true
network_layout = spring
network_node_size = 300
network_edge_width = 2

# Map generation
generate_maps = true
map_provider = openstreetmap
map_zoom = 10

# Report generation
generate_html_report = true
generate_pdf_report = true
report_template = default
report_style = professional

# Export formats
export_csv = true
export_json = true
export_gephi = true
export_excel = true

# Notifications
send_discord = false
send_elasticsearch = false
send_telegram = false
```

## CLI Commands

```bash
# Generate visualizations
python -m ghavest visualize --config config.ini --group_id "*"

# Generate reports
python -m ghavest report --config config.ini --group_id "*"

# Generate statistics
python -m ghavest statistics --config config.ini --group_id "*"

# Export data
python -m ghavest export --config config.ini \
    --group_id "*" \
    --format csv,json,gephi

# Send notifications
python -m ghavest notify --config config.ini \
    --discord \
    --telegram
```

## Output Directory Structure

```
ReportFolder/
├── {group_id}/
│   ├── index.html                    # Main report
│   ├── report.html                   # Detailed report
│   ├── assets/
│   │   ├── css/
│   │   ├── js/
│   │   └── images/
│   │       ├── message_activity_timeline.png
│   │       ├── engagement_metrics.png
│   │       ├── url_distribution.png
│   │       ├── threat_assessment.png
│   │       ├── user_interaction_network.png
│   │       ├── forwarding_network.png
│   │       └── location_map.html
│   ├── data/
│   │   ├── messages.json
│   │   ├── users.json
│   │   ├── analysis.json
│   │   └── statistics.json
│   └── exports/
│       ├── gephi/
│       │   ├── network.gexf
│       │   ├── network.graphml
│       │   ├── nodes.csv
│       │   └── edges.csv
│       ├── csv/
│       │   ├── messages.csv
│       │   ├── users.csv
│       │   └── analysis.csv
│       └── json/
│           ├── messages.json
│           ├── users.json
│           └── analysis.json
└── summary.html                      # Cross-group summary
```

---

**Next:** [Configuration & CLI](07_CONFIGURATION_CLI.md)
