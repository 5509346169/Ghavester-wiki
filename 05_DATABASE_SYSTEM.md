# Database System

## Overview

GhostHarvester implements a sophisticated multi-database architecture optimized for concurrent access, real-time updates, and efficient data retrieval.

## Architecture

### Multi-Database Strategy

```
DataPath/
├── session/                           # Telegram session files
├── {group_id}/
│   ├── message.db                    # Messages for this group
│   ├── user.db                       # Users in this group
│   └── media/                        # Downloaded media
├── user_index.db                     # Global user index
├── user_profiles.db                  # Detailed user profiles
└── analysis/                         # Analysis results
```

### Database Types

1. **Group-Specific Databases**
   - One message.db per group
   - One user.db per group
   - Stores group-specific data
   - Optimized for group queries

2. **Global Databases**
   - user_index.db: Quick user lookup
   - user_profiles.db: Detailed profiles
   - Cross-group user data
   - User version history

## Enhanced Database Manager

**File:** `ghavest/database/enhanced_db_manager.py`

Main database orchestrator managing all database operations.

### Key Classes

```python
class EnhancedDbManager:
    """Main database manager orchestrator"""

    def __init__(self, base_data_path: str)
        # Initialize all database managers

    def get_group_message_db(group_id: int) -> EnhancedMessageDatabaseManager
        # Get message database for group

    def get_group_user_db(group_id: int) -> EnhancedUserDatabaseManager
        # Get user database for group

    def get_user_profile_db() -> Session
        # Get global user profile database

    def get_user_index_db() -> Session
        # Get global user index database

    async def sync_user_data(user_id: int)
        # Sync user across databases

    async def cleanup()
        # Close all connections
```

### Database Manager Classes

#### EnhancedMessageDatabaseManager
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
        # Track message edit

    async def get_message_history(message_id: int) -> List[Dict]
        # Get all versions
```

#### EnhancedUserDatabaseManager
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

## Database Schema

### Message Table

```sql
CREATE TABLE telegram_message (
    id INTEGER PRIMARY KEY,
    message_id INTEGER NOT NULL,
    group_id INTEGER NOT NULL,
    sender_id INTEGER,
    sender_username TEXT,
    text TEXT,
    formatted_text TEXT,
    date DATETIME,
    edited_date DATETIME,
    media_type TEXT,
    media_id TEXT,
    forwarded_from INTEGER,
    reply_to_message_id INTEGER,
    views INTEGER,
    forwards INTEGER,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(message_id, group_id),
    FOREIGN KEY(sender_id) REFERENCES telegram_user(user_id),
    FOREIGN KEY(group_id) REFERENCES telegram_group(group_id)
);

CREATE INDEX idx_message_group ON telegram_message(group_id);
CREATE INDEX idx_message_sender ON telegram_message(sender_id);
CREATE INDEX idx_message_date ON telegram_message(date);
```

### Message Version Table

```sql
CREATE TABLE telegram_message_version (
    id INTEGER PRIMARY KEY,
    message_id INTEGER NOT NULL,
    version_number INTEGER,
    text TEXT,
    formatted_text TEXT,
    edited_date DATETIME,
    change_type TEXT,  -- 'edit', 'delete'
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY(message_id) REFERENCES telegram_message(message_id)
);

