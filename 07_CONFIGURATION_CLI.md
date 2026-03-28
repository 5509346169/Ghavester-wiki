# Configuration & CLI

## Configuration File Format

GhostHarvester uses INI-format configuration files for all settings.

### Configuration File Structure

```ini
[CONFIGURATION]
# Telegram API Credentials
api_id = <your_api_id>
api_hash = <your_api_hash>
phone_number = <your_phone_number>

# Data Storage
data_path = ./DataPath

# Connection Settings
proxy_type = none              # none, socks5, http
proxy_address =
proxy_port =
proxy_username =
proxy_password =

# API Settings
connection_timeout = 30
request_timeout = 30
max_retries = 3

# Analysis Settings
enable_url_analysis = true
enable_forwarding_analysis = true
enable_reaction_analysis = true
enable_threat_assessment = true
enable_ideological_analysis = true
enable_named_entity_recognition = true

# Export Settings
export_html = true
export_text = true
export_csv = true
export_json = true
export_gephi = true
export_excel = false

# Visualization Settings
generate_charts = true
generate_networks = true
generate_maps = true
generate_reports = true

# Notification Settings
send_discord = false
discord_webhook_url =
send_elasticsearch = false
elasticsearch_host = localhost
elasticsearch_port = 9200
send_telegram = false
telegram_chat_id =

# Database Settings
database_type = sqlite
enable_wal_mode = true
enable_caching = true
cache_size = 10000

# Logging Settings
log_level = INFO
log_file = ghavest.log
```

### Example Configuration

```ini
[CONFIGURATION]
api_id = 123456789
api_hash = abcdef0123456789abcdef0123456789
phone_number = +1234567890

data_path = ./DataPath

enable_url_analysis = true
enable_forwarding_analysis = true
enable_reaction_analysis = true
enable_threat_assessment = true

export_html = true
export_csv = true
export_gephi = true

generate_charts = true
generate_networks = true
generate_maps = true

log_level = DEBUG
```

## Command-Line Interface

### Main Entry Point

```bash
python -m ghavest <command> --config <config_file> [options]
```

### Available Commands

#### 1. Connect

Authenticate with Telegram API.

```bash
python -m ghavest connect --config config.ini
```

**Process:**
1. Reads API credentials from config
2. Initiates Telegram authentication
3. Prompts for phone number verification
4. Prompts for 2FA code if enabled
5. Saves session file

**Output:**
```
Authorizing on Telegram...
Please enter the code you received: 12345
Successfully authenticated!
Session saved to: DataPath/session/
```

#### 2. Load Groups

Load and list available groups/channels.

```bash
python -m ghavest load_groups --config config.ini [options]
```

**Options:**
```
--refresh_profile_photos    Force refresh all profile photos
--fast_fetch               Skip member list (metadata only)
```

**Example:**
```bash
python -m ghavest load_groups --config config.ini --fast_fetch
```

**Output:**
```
Loading groups from Telegram...
Found 15 groups/channels:
1. GroupA (ID: 123456789, Members: 1500)
2. GroupB (ID: 987654321, Members: 3200)
...
```

#### 3. Download Messages

Download message history from groups.

```bash
python -m ghavest download_messages --config config.ini [options]
```

**Options:**
```
--group_id "*"                    Target groups (* = all)
--limit 10000                     Max messages to download
--set_limit 5000                  Specific limit
--from_start                      Download from oldest
--from_end                        Download from newest
--ignore_media                    Skip media download
--ignore_pfp                      Skip profile photos
--force_rescrape                  Re-download all
--scrape_new_only                 Only new messages
```

**Examples:**
```bash
# Download all messages from all groups
python -m ghavest download_messages --config config.ini --group_id "*"

# Download 10000 messages from specific group
python -m ghavest download_messages --config config.ini \
    --group_id "123456789" \
    --limit 10000

# Download without media
python -m ghavest download_messages --config config.ini \
    --group_id "*" \
    --ignore_media

# Download from multiple groups
python -m ghavest download_messages --config config.ini \
    --group_id "123456789,987654321"
```

