# Data Extraction Modules

## Overview

Data extraction modules handle all operations related to downloading and collecting data from Telegram. These modules form the foundation of the GhostHarvester pipeline.

## 1. Telegram Connection Manager

**File:** `ghavest/modules/telegram_connection_manager.py`

Manages Telegram API client lifecycle and authentication.

### Key Methods

```python
class TelegramConnector(BaseModule):
    async def can_activate(config, args, data) -> bool
        # Activates on: connect, load_groups, download_messages, listen, etc.

    async def run(config, args, data) -> None
        # Main execution

    async def __get_telegram_client() -> TelegramClient
        # Create authenticated Telegram client

    async def __handle_new_connection()
        # Handle new authentication

    async def __handle_existing_session()
        # Resume existing session
```

### Functionality

- **New Connection:** Authenticate with phone number and 2FA code
- **Session Management:** Save/load session files
- **Client Configuration:** Setup proxy, timeout, and connection parameters
- **Error Handling:** Handle authentication failures and rate limits

### Session Storage

```
DataPath/session/
├── {phone_number}.session
└── {phone_number}.session-journal
```

## 2. Telegram Groups List

**File:** `ghavest/modules/telegram_groups_list.py`

Loads and manages available Telegram groups and channels.

### Key Methods

```python
class TelegramGroupsList(BaseModule):
    async def run(config, args, data) -> None
        # Load groups from Telegram account

    async def __load_groups_from_api()
        # Fetch groups via Telegram API

    async def __load_groups_from_database()
        # Load cached groups from database

    async def __display_groups()
        # Print available groups to console
```

### Functionality

- **API Fetching:** Retrieve all groups/channels from account
- **Database Caching:** Store group metadata locally
- **Group Filtering:** Filter by name, ID, or type
- **Display:** Show available groups with IDs and member counts

## 3. Telegram Groups Scraper

**File:** `ghavest/modules/telegram_groups_scrapper.py`

Downloads group metadata and member lists.

### Key Methods

```python
class TelegramGroupsScrapper(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def __scrape_group_metadata(group_id)
        # Get group info (name, description, member count)

    async def __scrape_group_members(group_id)
        # Download member list

    async def __store_group_data()
        # Save to database

    async def __refresh_profile_photos()
        # Download member profile pictures
```

### Functionality

- **Group Metadata:** Name, description, creation date, member count
- **Member Enumeration:** Download all group members
- **Profile Photos:** Download member profile pictures
- **Fast Fetch Mode:** Quick metadata-only fetch without members
- **Database Storage:** Store in group-specific database

### Data Collected

```python
{
    'group_id': int,
    'group_name': str,
    'description': str,
    'member_count': int,
    'created_date': datetime,
    'is_channel': bool,
    'is_supergroup': bool,
    'members': [
        {
            'user_id': int,
            'username': str,
            'first_name': str,
            'last_name': str,
            'phone': str,
            'profile_photo_id': str
        }
    ]
}
```

## 4. Enhanced Telegram Messages Scraper

**File:** `ghavest/modules/enhanced_telegram_messages_scrapper.py`

Downloads complete message history with media and version control.

### Key Methods

```python
class EnhancedTelegramMessagesScrapper(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def __scrape_messages(group_id, limit)
        # Download message history

    async def __download_media(message)
        # Download attached media files

    async def __track_message_versions(message)
        # Track edits and deletions

    async def __scrape_user_profiles(message)
        # Extract user info from messages

    async def __store_messages()
        # Save to database
```

### Functionality

- **Message Download:** Complete history from group
- **Media Download:** Images, videos, documents, audio
- **Version Control:** Track message edits and deletions
- **User Extraction:** Scrape user profiles from messages
- **Formatting Preservation:** Keep Telegram formatting (bold, italic, etc.)
- **Rate Limiting:** Handle API rate limits gracefully
- **Resume Support:** Continue from last message ID

### Message Data Structure

```python
{
    'message_id': int,
    'group_id': int,
    'sender_id': int,
    'sender_username': str,
    'text': str,
    'formatted_text': str,
    'date': datetime,
    'edited_date': datetime,
    'media_type': str,  # photo, video, document, etc.
    'media_id': str,
    'forwarded_from': int,
    'reply_to_message_id': int,
    'reactions': [
        {'emoji': str, 'count': int}
    ],
    'views': int,
    'forwards': int
}
```

### Media Organization

```
DataPath/{group_id}/media/
├── photos/
│   ├── {message_id}_{file_id}.jpg
│   └── ...
├── videos/
│   ├── {message_id}_{file_id}.mp4
│   └── ...
├── documents/
│   ├── {message_id}_{filename}
│   └── ...
└── audio/
    ├── {message_id}_{file_id}.mp3
    └── ...
```

## 5. Enhanced User Profile Scraper

**File:** `ghavest/modules/enhanced_user_profile_scraper.py`

Scrapes detailed user profile information.

### Key Methods

