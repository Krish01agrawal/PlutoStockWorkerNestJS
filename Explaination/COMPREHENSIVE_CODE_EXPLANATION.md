# Pluto Stock Worker - Comprehensive Code Explanation

## Table of Contents
1. [Overview](#overview)
2. [Architecture](#architecture)
3. [File-by-File Deep Dive](#file-by-file-deep-dive)
4. [Data Flow](#data-flow)
5. [Key Concepts](#key-concepts)
6. [Configuration](#configuration)

---

## Overview

**Pluto Stock Worker** is a Python-based microservice designed to handle all stock-related operations for the Pluto Money platform. It's built using:
- **Python 3.10.12** (recommended)
- **Async/Await** patterns for high concurrency
- **MongoDB** for persistent storage
- **Redis** for caching and pub/sub
- **RabbitMQ** for message queuing
- **TwelveData API** for real-time stock data

The system consists of **three main worker types**:
1. **Publisher** - Receives data from websocket and publishes to queues
2. **Subscriber** - Consumes messages and updates databases
3. **Poller** - Polls API at regular intervals as a backup mechanism

---

## Architecture

### High-Level Flow

```
┌─────────────────┐
│  TwelveData API │
│   (Websocket)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐      ┌──────────────┐
│    Publisher     │─────▶│  RabbitMQ    │
│  (Websocket)     │      │  Queue #1    │
└─────────────────┘      └──────┬───────┘
         │                       │
         │                       ▼
         │              ┌─────────────────┐
         │              │   Subscriber    │
         │              │   (Processes)    │
         │              └────────┬────────┘
         │                       │
         │                       ▼
         │              ┌─────────────────┐
         │              │    MongoDB       │
         │              │   (Persistence)  │
         │              └─────────────────┘
         │
         ▼
┌─────────────────┐
│     Redis       │◀─────┐
│   (Cache/Pub)   │      │
└─────────────────┘      │
         │                │
         │                │
         ▼                │
┌─────────────────┐       │
│    Poller       │       │
│  (API Polling)  │───────┘
└─────────────────┘
```

### Three Worker Types Explained

#### 1. Publisher
- **Purpose**: Connects to TwelveData websocket, receives real-time stock price updates
- **Responsibilities**:
  - Maintain websocket connection with heartbeat
  - Batch incoming messages (default: 50 per batch)
  - Publish batches to RabbitMQ Queue #1 (`BULK_STOCK_QUEUE`)
  - Listen to Redis key expiry events
  - Publish cache expiry signals to Queue #2 (`REDIS_CACHING_QUEUE`)
  - Signal poller to start polling at configured intervals

#### 2. Subscriber
- **Purpose**: Consume messages from RabbitMQ and update databases
- **Responsibilities**:
  - Process stock price updates from Queue #1
  - Update MongoDB with new prices and metrics
  - Update Redis cache with stock information
  - Maintain top gainers/losers leaderboards
  - Populate stock overviews in Redis
  - Handle cache expiry events from Queue #2

#### 3. Poller
- **Purpose**: Backup mechanism using HTTP API polling instead of websocket
- **Responsibilities**:
  - Poll TwelveData API at configurable intervals (default: 900 seconds = 15 minutes)
  - Fetch stock data in batches (120 stocks per batch)
  - Update MongoDB with latest prices
  - Pre-cache stocks to Redis during market hours
  - Listen to RabbitMQ for polling triggers

---

## File-by-File Deep Dive

### 1. `stock_worker.py` - Entry Point

**Purpose**: Main entry point that instantiates and runs the appropriate worker type.

**Code Breakdown**:

```python
CONFIGURABLE_DELAY = 900  # 15 minutes in seconds
```
- Global constant defining polling frequency
- Used by all workers for cache expiration and polling intervals

**`main()` function**:
1. Parses command-line argument `--worker-type` (publisher/subscriber/poller)
2. Creates appropriate worker instance with configuration:
   - **Publisher**: Monitors specific Redis keys for expiry
   - **Subscriber**: Maps Redis keys to handler methods
   - **Poller**: Simple delay configuration
3. Runs the worker using `asyncio.run()` or event loop

**Key Points**:
- Uses `argparse` for CLI argument parsing
- Each worker type has different initialization parameters
- Publisher and Subscriber monitor Redis keys but for different purposes

---

### 2. `src/base.py` - Base Class

**Purpose**: Provides common functionality shared by all workers (MongoDB, Redis, logging, utilities).

#### Class: `StockWorkerBase`

**Initialization (`__init__`)**:

```python
def __init__(self, is_publisher: bool, configurable_delay: int, is_poller: bool = False)
```

**Step-by-step initialization**:

1. **Store flags and delay**:
   - `is_publisher`: Determines if this is a publisher instance
   - `configurable_delay`: Polling/cache expiration delay
   - `is_poller`: Special flag for poller (skips some initialization)

2. **Load environment** (`load_environment()`):
   - Reads `ENVIRONMENT.txt` file (contains "production" or "development")
   - Loads corresponding `.env` file (`prod.env` or `dev.env`)
   - Returns colored string for logging

3. **Configure logging** (`configure_logging()`):
   - Sets up root logger with INFO level
   - Uses custom `ISTFormatter` to display timestamps in IST (Indian Standard Time)
   - IST = UTC + 5:30 hours

4. **Initialize MongoDB attributes**:
   - `async_mongo_client`: Async MongoDB client (Motor)
   - Collections: `stocks`, `indices`, `nse_stock_prices`, `forex_currencies`
   - `stocks_list`: In-memory list of all stocks (loaded from MongoDB)

5. **Initialize Redis connection pool**:
   - Creates connection pool from `REDIS_HOST:REDIS_PORT`
   - Max connections: 125 (configurable via env)
   - `decode_responses=True`: Automatically decode bytes to strings

6. **Queue names from environment**:
   - `redis_caching_queue_name`: Queue for cache expiry events
   - `api_polling_queue_name`: Queue for polling triggers
   - `bulk_stock_price_queue_name`: Queue for stock price batches

7. **Timezone configuration**:
   - `ist_timezone`: ZoneInfo for "Asia/Kolkata"
   - `ist_offset`: timedelta(hours=5, minutes=30)

8. **Conditional initialization** (if not poller):
   - WebSocket URL for TwelveData
   - Redis semaphore for connection limiting
   - Batch sizes for producer and bulk writes
   - Lists for indices and forex currencies
   - Redis pub/sub channel name

#### Key Methods:

**`load_environment()`**:
- Reads `ENVIRONMENT.txt` to determine mode
- Loads appropriate `.env` file using `python-dotenv`
- Exits if invalid mode

**`configure_logging()`**:
- Sets up logging with custom IST formatter
- All timestamps displayed in IST for Indian market context

**`ISTFormatter` (nested class)**:
- Custom logging formatter
- `formatTime()`: Converts UTC timestamps to IST before formatting
- Ensures all logs show Indian market time

**`initialize_mongo(is_poller=False)`**:
- Creates `AsyncIOMotorClient` with connection pool
- Pool size: 50 for publisher, configurable for others
- Sets up all collection references
- Loads data lists: stocks, indices, forex (if not poller)

**`get_stocks_list()`**:
- Queries MongoDB for all NSE stocks
- Excludes metadata fields (createdAt, modifiedAt, etc.)
- Validates each document using `StockDoc` Pydantic model
- Returns list of validated `StockDoc` objects

**`get_forex_currencies()`**:
- Fetches all forex currency documents
- Returns list of dictionaries

**`get_indices_list()`**:
- Fetches index symbols and exchanges
- Returns dict: `{twelveDataSymbol: exchange}`

**`get_redis_connection()`**:
- Async context manager for Redis connections
- Gets connection from pool
- Automatically closes on exit

**`init_redis()`**:
- Initializes persistent Redis client instance
- Stored in `self.redis_client` for reuse

**`is_market_hours()`**:
- Checks if current time is within NSE trading hours
- Market hours: Monday-Friday, 09:15-15:30 IST
- Returns `True` if market is open, `False` otherwise

---

### 3. `src/publisher.py` - Publisher Worker

**Purpose**: Connect to websocket, receive stock data, batch and publish to RabbitMQ.

#### Class: `StockWorkerPublisher`

**Initialization**:
- Extends `StockWorkerBase`
- `monitored_redis_keys`: Set of Redis keys to monitor for expiry
- Default keys monitored:
  - `stocks:overview:populated:all`
  - `stock_leaderboards:NSE:top_gainers`
  - `stock_leaderboards:NSE:top_losers`

#### Key Methods:

**`send_heartbeat(ws, heartbeat_message, interval=None)`**:
- Sends heartbeat messages to websocket to keep connection alive
- If `interval` provided: sends heartbeat every N seconds in infinite loop
- If `interval` is None: sends single heartbeat
- Handles exceptions and breaks loop on error

**`process_message(message, message_list, channel)`**:
- Accumulates incoming websocket messages into `message_list`
- Checks timestamp delay (warns if > 60 seconds old)
- When batch size reached (`producer_batch_size`, default 50):
  - Creates batch from first N messages
  - Removes processed messages from list
  - Publishes to RabbitMQ with persistent delivery mode
  - Logs publication

**`listen_for_redis_expiry(channel)`**:
- Subscribes to Redis key expiry events
- Configures Redis: `notify-keyspace-events = "Ex"` (expiry events)
- Subscribes to `__keyevent@0__:expired` channel
- When monitored key expires during market hours:
  - Creates unique message: `{"event": "key_expired", "key": expired_key}`
  - Publishes to `redis_caching_queue_name` (Queue #2)
  - Signals subscriber to repopulate cache

**`connect_websocket(subscription_message, channel)`**:
- **Main websocket connection logic**:
  1. Initializes empty `message_list` for batching
  2. Starts Redis expiry listener as background task
  3. Implements reconnection logic with exponential backoff:
     - Initial delay: 1 second
     - Max delay: 5 seconds
     - Tracks consecutive failures
  4. **Connection loop**:
     - Attempts websocket connection
     - Sends subscription message
     - Starts heartbeat task (every 10 seconds)
     - **Message processing loop**:
       - Receives messages
       - Handles `subscribe-status` with failures
       - Ignores heartbeat messages
       - Processes price messages via `process_message()`
       - Small sleep (0.01s) to prevent CPU spinning
     - On error: cancels heartbeat, publishes remaining messages
  5. **Reconnection strategy**:
     - After failures: waits with backoff
     - Logs reconnection attempts

**`signal_polling(channel)`**:
- Background task that signals poller to start polling
- During market hours: sends `{"action": "start_polling_stocks"}` to `api_polling_queue_name`
- Waits `configurable_delay` seconds between signals
- Outside market hours: sleeps 5 minutes

**`check_timestamp_delay(message_data)`**:
- Checks if message timestamp is delayed
- Calculates time difference between current UTC and message timestamp
- If delay > 60 seconds: logs warning with delay details
- Returns: `(is_delayed: bool, delay_seconds: float)`

**`run()`**:
- **Main entry point**:
  1. Logs startup with server mode
  2. Initializes MongoDB and Redis
  3. Builds subscription message:
     - Includes all indices (with exchange)
     - Includes all forex currencies
  4. Connects to RabbitMQ
  5. Declares three queues (durable):
     - `bulk_stock_price_queue_name`
     - `redis_caching_queue_name`
     - `api_polling_queue_name`
  6. Starts two concurrent tasks:
     - `connect_websocket()`: WebSocket connection and message processing
     - `signal_polling()`: Periodic polling signals
  7. Waits for both tasks with `asyncio.gather()`

---

### 4. `src/subscriber.py` - Subscriber Worker

**Purpose**: Consume messages from RabbitMQ, update MongoDB and Redis.

#### Class: `StockWorkerSubscriber`

**Initialization**:
- Extends `StockWorkerBase`
- **Subscriber-specific attributes**:
  - `stocks_bulk_write_jobs`: List of MongoDB `UpdateOne` operations
  - `forex_bulk_write_jobs`: List of forex update operations
  - `top_gainers`: In-memory list of top 30 gainers
  - `top_losers`: In-memory list of top 30 losers
  - `not_available`: Set of symbols not found in system
  - `top_gainers_lock`: Async lock for thread-safe gainers updates
  - `top_losers_lock`: Async lock for thread-safe losers updates
  - `stocks_symbols`: Set of all stock symbols (for fast lookup)
  - `forex_symbols`: Set of all forex symbols
  - `monitored_redis_keys`: Dict mapping Redis keys to handler method names

#### Key Methods:

**`update_redis_leaderboard_from_local_stocks(persistent=False)`**:
- Updates Redis leaderboards from in-memory top gainers/losers lists
- **Process**:
  1. Acquires both locks (fixed order to prevent deadlock)
  2. Deep copies lists to avoid race conditions
  3. Checks if data exists; if persistent, retries
  4. During market hours:
     - Uses Lua script for atomic Redis update
     - Deletes existing leaderboard
     - Adds new entries as sorted set (score = percentage change)
     - Trims to exactly 30 members
     - Sets 30-second expiration
  5. Updates both gainers and losers leaderboards
- **Lua script benefits**: Atomic operation, prevents race conditions

**`update_redis_leaderboard_from_db(persistent=False)`**:
- Queries MongoDB for current top gainers/losers
- **Process**:
  1. Creates compound index if not exists: `(exchange, percChange)`
  2. Waits for market hours (unless persistent)
  3. **MongoDB aggregation pipelines**:
     - **Gainers**: Match NSE stocks, sort by `percChange` DESC, limit 30
     - **Losers**: Match NSE stocks, sort by `percChange` ASC, limit 30
  4. Projects only needed fields (ticker, name, price, etc.)
  5. Uses Lua script to atomically update Redis sorted sets
  6. Sets TTL: `configurable_delay` during market hours, 3 hours otherwise

**`update_stock_info_to_redis()`**:
- Continuously updates Redis cache for all stocks
- **Process**:
  - During market hours: iterates through all stocks
  - Calls `add_stock_to_redis()` and `add_realtime_prices_to_redis()`
  - Sleeps 5 seconds between stocks
  - After full cycle: sleeps 5 minutes
  - Outside market hours: sleeps 5 minutes

**`populate_stock_overviews(persistent=False)`**:
- Populates Redis with stock overview data using distributed lock
- **Process**:
  1. Defines keys:
     - `stocks:sorted:alphabetical:all`: Sorted set of ticker symbols
     - `stocks:overview:populated:all`: Flag indicating population complete
  2. Checks if data already exists
  3. If not: acquires distributed lock and populates
  4. Uses `_populate_redis_stock_data_with_lock()` for thread safety

**`_populate_redis_stock_data_with_lock(...)`**:
- Helper using distributed Redis lock
- **Lock mechanism**:
  1. Generates unique lock value (UUID)
  2. Tries to acquire lock: `SET lock_key lock_value NX EX timeout`
  3. If lock held: waits and checks if data populated by another process
  4. If acquired: checks again if data exists (double-check)
  5. Populates data atomically
  6. Releases lock using Lua script (only if value matches)

**`_populate_redis_stock_data_atomically(...)`**:
- **Complex Lua script** that atomically populates all stock data:
  1. Checks if flag exists (already populated)
  2. Deletes existing sorted set
  3. For each stock:
     - Adds to sorted set (score = alphabetical index)
     - Creates hash: `stocks:overview:{tickerSymbol}`
     - Sets all stock fields in hash
     - Sets expiration on hash
  4. Sets expiration on sorted set (24 hours)
  5. Sets population flag with expiration
- **Atomicity**: Either all stocks populated or none (transaction-like)

**`add_stock_to_redis(ticker_symbol)`**:
- Caches single stock's static info as Redis hash
- **Process**:
  1. Finds stock in `stocks_list`
  2. Converts to dict, excludes `realtimePrices`
  3. Uses Redis pipeline (transaction):
     - `HSET`: Sets hash with all fields
     - `EXPIRE`: Sets expiration
  4. All values converted to strings (Redis requirement)

**`add_realtime_prices_to_redis(ticker_symbol)`**:
- Caches real-time price history as Redis sorted set
- **Process**:
  1. Gets stock's `realtimePrices` dict
  2. Converts timestamps to Unix timestamps (for sorted set scores)
  3. Uses `ZADD` to add prices with timestamp scores
  4. Sets expiration

**`handle_message(message_data)`**:
- **Main message dispatcher**:
  1. **Key expiry events**:
     - If `event == "key_expired"` and key in monitored keys
     - Dynamically calls handler method using `eval()`
     - Creates async task to execute handler
  2. **Price events** (`event == "price"`):
     - **Stocks**: Updates MongoDB, in-memory list, calls `update_stock()`
     - **Indices**: Updates MongoDB index collection
     - **Forex**: Updates MongoDB forex collection
     - Batches MongoDB writes (bulk write when batch size reached)
  3. **Subscribe status**: Logs failed subscriptions
  4. **Heartbeat**: Logs server status

**`update_stock(symbol)`**:
- **Comprehensive stock metric calculation**:
  1. Finds stock in `stocks_list`
  2. Calculates:
     - `absChange`: Current price - previous close
     - `percChange`: Percentage change
     - `allTimeHigh/Low`: Updates if current price exceeds
     - `oneWeekAbsChange/PercChange`: Change from 1 week ago
     - `24hHigh/Low`: From `realtimePrices` dict
     - `1hAbsChange/PercChange`: Change over last hour
  3. Updates in-memory stock object
  4. Updates top gainers/losers lists
  5. Queues MongoDB update operation

**`get_one_hour_change(price_data, current_price)`**:
- Calculates 1-hour price change
- **Process**:
  1. Parses timestamp strings to datetime objects (UTC)
  2. Filters prices within last hour
  3. Gets earliest price in last hour
  4. Calculates absolute and percentage change
  5. Returns `(abs_change, perc_change)` or `(None, None)`

**`get_24h_high_low(price_data)`**:
- Simple function: returns `(max(prices), min(prices))`
- Handles empty dict and type errors

**`update_top_stocks(stock, perc_change, is_gainers)`**:
- Thread-safe update of top gainers/losers
- **Process**:
  1. Chooses appropriate list and lock
  2. Acquires lock
  3. Converts list to dict for O(1) lookup
  4. Updates or adds stock entry
  5. Sorts by percentage change
  6. Limits to top 30
  7. Updates global list

**`process_queue(channel, queue_name)`**:
- Consumes messages from RabbitMQ queue
- **Process**:
  1. Sets QoS: `prefetch_count=1` (one message at a time)
  2. Declares queue (durable)
  3. Iterates through messages
  4. Calls `on_message()` to process
  5. Acknowledges on success
  6. Rejects and requeues on error

**`on_message(message)`**:
- Decodes message body (JSON)
- Iterates through batch of messages
- Calls `handle_message()` for each

**`run()`**:
- **Main entry point**:
  1. Initializes MongoDB and Redis
  2. Converts indices list to set for fast lookup
  3. Starts background tasks:
     - `update_redis_leaderboard_from_db(persistent=True)`: Continuously updates leaderboards
     - `populate_stock_overviews(persistent=True)`: Populates stock overviews
  4. Connects to RabbitMQ
  5. Creates two concurrent queue processors:
     - `bulk_stock_price_queue_name`: Stock price updates
     - `redis_caching_queue_name`: Cache expiry events
  6. Runs both with `asyncio.gather()`

---

### 5. `src/poller.py` - Poller Worker

**Purpose**: Backup mechanism using HTTP API polling instead of websocket.

#### Class: `StockPoller`

**Initialization**:
- Extends `StockWorkerBase` with `is_poller=True`
- **Poller-specific attributes**:
  - `stocks_bulk_write_jobs`: List of MongoDB update operations
  - `api_request_timeout`: 60 seconds
  - `api_rate_limit_delay`: 1 second between requests
  - `stock_tickers`: List of all stock ticker symbols (extracted from stocks_list)

#### Key Methods:

**`poll_stocks_via_API()`**:
- **Main polling method**:
  1. Logs start of polling
  2. Gets current date string for API query
  3. Processes stocks in batches of 120
  4. **For each batch**:
     - **Retry logic** (max 3 retries):
       - Constructs API URL with batch of symbols
       - Makes HTTP GET request with timeout
       - **On success**:
         - Parses JSON response
         - Processes each stock's price data
         - Calls `update_stock()` for each
         - Tracks missing stocks
       - **On error**: Waits until next minute boundary before retry
     - Moves to next batch
  5. Performs final database update
  6. Logs all missing stocks

**`update_database()`**:
- Executes queued MongoDB bulk write operations
- Clears queue after successful write
- Logs errors

**`update_stock(symbol, realtime_prices, latest_price)`**:
- **Similar to subscriber's `update_stock()` but with different data source**:
  1. Finds stock in `stocks_list`
  2. Updates `realtimePrices` dict and `price`
  3. Calculates all metrics (absChange, percChange, allTimeHigh/Low, etc.)
  4. Queues MongoDB update operation

**`parse_stock_prices(data)`**:
- Parses API response format to internal format
- **Process**:
  1. Loops through price data in reverse (chronological order)
  2. Converts datetime string to ISO 8601 format with UTC timezone
  3. Extracts closing price
  4. Returns dict: `{'YYYY-MM-DDThh:mm:ssZ': price_float}`

**`get_one_hour_change(price_data, current_price)`**:
- Same logic as subscriber's version
- Calculates 1-hour change from price history

**`get_24h_high_low(price_data)`**:
- Same logic as subscriber's version
- Returns max and min prices

**`process_queue(queue, queue_name)`**:
- Consumes messages from RabbitMQ
- Calls `on_message()` for each message
- Acknowledges on success, rejects and requeues on error

**`on_message(message)`**:
- Decodes message and checks `action` field
- If `action == "start_polling_stocks"`: calls `poll_stocks_via_API()`

**`update_stock_info_to_redis()`**:
- Continuously updates Redis cache
- **Process**:
  - During market hours: iterates all stocks, updates cache, sleeps 5 seconds
  - Outside market hours: sleeps 5 minutes

**`add_stock_to_redis(ticker_symbol)`**:
- Same as subscriber's version
- Caches stock static info as Redis hash

**`add_realtime_prices_to_redis(ticker_symbol)`**:
- Same as subscriber's version
- Caches price history as sorted set

**`run()`**:
- **Main entry point**:
  1. Initializes MongoDB and Redis
  2. Extracts stock tickers from stocks_list
  3. Starts background task: `update_stock_info_to_redis()`
  4. Connects to RabbitMQ
  5. Declares and processes `api_polling_queue_name`
  6. Waits for polling trigger messages

---

### 6. `src/models/schema.py` - Data Models

**Purpose**: Pydantic models for type-safe data validation.

#### Type Aliases:

```python
PriceHistory = Dict[StrictStr, StrictFloat]  # {'2025-05-13T07:15:00Z': 973.95}
Number = StrictFloat | StrictInt
```

#### Class: `StockDoc`

**Purpose**: Validates stock documents from MongoDB.

**Fields** (organized by category):

1. **Basic Info**:
   - `name`: Company name
   - `tickerSymbol`: Exchange ticker (e.g., "RELIANCE")
   - `twelveDataSymbol`: TwelveData API symbol
   - `exchange`: Exchange name (e.g., "NSE")
   - `logo`: Optional logo URL

2. **Numerical Metrics**:
   - `prevClose`: Previous day's closing price
   - `allTimeHigh/Low`: Historical extremes
   - `priceOneWeekAgo`: Price 7 days ago
   - `price`: Current price
   - `the24hHigh/Low`: 24-hour high/low (aliased from "24hHigh/Low")
   - `oneHourAbsChange/PercChange`: 1-hour changes (aliased from "1hAbsChange/PercChange")
   - `the24hAbsChange/PercChange`: 24-hour changes
   - `absChange`: Absolute change from prev close
   - `oneWeekAbsChange/PercChange`: 1-week changes
   - `percChange`: Percentage change from prev close
   - `closedAt`: ISO timestamp of last update
   - `volumeTradedLastSession`: Trading volume

3. **Complex Data Structures**:
   - `realtimePrices`: Dict of timestamp -> price (default: empty dict)
   - `profile`: Company profile data
   - `balanceSheet`: Financial statements
   - `incomeStatement`: Income data
   - `cashFlow`: Cash flow data
   - `dividends`: Dividend history
   - `earnings`: Earnings data
   - `revenue`: Revenue data
   - `statistics`: Various statistics
   - `priceTarget`: Analyst price targets
   - `recommendations`: Analyst recommendations
   - `seasonals`: Seasonal patterns
   - `indices`: List of indices stock belongs to
   - `industries`: Industry classifications
   - `analystRatings`: Analyst ratings
   - `earningsEstimate`: Earnings estimates

**Model Configuration**:
- `populate_by_name=True`: Allows both field names and aliases
- `extra="allow"`: Allows extra fields not defined in model
- `str_strip_whitespace=True`: Strips whitespace from strings

**Why Pydantic?**:
- Type validation at runtime
- Automatic conversion of types
- Clear error messages
- Prevents invalid data from entering system

---

### 7. Shell Scripts

#### `publisher.sh`:
```bash
#!/bin/bash
source env/bin/activate
python stock_worker.py --worker-type=publisher
```
- Activates virtual environment
- Runs publisher worker

#### `subscriber.sh`:
```bash
#!/bin/bash
source env/bin/activate
python stock_worker.py --worker-type=subscriber
```
- Activates virtual environment
- Runs subscriber worker

#### `poller.sh`:
```bash
#!/bin/bash
source env/bin/activate
python stock_worker.py --worker-type=poller
```
- Activates virtual environment
- Runs poller worker

**Usage**: Make executable with `chmod +x` and run directly.

---

### 8. Configuration Files

#### `requirements.txt`:
- Lists all Python dependencies
- Key packages:
  - `aio-pika`: Async RabbitMQ client
  - `aiohttp`: Async HTTP client
  - `aioredis`: Async Redis client
  - `motor`: Async MongoDB driver
  - `pydantic`: Data validation
  - `websockets`: WebSocket client
  - And many more...

#### `mypy.ini`:
- Type checking configuration
- Python 3.10, non-strict mode
- Ignores missing type stubs for third-party libraries
- Pydantic plugin enabled

#### `events.json`:
- Sample stock price event data
- Shows structure of websocket messages
- Contains: event, symbol, currency, exchange, timestamp, price, volume, etc.

#### `ENVIRONMENT.txt`:
- Contains single line: "production" or "development"
- Determines which `.env` file to load

---

## Data Flow

### Complete End-to-End Flow

#### 1. **WebSocket Data Flow** (Primary Path):

```
TwelveData WebSocket
    │
    ▼
Publisher (connects, subscribes)
    │
    ├─► Batches messages (50 per batch)
    │
    ▼
RabbitMQ Queue #1 (bulk_stock_price_queue)
    │
    ▼
Subscriber (consumes batch)
    │
    ├─► Updates in-memory stocks_list
    ├─► Calculates metrics (absChange, percChange, etc.)
    ├─► Updates top gainers/losers
    ├─► Queues MongoDB bulk write
    │
    ▼
MongoDB (persistent storage)
    │
    ▼
Subscriber (background task)
    │
    ├─► Updates Redis cache (hash + sorted set)
    └─► Updates leaderboards in Redis
```

#### 2. **Cache Expiry Flow**:

```
Redis Key Expires (e.g., stocks:overview:populated:all)
    │
    ▼
Publisher (listens to Redis pub/sub)
    │
    ├─► Detects expiry of monitored key
    │
    ▼
RabbitMQ Queue #2 (redis_caching_queue)
    │
    ▼
Subscriber (consumes expiry message)
    │
    ├─► Calls handler method (e.g., populate_stock_overviews)
    │
    ▼
Redis (repopulates cache)
```

#### 3. **API Polling Flow** (Backup Path):

```
Publisher (signals poller)
    │
    ├─► Sends message every 15 minutes (during market hours)
    │
    ▼
RabbitMQ Queue #3 (api_polling_queue)
    │
    ▼
Poller (consumes trigger)
    │
    ├─► Polls TwelveData API (120 stocks per batch)
    ├─► Parses response
    ├─► Updates stocks_list
    ├─► Queues MongoDB bulk write
    │
    ▼
MongoDB (persistent storage)
    │
    ▼
Poller (background task)
    │
    └─► Updates Redis cache
```

---

## Key Concepts

### 1. **Batching**

**Why batch?**
- Reduces RabbitMQ overhead (fewer messages)
- Improves MongoDB write performance (bulk operations)
- Better throughput

**Batch sizes**:
- Publisher: 50 messages per batch (configurable via `PRODUCER_BATCH_SIZE`)
- Subscriber MongoDB: Configurable via `STOCKS_BULK_WRITE_BATCH_SIZE`
- Poller API: 120 stocks per API request (hardcoded)

### 2. **Market Hours Detection**

**NSE Trading Hours**:
- Monday to Friday
- 09:15 IST to 15:30 IST
- Outside these hours: market is closed

**Implementation**:
- Uses `is_market_hours()` method
- Converts UTC to IST
- Checks weekday and time range

**Behavior**:
- Publisher: Only monitors Redis expiry during market hours
- Subscriber: Only updates leaderboards during market hours
- Poller: Only caches during market hours

### 3. **Redis Caching Strategy**

**Two types of cache**:

1. **Stock Static Info** (Hash):
   - Key: `{tickerSymbol}`
   - Type: Hash
   - Fields: All stock attributes except `realtimePrices`
   - TTL: `configurable_delay` (15 minutes default)

2. **Real-time Prices** (Sorted Set):
   - Key: `{tickerSymbol}.realtimePrices`
   - Type: Sorted Set
   - Score: Unix timestamp
   - Value: Price
   - TTL: `configurable_delay`

**Why sorted set?**
- Allows range queries by timestamp
- Efficient retrieval of recent prices
- Automatic sorting by time

### 4. **Distributed Locking**

**Problem**: Multiple subscribers might try to populate cache simultaneously.

**Solution**: Redis distributed lock using `SET NX EX`.

**Process**:
1. Generate unique lock value (UUID)
2. Try to acquire: `SET lock_key lock_value NX EX timeout`
3. If acquired: perform operation
4. Release using Lua script (only if value matches)

**Why Lua script for release?**
- Atomic check-and-delete
- Prevents releasing another process's lock

### 5. **Leaderboard Management**

**Two leaderboards**:
- Top Gainers: 30 stocks with highest `percChange`
- Top Losers: 30 stocks with lowest `percChange`

**Storage**:
- Redis Sorted Set
- Score: `percChange`
- Member: JSON string of stock data
- TTL: 30 seconds (during market hours)

**Update sources**:
1. **From local memory**: Updates from in-memory lists (faster, but may be stale)
2. **From database**: Queries MongoDB for fresh data (slower, but accurate)

**Thread safety**:
- Uses `asyncio.Lock` for in-memory lists
- Uses Lua scripts for Redis updates (atomic)

### 6. **Error Handling & Retry Logic**

**Publisher**:
- WebSocket reconnection with exponential backoff
- Heartbeat error handling
- Message processing errors logged

**Subscriber**:
- Message processing errors: reject and requeue
- MongoDB errors: logged, operation skipped
- Redis errors: logged, operation skipped

**Poller**:
- API request retries (max 3 attempts)
- Waits until next minute boundary before retry
- Tracks missing stocks across all batches
- Database write errors: logged

### 7. **Timezone Handling**

**All timestamps in UTC**:
- MongoDB stores UTC
- API returns UTC
- Internal calculations use UTC

**Display in IST**:
- Logs show IST (for Indian market context)
- Conversion: UTC + 5:30 hours

**Market hours check**:
- Converts UTC to IST before checking

### 8. **Async/Await Patterns**

**Why async?**
- High concurrency (thousands of stocks)
- Non-blocking I/O (network, database)
- Efficient resource usage

**Key patterns**:
- `asyncio.gather()`: Run multiple tasks concurrently
- `asyncio.create_task()`: Start background tasks
- `async with`: Context managers for resources
- `async for`: Iterate over async iterators

---

## Configuration

### Environment Variables (from `.env` files)

**MongoDB**:
- `MONGODB_CONN_STRING`: Connection string
- `DB1_NAME`: Database name
- `STOCKS_COLLECTION`: Stocks collection name
- `INDICES_COLLECTION`: Indices collection name
- `NSE_STOCK_PRICES_COLLECTION`: NSE prices collection
- `FOREX_COLLECTION`: Forex collection name
- `MONGODB_MAX_POOL_SIZE`: Connection pool size

**Redis**:
- `REDIS_HOST`: Redis host
- `REDIS_PORT`: Redis port
- `REDIS_MAX_CONNECTIONS`: Max connections in pool
- `REDIS_CHANNEL`: Pub/sub channel name

**RabbitMQ**:
- `RABBIT_MQ_URL`: RabbitMQ connection URL
- `BULK_STOCK_QUEUE`: Queue for stock price batches
- `REDIS_CACHING_QUEUE`: Queue for cache expiry events
- `API_POLLING_QUEUE`: Queue for polling triggers

**TwelveData**:
- `TWELVEDATA_API_KEY`: API key for websocket and HTTP API

**Batch Sizes**:
- `PRODUCER_BATCH_SIZE`: Messages per batch (default: 50)
- `STOCKS_BULK_WRITE_BATCH_SIZE`: MongoDB bulk write size
- `FOREX_BULK_WRITE_BATCH_SIZE`: Forex bulk write size

---

## Summary

**Pluto Stock Worker** is a sophisticated microservice that:

1. **Receives** real-time stock data via websocket (Publisher)
2. **Processes** and **stores** data in MongoDB (Subscriber)
3. **Caches** frequently accessed data in Redis (Subscriber/Poller)
4. **Maintains** leaderboards and overviews (Subscriber)
5. **Provides** backup polling mechanism (Poller)

**Key strengths**:
- High performance (async, batching, caching)
- Fault tolerance (retries, reconnection, error handling)
- Scalability (multiple subscribers, connection pooling)
- Data consistency (distributed locks, atomic operations)
- Real-time updates (websocket + polling backup)

**Use cases**:
- Real-time stock price tracking
- Leaderboard generation
- Stock overview caching
- Historical price storage
- Market data aggregation

---

## Questions & Answers

**Q: Why two mechanisms (websocket + polling)?**
A: Websocket provides real-time data but can have delays. Polling provides fixed latency as backup.

**Q: Why batch messages?**
A: Reduces overhead, improves throughput, better database performance.

**Q: Why use Redis sorted sets for prices?**
A: Allows efficient range queries by timestamp, automatic sorting.

**Q: Why distributed locks?**
A: Prevents multiple subscribers from populating cache simultaneously, ensures consistency.

**Q: Why Pydantic models?**
A: Type safety, validation, clear error messages, prevents invalid data.

**Q: How does market hours detection work?**
A: Converts UTC to IST, checks weekday (Mon-Fri) and time (09:15-15:30).

**Q: What happens if websocket disconnects?**
A: Publisher automatically reconnects with exponential backoff, publishes remaining messages.

**Q: How are leaderboards updated?**
A: Two methods: from in-memory lists (fast) or from MongoDB (accurate). Updated atomically using Lua scripts.

---

**End of Comprehensive Explanation**