**Output:**
```
Downloading messages...
Group: GroupA (123456789)
  Downloaded: 5000/10000 messages
  Media files: 1200
  Users extracted: 450
  Progress: 50%
...
```

#### 4. Scrape Users

Scrape user profiles.

```bash
python -m ghavest scrape_users --config config.ini [options]
```

**Options:**
```
--group_id "*"                    Target groups
--refresh_profile_photos          Download profile pictures
--user_ids "123,456,789"          Specific user IDs
--usernames "user1,user2"         Specific usernames
```

**Examples:**
```bash
# Scrape users from all groups
python -m ghavest scrape_users --config config.ini --group_id "*"

# Scrape specific users
python -m ghavest scrape_users --config config.ini \
    --user_ids "123456789,987654321"

# Scrape by username
python -m ghavest scrape_users --config config.ini \
    --usernames "user1,user2,user3"
```

#### 5. Analyze

Analyze downloaded data.

```bash
python -m ghavest analyze --config config.ini [options]
```

**Options:**
```
--group_id "*"                    Target groups
--url_analysis                    Analyze URLs
--forwarding_analysis             Analyze forwarding
--reaction_analysis               Analyze reactions
--user_patterns                   Analyze user patterns
--extract_selectors               Extract PII
--extract_gps                     Extract GPS data
--named_entities                  NER analysis
--ideological_analysis            Detect ideological content
--threat_assessment               Assess threats
```

**Examples:**
```bash
# Run all analyses
python -m ghavest analyze --config config.ini --group_id "*"

# Specific analyses
python -m ghavest analyze --config config.ini \
    --group_id "*" \
    --url_analysis \
    --forwarding_analysis \
    --threat_assessment
```

#### 6. Visualize

Generate visualizations.

```bash
python -m ghavest visualize --config config.ini [options]
```

**Options:**
```
--group_id "*"                    Target groups
--generate_charts                 Create charts
--generate_networks               Create network graphs
--generate_maps                   Create maps
--generate_reports                Generate reports
```

**Examples:**
```bash
# Generate all visualizations
python -m ghavest visualize --config config.ini --group_id "*"

# Specific visualizations
python -m ghavest visualize --config config.ini \
    --group_id "*" \
    --generate_charts \
    --generate_networks
```

#### 7. Report

Generate comprehensive reports.

```bash
python -m ghavest report --config config.ini [options]
```

**Options:**
```
--group_id "*"                    Target groups
--report_format html              Report format (html, pdf)
--report_template default         Template name
--include_visualizations          Embed charts
--include_raw_data                Include raw data
```

**Examples:**
```bash
# Generate HTML reports
python -m ghavest report --config config.ini --group_id "*"

# Generate PDF reports
python -m ghavest report --config config.ini \
    --group_id "*" \
    --report_format pdf
```

#### 8. Export

Export data in various formats.

```bash
python -m ghavest export --config config.ini [options]
```

**Options:**
```
--group_id "*"                    Target groups
--format csv,json,gephi           Export formats
--output_path ./exports           Output directory
```

**Examples:**
```bash
# Export to all formats
python -m ghavest export --config config.ini \
    --group_id "*" \
    --format csv,json,gephi

# Export to specific format
python -m ghavest export --config config.ini \
    --group_id "*" \
    --format csv
```

#### 9. Listen

Real-time message monitoring.

```bash
python -m ghavest listen --config config.ini [options]
```

**Options:**
```
--group_id "*"                    Target groups
--timeout 3600                    Listen duration (seconds)
--save_messages                   Save new messages
--track_edits                     Track message edits
--track_deletions                 Track deletions
```

**Examples:**
```bash
# Listen for 1 hour
python -m ghavest listen --config config.ini \
    --group_id "*" \
    --timeout 3600

# Listen indefinitely
python -m ghavest listen --config config.ini --group_id "*"
```