CREATE INDEX idx_version_message ON telegram_message_version(message_id);
```

### User Table

```sql
CREATE TABLE telegram_user (
    id INTEGER PRIMARY KEY,
    user_id INTEGER NOT NULL UNIQUE,
    username TEXT,
    first_name TEXT,
    last_name TEXT,
    phone TEXT,
    bio TEXT,
    profile_photo_id TEXT,
    is_bot BOOLEAN DEFAULT 0,
    is_verified BOOLEAN DEFAULT 0,
    is_restricted BOOLEAN DEFAULT 0,
    restriction_reason TEXT,
    last_seen DATETIME,
    created_date DATETIME,
    profile_photo_count INTEGER,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_user_username ON telegram_user(username);
CREATE INDEX idx_user_phone ON telegram_user(phone);
```

### User Version Table

```sql
CREATE TABLE telegram_user_version (
    id INTEGER PRIMARY KEY,
    user_id INTEGER NOT NULL,
    version_number INTEGER,
    username TEXT,
    first_name TEXT,
    last_name TEXT,
    bio TEXT,
    profile_photo_id TEXT,
    change_type TEXT,  -- 'profile_update', 'photo_change'
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY(user_id) REFERENCES telegram_user(user_id)
);

CREATE INDEX idx_user_version ON telegram_user_version(user_id);
```

### Media Table

```sql
CREATE TABLE telegram_media (
    id INTEGER PRIMARY KEY,
    message_id INTEGER NOT NULL,
    media_id TEXT NOT NULL UNIQUE,
    media_type TEXT,  -- 'photo', 'video', 'document', 'audio'
    file_path TEXT,
    file_size INTEGER,
    mime_type TEXT,
    width INTEGER,
    height INTEGER,
    duration INTEGER,
    file_name TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY(message_id) REFERENCES telegram_message(message_id)
);

CREATE INDEX idx_media_message ON telegram_media(message_id);
CREATE INDEX idx_media_type ON telegram_media(media_type);
```

### Group Table

```sql
CREATE TABLE telegram_group (
    id INTEGER PRIMARY KEY,
    group_id INTEGER NOT NULL UNIQUE,
    group_name TEXT,
    description TEXT,
    member_count INTEGER,
    created_date DATETIME,
    is_channel BOOLEAN DEFAULT 0,
    is_supergroup BOOLEAN DEFAULT 0,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_group_name ON telegram_group(group_name);
```

### Analysis Tables

```sql
CREATE TABLE url_analysis (
    id INTEGER PRIMARY KEY,
    group_id INTEGER NOT NULL,
    url TEXT NOT NULL,
    url_type TEXT,
    category TEXT,
    frequency INTEGER,
    first_seen DATETIME,
    last_seen DATETIME,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY(group_id) REFERENCES telegram_group(group_id)
);

CREATE TABLE forwarding_analysis (
    id INTEGER PRIMARY KEY,
    group_id INTEGER NOT NULL,
    source_group_id INTEGER,
    destination_group_id INTEGER,
    message_id INTEGER,
    forward_count INTEGER,
    forwarded_date DATETIME,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY(group_id) REFERENCES telegram_group(group_id)
);

CREATE TABLE reaction_analysis (
    id INTEGER PRIMARY KEY,
    group_id INTEGER NOT NULL,
    message_id INTEGER,
    emoji TEXT,
    count INTEGER,
    engagement_rate REAL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY(group_id) REFERENCES telegram_group(group_id)
);

CREATE TABLE threat_assessment (
    id INTEGER PRIMARY KEY,
    group_id INTEGER NOT NULL,
    message_id INTEGER,
    threat_level TEXT,  -- 'LOW', 'MEDIUM', 'HIGH', 'CRITICAL'
    threat_type TEXT,
    description TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY(group_id) REFERENCES telegram_group(group_id)
);
```

## ORM Models

**File:** `ghavest/models/database/enhanced_telegram_db_model.py`

SQLAlchemy ORM models for database operations.

### Key Models

```python
class TelegramMessageOrmEntity:
    """Message ORM model"""
    message_id: int
    group_id: int
    sender_id: int
    text: str
    date: datetime
    media_type: str
    forwarded_from: int
    reactions: List[Dict]

class TelegramUserOrmEntity:
    """User ORM model"""
    user_id: int
    username: str
    first_name: str
    last_name: str
    phone: str
    bio: str
    is_bot: bool
    is_verified: bool

class TelegramGroupOrmEntity:
    """Group ORM model"""
    group_id: int
    group_name: str
    description: str
    member_count: int
    is_channel: bool

class TelegramMediaOrmEntity:
    """Media ORM model"""
    message_id: int
    media_id: str
    media_type: str
    file_path: str
    file_size: int
```

## Database Optimization

### WAL Mode

```python
# Enable Write-Ahead Logging for concurrent access
connection.execute('PRAGMA journal_mode=WAL')
connection.execute('PRAGMA synchronous=NORMAL')
connection.execute('PRAGMA cache_size=10000')
connection.execute('PRAGMA temp_store=MEMORY')
```

**Benefits:**
- Concurrent read/write operations
- Faster writes
- Better crash recovery
- Real-time updates

### Indexing Strategy

```python
# Frequently queried fields
CREATE INDEX idx_message_group ON telegram_message(group_id);
CREATE INDEX idx_message_sender ON telegram_message(sender_id);
CREATE INDEX idx_message_date ON telegram_message(date);
CREATE INDEX idx_user_username ON telegram_user(username);
CREATE INDEX idx_user_phone ON telegram_user(phone);
```

### Connection Pooling

```python
engine = create_engine(
    f'sqlite:///{db_path}',
    poolclass=StaticPool,
    connect_args={'check_same_thread': False},
    echo=False
)
```

## Database Migrations

**File:** `ghavest/database/migration_*.py`

Automated schema migrations for version upgrades.

### Migration System

```python
class DatabaseMigration:
    async def run_migration(session: Session) -> None
        # Execute migration

    async def rollback(session: Session) -> None
        # Revert migration
```

### Available Migrations

1. **migration_add_forwarding_support.py**
   - Add forwarding relationship tables
   - Add forwarding analysis tables

2. **migration_add_text_entities.py**
   - Add formatted_text column
   - Add entity preservation

3. **migration_update_user_index_schema.py**
   - Update user index schema
   - Add new user fields

4. **migration_to_enhanced_architecture.py**
   - Migrate to enhanced database structure
   - Create group-specific databases

## Database Operations

### Adding Data

```python
# Add message
message_data = {
    'message_id': 123,
    'group_id': 456,
    'sender_id': 789,
    'text': 'Hello world',
    'date': datetime.now()
}
await message_db.add_message(message_data)

# Add user
user_data = {
    'user_id': 789,
    'username': 'user123',
    'first_name': 'John',
    'last_name': 'Doe'
}
await user_db.add_user(user_data)
```

### Querying Data

```python
# Get messages by group
messages = await message_db.get_messages_by_group(group_id=456, limit=100)

# Get user by ID
user = await user_db.get_user(user_id=789)

# Get message count
count = await message_db.get_message_count(group_id=456)

# Get message history (versions)
history = await message_db.get_message_history(message_id=123)
```

### Updating Data

```python
# Update message
await message_db.update_message(
    message_id=123,
    updates={'text': 'Updated text', 'edited_date': datetime.now()}
)

# Update user
await user_db.update_user(
    user_id=789,
    updates={'bio': 'New bio', 'updated_at': datetime.now()}
)
```

## Database Maintenance

### Database Fixer

**File:** `ghavest/utils/database_fixer.py`

Automated database repair and validation.

```python
class DatabaseFixer:
    async def fix_database_automatically(db_path: str) -> None
        # Auto-repair issues

    async def validate_schema(session: Session) -> bool
        # Check schema integrity

    async def repair_corrupted_records(session: Session) -> None
        # Fix bad data

    async def rebuild_indexes(session: Session) -> None
        # Rebuild indexes
```

### Profiling Database Manager

**File:** `ghavest/database/profiling_db_manager.py`

Performance profiling and optimization.

```python
class ProfilingDatabaseManager:
    async def profile_query_performance() -> Dict
        # Measure query times

    async def analyze_table_sizes() -> Dict
        # Get table statistics

    async def generate_optimization_report() -> str
        # Suggest optimizations
```

## Configuration

```ini
[DATABASE]
# Database settings
database_type = sqlite
enable_wal_mode = true
connection_timeout = 30
pool_size = 10
max_overflow = 20

# Optimization
enable_indexing = true
enable_caching = true
cache_size = 10000

# Maintenance
auto_vacuum = true
auto_repair = true
```

## CLI Commands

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

---

**Next:** [Visualization & Reporting](06_VISUALIZATION_REPORTING.md)
