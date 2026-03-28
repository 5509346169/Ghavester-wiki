# API Reference

## Module Classes

### BaseModule

Base class for all feature modules.

```python
class BaseModule:
    """Abstract base class for GhostHarvester modules"""

    async def can_activate(
        self,
        config: ConfigParser,
        args: dict,
        data: dict
    ) -> bool:
        """
        Determine if module should execute.

        Args:
            config: Configuration parser with settings
            args: Command-line arguments dictionary
            data: Shared data dictionary

        Returns:
            bool: True if module should run, False otherwise
        """

    async def run(
        self,
        config: ConfigParser,
        args: dict,
        data: dict
    ) -> None:
        """
        Execute module logic.

        Args:
            config: Configuration parser with settings
            args: Command-line arguments dictionary
            data: Shared data dictionary (contains results, client, etc.)
        """
```

## Data Extraction Classes

### TelegramConnector

Manages Telegram API authentication and connection.

```python
class TelegramConnector(BaseModule):
    async def can_activate(config, args, data) -> bool
        # Activates on: connect, load_groups, download_messages, listen

    async def run(config, args, data) -> None
        # Main execution

    async def __get_telegram_client() -> TelegramClient
        # Create authenticated client

    async def __handle_new_connection()
        # Handle new authentication

    async def __handle_existing_session()
        # Resume existing session
```

### TelegramGroupsList

Loads available groups and channels.

```python
class TelegramGroupsList(BaseModule):
    async def run(config, args, data) -> None
        # Load groups from Telegram

    async def __load_groups_from_api() -> List[Dict]
        # Fetch groups via API

    async def __load_groups_from_database() -> List[Dict]
        # Load cached groups

    async def __display_groups() -> None
        # Print groups to console
```

### TelegramGroupsScrapper

Downloads group metadata and members.

```python
class TelegramGroupsScrapper(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def __scrape_group_metadata(group_id: int) -> Dict
        # Get group info

    async def __scrape_group_members(group_id: int) -> List[Dict]
        # Download member list

    async def __store_group_data() -> None
        # Save to database

    async def __refresh_profile_photos() -> None
        # Download profile pictures
```

### EnhancedTelegramMessagesScrapper

Downloads messages with media and version control.

```python
class EnhancedTelegramMessagesScrapper(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def __scrape_messages(group_id: int, limit: int) -> None
        # Download message history

    async def __download_media(message: Message) -> None
        # Download attached media

    async def __track_message_versions(message: Message) -> None
        # Track edits and deletions

    async def __scrape_user_profiles(message: Message) -> None
        # Extract user info

    async def __store_messages() -> None
        # Save to database
```

### EnhancedUserProfileScraper

Scrapes detailed user profiles.

```python
class EnhancedUserProfileScraper(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def __scrape_user_profile(user_id: int) -> Dict
        # Get user details

    async def __get_user_full_info(user_id: int) -> Dict
        # Fetch complete info

    async def __download_profile_photo(user_id: int) -> None
        # Download profile picture

    async def __detect_bot_account(user: User) -> bool
        # Identify bots

    async def __store_user_profile() -> None
        # Save to database
```

### EnhancedUserScraperModule

Comprehensive user scraping from multiple sources.

```python
class EnhancedUserScraperModule(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def __scrape_from_groups(group_ids: List[int]) -> None
        # Extract users from groups

    async def __scrape_from_user_ids(user_ids: List[int]) -> None
        # Scrape specific users

    async def __scrape_from_usernames(usernames: List[str]) -> None
        # Scrape by username

    async def __update_global_user_database() -> None
        # Sync to global database

    async def __handle_privacy_restrictions() -> None
        # Handle restricted accounts
```

### TelegramMessagesListener

Real-time message monitoring.

