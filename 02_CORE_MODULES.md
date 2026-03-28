# Core Modules & Utilities

## Base Module Class

All feature modules inherit from `BaseModule` located in `ghavest/core/base_module.py`:

```python
class BaseModule:
    """Abstract base class for all GhostHarvester modules"""

    async def can_activate(self, config: ConfigParser, args: dict, data: dict) -> bool:
        """Determine if module should execute based on CLI args"""

    async def run(self, config: ConfigParser, args: dict, data: dict) -> None:
        """Execute module logic"""
```

## Core Utilities

### 1. Directory Manager (core/dir_manager.py)
Manages file system operations and directory structure:

```python
class DirectoryManagerUtils:
    - create_group_directory()      # Create group-specific folders
    - get_media_directory()         # Get media storage path
    - get_export_directory()        # Get export output path
    - ensure_directory_exists()     # Create if missing
    - get_group_data_path()         # Get group data location
```

**Usage:**
- Creates organized directory structure per group
- Manages media file organization
- Handles export folder creation

### 2. Formatting Handler (core/formatting_handler.py)
Preserves Telegram message formatting:

```python
class TelegramFormattingHandler:
    - parse_entities()              # Extract formatting entities
    - apply_formatting()            # Apply bold, italic, code, etc.
    - preserve_links()              # Keep URL formatting
    - handle_mentions()             # Process @mentions
    - handle_hashtags()             # Process #hashtags
```

**Supported Formats:**
- Bold text
- Italic text
- Monospace/code
- Strikethrough
- Underline
- Links and mentions
- Hashtags

### 3. Media Handler (core/media_handler.py)
Manages media file operations:

```python
class MediaHandler:
    - download_media()              # Download files from Telegram
    - organize_by_type()            # Sort by image/video/document
    - extract_metadata()            # Get file info
    - generate_thumbnails()         # Create preview images
    - handle_corrupted_files()      # Error recovery
```

**Media Types Supported:**
- Photos (JPEG, PNG)
- Videos (MP4, WebM)
- Documents (PDF, Office)
- Audio files
- Animated GIFs
- Stickers

### 4. State File Handler (core/state_file.py)
Tracks scraping progress and state:

```python
class StateFileHandler:
    - save_state()                  # Persist current progress
    - load_state()                  # Resume from checkpoint
    - update_last_message_id()      # Track progress
    - get_last_scraped_date()       # Get resume point
```

**State Information:**
- Last message ID processed
- Last user scraped
- Scraping timestamps
- Completion status

### 5. Temporary File Manager (core/temp_file.py)
Manages temporary files during processing:

```python
class TempFileManager:
    - create_temp_file()            # Create temporary file
    - cleanup_temp_files()          # Remove temporary files
    - get_temp_directory()          # Get temp folder path
```

### 6. Font Manager (utils/font_manager.py)
Handles fonts for visualization generation:

```python
class FontManager:
    - setup_visualization_fonts()   # Initialize matplotlib fonts
    - get_font_info()               # Get available fonts
    - load_custom_fonts()           # Load TTF fonts
    - set_default_font()            # Set default font
```

**Fonts Included:**
- DejaVuSans (regular, mono, serif)
- Support for Unicode characters
- Multi-language support

### 7. User Display Utility (utils/user_display.py)
Formats user information for display:

```python
class UserDisplay:
    - format_user_display_name()    # Format user name
    - format_interaction_key()      # Format interaction identifier
    - anonymize_user_id()           # Anonymize for privacy
    - get_user_identifier()         # Get unique identifier
```

### 8. Gephi Exporter (utils/gephi_exporter.py)
Exports network data for Gephi visualization:

```python
class GephiExporter:
    - export_to_gexf()              # Export to GEXF format
    - export_to_graphml()           # Export to GraphML format
    - export_to_csv()               # Export to CSV format
    - create_node_list()            # Generate node data
    - create_edge_list()            # Generate edge data
```

**Export Formats:**
- GEXF (Graph Exchange XML Format)
- GraphML (Graph Markup Language)
- CSV (for custom processing)

### 9. Database Fixer (utils/database_fixer.py)
Repairs and validates database integrity:

```python
class DatabaseFixer:
    - fix_database_automatically()  # Auto-repair issues
    - validate_schema()             # Check schema integrity
    - repair_corrupted_records()    # Fix bad data
    - rebuild_indexes()             # Rebuild database indexes
    - check_consistency()           # Verify data consistency
```

## Core Data Models

### 1. State File Model (core/state_file.py)
Tracks application state:

```python
class StateFile:
    - last_message_id: int
    - last_user_id: int
    - last_scraped_date: datetime
    - groups_processed: List[int]
    - completion_percentage: float
```

### 2. Directory Structure Model
Defines standard directory layout:

```
DataPath/
├── session/                    # Telegram session
├── {group_id}/
│   ├── message.db             # Messages
│   ├── user.db                # Users
│   ├── media/
│   │   ├── photos/
│   │   ├── videos/
│   │   ├── documents/
│   │   └── audio/
│   └── analysis/              # Analysis results
├── user_index.db              # Global user index
├── user_profiles.db           # User profiles
└── exports/                   # Export outputs
```

## Logging Configuration

Configured in `ghavest/logging.conf`:

```ini
[loggers]
keys=root,TelegramExplorer

[handlers]
keys=console,file

[formatters]
keys=standard

[logger_TelegramExplorer]
level=DEBUG
handlers=console,file
qualname=TelegramExplorer
propagate=0

[handler_console]
class=StreamHandler
level=INFO
formatter=standard
args=(sys.stdout,)

[handler_file]
class=FileHandler
level=DEBUG
formatter=standard
args=('ghavest.log', 'a')

[formatter_standard]
format=%(asctime)s - %(name)s - %(levelname)s - %(message)s
```

**Log Levels:**
- DEBUG: Detailed operation information
- INFO: General operation status
- WARNING: Potential issues
- ERROR: Operation failures
- CRITICAL: System failures

## Configuration Management

### Configuration File Structure (INI format)

```ini
[CONFIGURATION]
# Telegram API credentials
api_id = <api_id>
api_hash = <api_hash>
phone_number = <phone_number>

# Data storage
data_path = ./DataPath

# Analysis settings
enable_url_analysis = true
enable_forwarding_analysis = true
enable_reaction_analysis = true
enable_threat_assessment = true

# Export settings
export_html = true
export_text = true
export_gephi = true
```

### Configuration Validation

```python
class ExecutionConfigurationHandler:
    - validate_api_credentials()    # Check Telegram API keys
    - validate_paths()              # Verify directory paths
    - validate_settings()           # Check configuration values
    - load_configuration()          # Parse INI file
```

## Error Handling Patterns

### Standard Error Handling

```python
try:
    result = await operation()
except FloodWaitError as e:
    logger.warning(f"Rate limited, waiting {e.seconds}s")
    await asyncio.sleep(e.seconds)
except UserPrivacyRestrictedError:
    logger.debug("User privacy restricted, skipping")
except Exception as e:
    logger.error(f"Operation failed: {e}")
    # Graceful degradation
```

### Database Error Handling

```python
try:
    session.add(record)
    session.commit()
except IntegrityError:
    session.rollback()
    logger.warning("Duplicate record, skipping")
except Exception as e:
    session.rollback()
    logger.error(f"Database error: {e}")
```

## Performance Utilities

### Connection Pooling

```python
engine = create_engine(
    f'sqlite:///{db_path}',
    poolclass=StaticPool,
    connect_args={'check_same_thread': False}
)
```

### WAL Mode Optimization

```python
# Enable WAL mode for concurrent access
connection.execute('PRAGMA journal_mode=WAL')
connection.execute('PRAGMA synchronous=NORMAL')
connection.execute('PRAGMA cache_size=10000')
```

### Batch Processing

```python
# Process in batches for memory efficiency
batch_size = 1000
for i in range(0, len(items), batch_size):
    batch = items[i:i+batch_size]
    await process_batch(batch)
```

## Module Lifecycle

```
1. Initialization
   └─> Module instantiated
   └─> Dependencies initialized

2. Activation Check
   └─> can_activate() called
   └─> CLI args evaluated
   └─> Returns True/False

3. Execution
   └─> run() method called
   └─> Configuration loaded
   └─> Operations performed
   └─> Results stored

4. Cleanup
   └─> Temporary files removed
   └─> Database connections closed
   └─> State saved
```

---

**Next:** [Data Extraction](03_DATA_EXTRACTION.md)