```python
class EnhancedUserProfileScraper(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def __scrape_user_profile(user_id)
        # Get user details

    async def __get_user_full_info(user_id)
        # Fetch complete user information

    async def __download_profile_photo(user_id)
        # Download profile picture

    async def __detect_bot_account(user)
        # Identify bot accounts

    async def __store_user_profile()
        # Save to database
```

### Functionality

- **Profile Information:** Name, username, bio, phone
- **Profile Photos:** Download and store
- **Bot Detection:** Identify automated accounts
- **User Status:** Online/offline status
- **Account Age:** Registration date
- **Version Control:** Track profile changes

### User Data Structure

```python
{
    'user_id': int,
    'username': str,
    'first_name': str,
    'last_name': str,
    'phone': str,
    'bio': str,
    'profile_photo_id': str,
    'is_bot': bool,
    'is_verified': bool,
    'is_restricted': bool,
    'restriction_reason': str,
    'last_seen': datetime,
    'created_date': datetime,
    'profile_photo_count': int
}
```

## 6. Enhanced User Scraper Module

**File:** `ghavest/modules/enhanced_user_scraper_module.py`

Comprehensive user scraping from multiple sources.

### Key Methods

```python
class EnhancedUserScraperModule(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def __scrape_from_groups(group_ids)
        # Extract users from groups

    async def __scrape_from_user_ids(user_ids)
        # Scrape specific user IDs

    async def __scrape_from_usernames(usernames)
        # Scrape by username

    async def __update_global_user_database()
        # Sync to global user database

    async def __handle_privacy_restrictions()
        # Handle restricted accounts
```

### Functionality

- **Multi-source Scraping:** Groups, user IDs, usernames
- **Global Database:** Maintain user index across groups
- **Privacy Handling:** Respect user privacy restrictions
- **Duplicate Detection:** Avoid re-scraping known users
- **Real-time Updates:** WAL mode for concurrent access

## 7. Telegram Messages Listener

**File:** `ghavest/modules/telegram_messages_listener.py`

Real-time monitoring of new messages.

### Key Methods

```python
class TelegramMessagesListener(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def __setup_event_handlers()
        # Register message handlers

    async def __on_new_message(event)
        # Handle incoming messages

    async def __on_message_edited(event)
        # Handle message edits

    async def __on_message_deleted(event)
        # Handle message deletions

    async def __store_real_time_data()
        # Save to database
```

### Functionality

- **Real-time Monitoring:** Listen for new messages
- **Edit Tracking:** Detect message modifications
- **Deletion Tracking:** Record deleted messages
- **Continuous Operation:** Run indefinitely
- **Database Updates:** Store in real-time

## 8. Telegram Messages Scraper (Legacy)

**File:** `ghavest/modules/telegram_messages_scrapper.py`

Legacy message scraping module (superseded by enhanced version).

### Key Methods

```python
class TelegramMessagesScrapper(BaseModule):
    async def run(config, args, data) -> None
        # Main execution

    async def __scrape_messages(group_id)
        # Download messages

    async def __store_messages()
        # Save to database
```

## Data Extraction Pipeline

```
1. TelegramConnector
   └─> Authenticate with Telegram API

2. TelegramGroupsList
   └─> Load available groups

3. TelegramGroupsScrapper
   └─> Download group metadata
   └─> Download member lists
   └─> Download profile photos

4. EnhancedTelegramMessagesScrapper
   └─> Download message history
   └─> Download media files
   └─> Track message versions
   └─> Extract user profiles

5. EnhancedUserScraperModule
   └─> Scrape detailed user profiles
   └─> Update global user database

6. TelegramMessagesListener (optional)
   └─> Monitor for new messages
   └─> Track edits and deletions
```

## Configuration Parameters

```ini
[CONFIGURATION]
# Message scraping
download_messages = true
ignore_media = false
ignore_pfp = false
limit = None              # None = all messages
force_rescrape = false
scrape_new_only = true

# User scraping
scrape_users = true
refresh_profile_photos = false
fast_fetch = false        # Skip member list

# Real-time monitoring
listen = false
listen_timeout = 3600     # Seconds
```

## CLI Commands

```bash
# Load groups
python -m ghavest load_groups --config config.ini

# Download messages
python -m ghavest download_messages --config config.ini \
    --group_id "*" \
    --limit 10000

# Scrape users
python -m ghavest scrape_users --config config.ini \
    --group_id "*"

# Listen for new messages
python -m ghavest listen --config config.ini \
    --group_id "*" \
    --timeout 3600
```

## Error Handling

- **FloodWaitError:** Automatic retry with exponential backoff
- **UserPrivacyRestrictedError:** Skip restricted users
- **ChannelPrivateError:** Skip private channels
- **ChatAdminRequiredError:** Skip admin-only operations
- **Network Errors:** Automatic reconnection

## Performance Considerations

- **Batch Processing:** Process messages in batches
- **Concurrent Operations:** Async/await for parallel downloads
- **Connection Pooling:** Reuse database connections
- **Caching:** Cache user profiles and group metadata
- **Rate Limiting:** Respect Telegram API limits

---

**Next:** [Analysis Modules](04_ANALYSIS_MODULES.md)