```python
class TelegramMessagesListener(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def __setup_event_handlers() -> None
        # Register handlers

    async def __on_new_message(event) -> None
        # Handle new messages

    async def __on_message_edited(event) -> None
        # Handle edits

    async def __on_message_deleted(event) -> None
        # Handle deletions

    async def __store_real_time_data() -> None
        # Save to database
```

## Analysis Classes

### EnhancedDataAnalyzer

Comprehensive data analysis engine.

```python
class EnhancedDataAnalyzer(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def _analyze_group_data(group_id: int, args: dict) -> None
        # Orchestrate analyses

    async def _load_group_messages(group_id: int) -> List[Dict]
        # Load from database

    async def _analyze_urls_from_stored_data(group_id: int, messages: List[Dict]) -> None
        # Extract URLs

    async def _analyze_forwarding_from_stored_data(group_id: int, messages: List[Dict]) -> None
        # Analyze forwarding

    async def _analyze_reactions_from_stored_data(group_id: int, messages: List[Dict]) -> None
        # Analyze reactions

    async def _export_to_gephi_format(group_id: int, format_type: str) -> None
        # Export network data

    async def _generate_visual_data_analysis(group_id: int, messages: List[Dict]) -> None
        # Create visualizations

    async def _create_user_interaction_network(group_id: int, messages: List[Dict]) -> None
        # Build interaction graph

    async def _extract_selectors_and_intel(group_id: int, messages: List[Dict]) -> None
        # Extract PII

    async def _extract_gps_data_from_media(group_id: int) -> None
        # Extract location data

    async def _analyze_user_message_patterns(group_id: int, messages: List[Dict]) -> None
        # Analyze patterns

    async def _extract_named_entities(group_id: int, messages: List[Dict]) -> None
        # NER analysis

    async def _analyze_ideological_indicators(group_id: int, messages: List[Dict]) -> None
        # Detect ideology

    async def _perform_threat_assessment(group_id: int, messages: List[Dict]) -> None
        # Assess threats
```

### EnhancedUrlScraper

URL extraction and analysis.

```python
class EnhancedUrlScraper(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def _scrape_urls_from_group(group_id: int) -> None
        # Extract URLs

    async def _categorize_urls() -> None
        # Classify by type

    async def _store_url_data() -> None
        # Save to database
```

### EnhancedForwardingAnalyzer

Message forwarding analysis.

```python
class EnhancedForwardingAnalyzer(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def _analyze_forwarding_network(group_id: int) -> None
        # Build forwarding graph

    async def _track_message_propagation(message_id: int) -> None
        # Follow message through network

    async def _calculate_forwarding_metrics() -> None
        # Compute statistics

    async def _identify_forwarding_sources() -> None
        # Find original sources
```

### EnhancedReactionAnalyzer

Reaction and engagement analysis.

```python
class EnhancedReactionAnalyzer(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def _analyze_reaction_patterns(group_id: int) -> None
        # Analyze emoji usage

    async def _calculate_engagement_metrics(group_id: int) -> None
        # Compute engagement rates

    async def _compare_engagement_across_groups() -> None
        # Cross-group comparison
```

## Visualization Classes

### EnhancedVisualizationGenerator

Creates visualizations from analyzed data.

```python
class EnhancedVisualizationGenerator(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def _generate_group_visualizations(group_id: int, args: dict) -> None
        # Create all visualizations

    async def _load_group_analysis_data(group_id: int) -> Dict
        # Load analysis results

    async def _generate_graphs_and_charts(group_id: int, analysis_data: Dict, output_path: Path) -> None
        # Create matplotlib charts

    async def _create_message_activity_chart(group_id: int, message_patterns: Dict, output_path: Path) -> Optional[Path]
        # Timeline chart

    async def _create_engagement_chart(group_id: int, reaction_data: List[Dict], output_path: Path) -> Optional[Path]
        # Engagement metrics

    async def _create_url_distribution_chart(group_id: int, url_data: List[Dict], output_path: Path) -> Optional[Path]
        # URL frequency chart

    async def _create_threat_assessment_chart(group_id: int, threat_data: Dict, output_path: Path) -> Optional[Path]
        # Threat level chart

    async def _generate_social_graphs(group_id: int, analysis_data: Dict, output_path: Path) -> None
        # NetworkX visualizations

    async def _generate_maps(group_id: int, analysis_data: Dict, output_path: Path) -> None
        # Folium maps

    async def _generate_text_reports(group_id: int, analysis_data: Dict, output_path: Path) -> None
        # PDF reports

    async def _generate_cross_group_visualizations(group_ids: List[int]) -> None
        # Comparative visualizations
```

