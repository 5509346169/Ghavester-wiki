# Architecture Overview

## System Design

GhostHarvester implements a **modular pipeline architecture** with the following design principles:

- **Plugin-based modules:** Each feature is an independent module inheriting from `BaseModule`
- **Pipeline execution:** Modules execute sequentially based on CLI arguments
- **Async/await pattern:** All I/O operations are asynchronous for performance
- **Multi-database architecture:** Separate databases for groups, users, and profiles
- **Real-time updates:** WAL mode enables concurrent read/write operations

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Runner (Main Entry Point)                │
│                    runner.py - Orchestrates                 │
└────────────────────────┬────────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   Input      │  │ Telegram     │  │ Execution    │
│   Handler    │  │ Connection   │  │ Config       │
└──────────────┘  └──────────────┘  └──────────────┘
        │                │                │
        └────────────────┼────────────────┘
                         │
        ┌────────────────┴────────────────┐
        │                                 │
        ▼                                 ▼
┌─────────────────────────────┐  ┌──────────────────────┐
│   Module Pipeline           │  │  Shared Data Dict    │
│ - Load Groups               │  │  - Telegram Client   │
│ - Download Messages         │  │  - Config Parser     │
│ - Scrape Users              │  │  - Analysis Results  │
│ - Analyze Data              │  └──────────────────────┘
│ - Generate Reports          │
└─────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────────┐
│              Database Layer (Multi-Database)                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Group DBs    │  │ User Index   │  │ User Profile │      │
│  │ (per group)  │  │ Database     │  │ Database     │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────────┐
│              Output Layer (Exports & Reports)               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │   HTML   │  │   Text   │  │  Gephi   │  │   PDF    │    │
│  │ Reports  │  │ Exports  │  │ Formats  │  │ Reports  │    │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
└─────────────────────────────────────────────────────────────┘
```

## Module Execution Flow

```
1. InputArgsHandler
   └─> Parse CLI arguments and validate

2. ExecutionConfigurationHandler
   └─> Load and validate configuration file

3. TelegramConnector
   └─> Establish Telegram API connection
   └─> Handle authentication

4. TelegramGroupsList
   └─> Load available groups/channels

5. TelegramGroupsScrapper
   └─> Download group metadata and members

6. EnhancedTelegramMessagesScrapper
   └─> Download message history
   └─> Download media files
   └─> Create group-specific databases

7. EnhancedUserScraperModule
   └─> Scrape user profiles
   └─> Update user databases

8. EnhancedDataAnalyzer
   └─> Analyze URLs
   └─> Analyze forwarding patterns
   └─> Analyze reactions
   └─> Extract selectors/intel
   └─> Extract GPS data
   └─> Perform threat assessment

9. EnhancedVisualizationGenerator
   └─> Generate charts and graphs
   └─> Create network visualizations
   └─> Generate maps

10. ReportGenerator
    └─> Generate HTML reports
    └─> Export data in various formats
```

## Core Components

### 1. Runner (runner.py)
- Main entry point for the application
- Loads and executes modules in pipeline
- Manages shared data dictionary
- Handles logging and error management

### 2. Input Handler (input_args_handler.py)
- Parses command-line arguments
- Validates argument combinations
- Provides help documentation
- Supports multiple operation modes

### 3. Configuration Handler (execution_configuration_handler.py)
- Loads INI configuration files
- Validates required settings
- Provides configuration to modules

### 4. Telegram Connection Manager (telegram_connection_manager.py)
- Manages Telegram API client
- Handles authentication
- Manages session persistence
- Handles rate limiting and errors

### 5. Database Layer (database/)
- **EnhancedDbManager:** Main database orchestrator
- **EnhancedMessageDatabaseManager:** Message storage and retrieval
- **EnhancedUserDatabaseManager:** User profile management
- **TelegramGroupDatabase:** Group metadata storage

### 6. Module System (modules/)
- All modules inherit from `BaseModule`
- Implement `can_activate()` and `run()` methods
- Access shared data and configuration
- Async/await pattern for I/O operations

## Database Architecture

### Multi-Database Strategy

```
DataPath/
├── session/                    # Telegram session files
├── {group_id}/
│   ├── message.db             # Messages for this group
│   ├── user.db                # Users in this group
│   └── media/                 # Downloaded media files
├── user_index.db              # Global user index
├── user_profiles.db           # Detailed user profiles
└── analysis/                  # Analysis results
```

### Database Schema

**Group-Specific Databases:**
- Messages table (with version control)
- Users table
- Media metadata table
- Forwarding relationships
- Reactions data

**Global Databases:**
- User index (basic info)
- User profiles (detailed info with versions)
- Cross-group analysis results

## Module Base Class

All modules inherit from `BaseModule`:

```python
class BaseModule:
    async def can_activate(self, config, args, data) -> bool:
        """Check if module should run"""

    async def run(self, config, args, data) -> None:
        """Execute module logic"""
```

**Parameters:**
- `config`: ConfigParser with settings
- `args`: Dictionary of CLI arguments
- `data`: Shared data dictionary (contains Telegram client, results, etc.)

## Data Flow

```
CLI Arguments
    ↓
InputArgsHandler (parse & validate)
    ↓
ExecutionConfigurationHandler (load config)
    ↓
TelegramConnector (authenticate)
    ↓
Data Extraction Modules
    ├─> Groups/Members
    ├─> Messages
    ├─> Media
    └─> User Profiles
    ↓
Database Storage (SQLAlchemy ORM)
    ↓
Analysis Modules
    ├─> URL Analysis
    ├─> Forwarding Analysis
    ├─> Reaction Analysis
    ├─> Threat Assessment
    └─> Intelligence Extraction
    ↓
Visualization & Reporting
    ├─> Charts/Graphs
    ���─> Network Graphs
    ├─> Maps
    └─> HTML/PDF Reports
    ↓
Export Formats
    ├─> HTML
    ├─> Text
    ├─> Gephi
    └─> Telegram
```

## Async/Await Pattern

All I/O operations use async/await:

```python
async def run(self, config, args, data):
    client = data['telegram_client']

    # Async message fetching
    async for message in client.iter_messages(group_id):
        await self.process_message(message)

    # Concurrent operations
    tasks = [
        self.scrape_user(user_id)
        for user_id in user_ids
    ]
    await asyncio.gather(*tasks)
```

## Error Handling

- Try-catch blocks in module execution
- Graceful degradation on API errors
- Rate limit handling with exponential backoff
- Comprehensive logging at all levels
- Database transaction rollback on errors

## Performance Optimizations

1. **WAL Mode:** Concurrent read/write operations
2. **Connection Pooling:** Reuse database connections
3. **Batch Processing:** Process messages in batches
4. **Caching:** Cache user profiles and group metadata
5. **Async Operations:** Concurrent API calls
6. **Indexing:** Database indexes on frequently queried fields

---

**Next:** [Core Modules](02_CORE_MODULES.md)