#### 10. Statistics

Generate statistics reports.

```bash
python -m ghavest statistics --config config.ini [options]
```

**Options:**
```
--group_id "*"                    Target groups
--output_format json              Output format
--include_cross_group             Include comparisons
```

**Examples:**
```bash
# Generate statistics
python -m ghavest statistics --config config.ini --group_id "*"
```

#### 11. Database Operations

```bash
# Check database integrity
python -m ghavest check_database --config config.ini

# Repair database
python -m ghavest repair_database --config config.ini

# Optimize database
python -m ghavest optimize_database --config config.ini

# Run migrations
python -m ghavest migrate_database --config config.ini
```

## Global Options

Available for all commands:

```bash
--config FILE                     Configuration file (required)
--verbose                         Verbose output
--debug                           Debug mode
--log_level LEVEL                 Log level (DEBUG, INFO, WARNING, ERROR)
--help                            Show help message
--version                         Show version
```

## Examples

### Complete Workflow

```bash
# 1. Authenticate
python -m ghavest connect --config config.ini

# 2. Load groups
python -m ghavest load_groups --config config.ini

# 3. Download messages
python -m ghavest download_messages --config config.ini \
    --group_id "*" \
    --limit 50000

# 4. Scrape users
python -m ghavest scrape_users --config config.ini --group_id "*"

# 5. Analyze data
python -m ghavest analyze --config config.ini --group_id "*"

# 6. Generate visualizations
python -m ghavest visualize --config config.ini --group_id "*"

# 7. Generate reports
python -m ghavest report --config config.ini --group_id "*"

# 8. Export data
python -m ghavest export --config config.ini \
    --group_id "*" \
    --format csv,json,gephi
```

### Targeted Analysis

```bash
# Analyze specific group
python -m ghavest analyze --config config.ini \
    --group_id "123456789" \
    --url_analysis \
    --forwarding_analysis \
    --threat_assessment

# Generate report for specific group
python -m ghavest report --config config.ini \
    --group_id "123456789" \
    --report_format html
```

### Batch Operations

```bash
# Process multiple groups
python -m ghavest download_messages --config config.ini \
    --group_id "123456789,987654321,555555555"

# Analyze all groups
python -m ghavest analyze --config config.ini --group_id "*"

# Export all groups
python -m ghavest export --config config.ini \
    --group_id "*" \
    --format csv,json
```

## Environment Variables

```bash
# Override config file location
export GHAVEST_CONFIG=/path/to/config.ini

# Set log level
export GHAVEST_LOG_LEVEL=DEBUG

# Set data path
export GHAVEST_DATA_PATH=/path/to/data

# Enable debug mode
export GHAVEST_DEBUG=1
```

## Configuration Validation

GhostHarvester validates configuration on startup:

```
Validating configuration...
✓ API credentials present
✓ Data path exists
✓ Database accessible
✓ All required settings present
Configuration valid!
```

## Error Handling

Common errors and solutions:

```
Error: API credentials invalid
Solution: Check api_id and api_hash in config.ini

Error: Data path not found
Solution: Create data directory or update data_path in config

Error: Telegram authentication failed
Solution: Run 'connect' command to re-authenticate

Error: Database locked
Solution: Close other instances or wait for lock to release
```

## Logging

Logs are written to `ghavest.log` by default:

```
2026-03-29 10:15:30 - TelegramExplorer - INFO - Starting GhostHarvester v2.2.4
2026-03-29 10:15:31 - TelegramExplorer - DEBUG - Loading configuration from config.ini
2026-03-29 10:15:32 - TelegramExplorer - INFO - Connecting to Telegram API
2026-03-29 10:15:35 - TelegramExplorer - INFO - Successfully authenticated
2026-03-29 10:15:36 - TelegramExplorer - INFO - Loading groups...
```

---

**Next:** [Advanced Features](08_ADVANCED_FEATURES.md)