### TelegramReportGenerator

HTML report generation.

```python
class TelegramReportGenerator(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def _generate_group_report(group_id: int) -> None
        # Create report

    async def _load_group_data(group_id: int) -> Dict
        # Load all data

    async def _render_html_report(group_id: int, data: Dict) -> None
        # Render HTML

    async def _embed_visualizations(report_html: str, visualizations: List[Path]) -> str
        # Embed charts

    async def _generate_statistics_table(group_id: int, data: Dict) -> List[List[str]]
        # Create statistics

    async def _generate_findings_table(analysis_data: Dict) -> List[List[str]]
        # Create findings
```

## Database Classes

### EnhancedDbManager

Main database orchestrator.

```python
class EnhancedDbManager:
    def __init__(self, base_data_path: str)
        # Initialize managers

    def get_group_message_db(group_id: int) -> EnhancedMessageDatabaseManager
        # Get message database

    def get_group_user_db(group_id: int) -> EnhancedUserDatabaseManager
        # Get user database

    def get_user_profile_db() -> Session
        # Get user profile database

    def get_user_index_db() -> Session
        # Get user index database

    async def sync_user_data(user_id: int) -> None
        # Sync user across databases

    async def cleanup() -> None
        # Close connections
```

### EnhancedMessageDatabaseManager

Message database operations.

```python
class EnhancedMessageDatabaseManager:
    async def add_message(message_data: Dict) -> None
        # Store message

    async def update_message(message_id: int, updates: Dict) -> None
        # Update message

    async def get_message(message_id: int) -> Dict
        # Retrieve message

    async def get_messages_by_group(group_id: int, limit: int) -> List[Dict]
        # Get group messages

    async def get_messages_by_user(user_id: int) -> List[Dict]
        # Get user messages

    async def get_message_count(group_id: int) -> int
        # Count messages

    async def add_message_version(message_id: int, version_data: Dict) -> None
        # Track edit

    async def get_message_history(message_id: int) -> List[Dict]
        # Get all versions
```

### EnhancedUserDatabaseManager

User database operations.

```python
class EnhancedUserDatabaseManager:
    async def add_user(user_data: Dict) -> None
        # Store user

    async def update_user(user_id: int, updates: Dict) -> None
        # Update user

    async def get_user(user_id: int) -> Dict
        # Retrieve user

    async def get_users_by_group(group_id: int) -> List[Dict]
        # Get group users

    async def get_user_count(group_id: int) -> int
        # Count users

    async def add_user_version(user_id: int, version_data: Dict) -> None
        # Track profile change

    async def get_user_history(user_id: int) -> List[Dict]
        # Get all versions
```

## Utility Classes

### DirectoryManagerUtils

File system operations.

```python
class DirectoryManagerUtils:
    @staticmethod
    def create_group_directory(base_path: str, group_id: int) -> str
        # Create group folder

    @staticmethod
    def get_media_directory(base_path: str, group_id: int) -> str
        # Get media path

    @staticmethod
    def get_export_directory(base_path: str) -> str
        # Get export path

    @staticmethod
    def ensure_directory_exists(path: str) -> None
        # Create if missing

    @staticmethod
    def get_group_data_path(base_path: str, group_id: int) -> str
        # Get group data location
```

### TelegramFormattingHandler

