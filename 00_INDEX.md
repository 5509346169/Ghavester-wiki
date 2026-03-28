# GhostHarvester (GH) - Comprehensive Wiki

**Version:** 2.2.4
**Author:** GS.NO10
**License:** Apache 2.0
**Language:** Python 3.12+

## Overview

GhostHarvester is an advanced Telegram data extraction and analysis tool designed for OSINT, intelligence gathering, and comprehensive data analysis. This wiki documents the complete architecture, capabilities, and technical implementation.

## Quick Navigation

1. **[Architecture Overview](01_ARCHITECTURE.md)** - System design and module structure
2. **[Core Modules](02_CORE_MODULES.md)** - Base classes and utilities
3. **[Data Extraction](03_DATA_EXTRACTION.md)** - Message, user, and media scraping
4. **[Analysis Modules](04_ANALYSIS_MODULES.md)** - URL, forwarding, reaction analysis
5. **[Database System](05_DATABASE_SYSTEM.md)** - Multi-database architecture
6. **[Visualization & Reporting](06_VISUALIZATION_REPORTING.md)** - Report generation and exports
7. **[Configuration & CLI](07_CONFIGURATION_CLI.md)** - Setup and command-line interface
8. **[Advanced Features](08_ADVANCED_FEATURES.md)** - Intelligence analysis and threat assessment
9. **[API Reference](09_API_REFERENCE.md)** - Module and class documentation

## Key Capabilities

### Data Extraction
- Download complete message history from Telegram channels/groups
- Real-time message monitoring and listening
- Media file downloading (images, videos, documents)
- User profile scraping with version control
- Group management and member enumeration

### Analysis
- URL extraction and categorization (t.me links, external URLs)
- Forwarding network analysis and message propagation tracking
- Reaction analysis and engagement metrics
- User interaction network visualization
- Selector extraction (phone numbers, emails, IPs, crypto addresses)
- GPS data extraction from image EXIF metadata
- Named entity recognition (persons, organizations, locations)

### Intelligence
- Ideological indicator detection (hate speech, extremism, conspiracy)
- Threat assessment and capability indicators
- User behavior pattern analysis
- Cross-group comparative analysis
- Message frequency and activity trend analysis

### Reporting & Export
- HTML reports with embedded visualizations
- Text and file exports
- Gephi network format (GEXF, GraphML, CSV)
- Statistics and analytics reports
- Telegram direct report delivery
- PDF generation with charts and graphs

## System Requirements

- **Python:** 3.12+
- **OS:** Linux, macOS, Windows
- **RAM:** 4GB minimum (8GB+ recommended)
- **Storage:** SSD recommended
- **Network:** Stable internet for Telegram API

## Project Structure

```
ghavest/
├── core/              # Base classes and utilities
├── database/          # Multi-database management
├── modules/           # Feature modules
├── models/            # Data models and ORM
├── exporter/          # Export engines
├── finder/            # Message search/filtering
├── notifier/          # Notification systems
├── utils/             # Helper utilities
└── runner.py          # Main entry point
```

## Quick Start

```bash
# Setup
./setup.sh dev

# Configure
cp ghavest/example_config.ini config.ini
# Edit config.ini with Telegram API credentials

# Connect to Telegram
python -m ghavest connect --config config.ini

# Load groups
python -m ghavest load_groups --config config.ini

# Download messages
python -m ghavest download_messages --config config.ini --group_id "*"

# Analyze data
python -m ghavest analyze --config config.ini --group_id "*"

# Generate reports
python -m ghavest report --config config.ini --group_id "*"
```

## Module Categories

| Category | Purpose | Key Modules |
|----------|---------|-------------|
| **Connection** | Telegram API integration | TelegramConnector, TelegramConnectionManager |
| **Extraction** | Data collection | MessageScrapper, UserScraper, MediaHandler |
| **Analysis** | Data processing | DataAnalyzer, URLScraper, ForwardingAnalyzer |
| **Visualization** | Report generation | VisualizationGenerator, ReportGenerator |
| **Database** | Data persistence | EnhancedDbManager, DatabaseHandler |
| **Utilities** | Support functions | FontManager, GephiExporter, DatabaseFixer |

## Configuration

All operations require a configuration file (INI format) with:
- Telegram API credentials (api_id, api_hash, phone_number)
- Data storage paths
- Analysis parameters
- Export settings

See [Configuration & CLI](07_CONFIGURATION_CLI.md) for details.

## Notes

- All user identifiers and group names are anonymized in this documentation
- Actual implementation uses real Telegram API credentials
- Database operations use SQLAlchemy ORM with SQLite backend
- Real-time updates use WAL (Write-Ahead Logging) mode
- Async/await pattern throughout for concurrent operations

---

**Last Updated:** 2026-03-29
**Documentation Version:** 1.0