Message formatting preservation.

```python
class TelegramFormattingHandler:
    @staticmethod
    def parse_entities(message: Message) -> Dict
        # Extract formatting

    @staticmethod
    def apply_formatting(text: str, entities: List) -> str
        # Apply formatting

    @staticmethod
    def preserve_links(message: Message) -> str
        # Keep URL formatting

    @staticmethod
    def handle_mentions(text: str) -> str
        # Process @mentions

    @staticmethod
    def handle_hashtags(text: str) -> str
        # Process #hashtags
```

### FontManager

Font management for visualizations.

```python
class FontManager:
    @staticmethod
    def setup_visualization_fonts() -> None
        # Initialize fonts

    @staticmethod
    def get_font_info() -> Dict
        # Get available fonts

    @staticmethod
    def load_custom_fonts(font_path: str) -> None
        # Load TTF fonts

    @staticmethod
    def set_default_font(font_name: str) -> None
        # Set default font
```

### GephiExporter

Network data export.

```python
class GephiExporter:
    @staticmethod
    async def export_to_gexf(network_data: Dict, output_path: str) -> None
        # Export to GEXF

    @staticmethod
    async def export_to_graphml(network_data: Dict, output_path: str) -> None
        # Export to GraphML

    @staticmethod
    async def export_to_csv(network_data: Dict, output_path: str) -> None
        # Export to CSV

    @staticmethod
    def create_node_list(network_data: Dict) -> List[Dict]
        # Generate nodes

    @staticmethod
    def create_edge_list(network_data: Dict) -> List[Dict]
        # Generate edges
```

### DatabaseFixer

Database repair and validation.

```python
class DatabaseFixer:
    @staticmethod
    async def fix_database_automatically(db_path: str) -> None
        # Auto-repair

    @staticmethod
    async def validate_schema(session: Session) -> bool
        # Check schema

    @staticmethod
    async def repair_corrupted_records(session: Session) -> None
        # Fix bad data

    @staticmethod
    async def rebuild_indexes(session: Session) -> None
        # Rebuild indexes

    @staticmethod
    async def check_consistency(session: Session) -> bool
        # Verify consistency
```

## Data Models

### Message Model

```python
class TelegramMessageOrmEntity:
    message_id: int
    group_id: int
    sender_id: int
    sender_username: str
    text: str
    formatted_text: str
    date: datetime
    edited_date: datetime
    media_type: str
    media_id: str
    forwarded_from: int
    reply_to_message_id: int
    views: int
    forwards: int
    reactions: List[Dict]
```

### User Model

```python
class TelegramUserOrmEntity:
    user_id: int
    username: str
    first_name: str
    last_name: str
    phone: str
    bio: str
    profile_photo_id: str
    is_bot: bool
    is_verified: bool
    is_restricted: bool
    restriction_reason: str
    last_seen: datetime
    created_date: datetime
```

### Group Model

```python
class TelegramGroupOrmEntity:
    group_id: int
    group_name: str
    description: str
    member_count: int
    created_date: datetime
    is_channel: bool
    is_supergroup: bool
```

### Media Model

```python
class TelegramMediaOrmEntity:
    message_id: int
    media_id: str
    media_type: str
    file_path: str
    file_size: int
    mime_type: str
    width: int
    height: int
    duration: int
    file_name: str
```

## Error Handling

### Common Exceptions

```python
# Telegram API errors
FloodWaitError              # Rate limited
UserPrivacyRestrictedError  # User privacy restricted
ChannelPrivateError         # Private channel
ChatAdminRequiredError      # Admin required

# Database errors
IntegrityError              # Duplicate record
OperationalError            # Database error
DatabaseError               # General database error

# File system errors
FileNotFoundError           # File not found
PermissionError             # Permission denied
OSError                     # OS error
```

### Error Handling Pattern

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

---

**Documentation Complete**

For more information, see the main [Index](00_INDEX.md).
