# Connector Hub

The Connector Hub is the centralized management system for all database connections in your ETL pipeline. It serves as the foundation for both source and destination connections, supporting a wide range of database systems with flexible data processing strategies.

## Overview

The Connector Hub allows you to configure and manage connections to various database systems, enabling seamless data integration across your infrastructure. Each connector is designed to work efficiently with its respective database system while providing multiple data processing strategies to suit different use cases.

## Supported Database Systems

Connectors are grouped into the same five categories the Connector Hub itself uses: **SQL**, **NoSQL**, **API**, **File**, and **Warehouse**.

### SQL
- MySQL
- MariaDB
- PostgreSQL
- Microsoft SQL Server
- Oracle Database

### NoSQL
- Redis
- MongoDB
- Elasticsearch
- Cassandra
- RabbitMQ
- ActiveMQ
- Kafka
- Qdrant
- InfluxDB (1.x / 2.x / 3.x)

### API
- REST API
- GraphQL
- SOAP

### File
- CSV
- JSON
- Excel
- Parquet
- Avro
- Fixed Width
- Raw File
- Amazon S3
- Google Cloud Storage
- Azure Data Lake Storage

### Warehouse
- Snowflake
- Amazon Redshift
- Google BigQuery
- Azure Synapse Analytics
- Apache Iceberg
- Delta Lake
- DuckDB

## Database Connectors

## SQL Connectors

### MySQL Connector

MySQL connector provides robust integration with MySQL databases, supporting multiple data capture methods for real-time and batch processing.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Host | Text | localhost | MySQL server hostname or IP address |
| Port | Number | 3306 | MySQL server port number |
| Username | Text | - | Database username for authentication |
| Password | Password | - | Database password for authentication |
| Database | Text | - | Target database name |
| Data Processing Strategy | Dropdown | By Query | Method for capturing data changes |
| Server ID | Number | 1 | Unique server identifier (required for Bin Logs) |

**Data Processing Strategies:**

- **By Query**: Standard SQL query-based data extraction
- **By Bin Logs**: Monitor MySQL binary logs for real-time change detection
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record` (each record carries a `Data` map plus a `Meta` map for engine-internal position/cursor bookkeeping, e.g. CDC resume state)
- **By Write Operation**: Use as destination database with query generation for data insertion

:::note
The Server ID parameter is always required at configuration time regardless of the selected strategy, but it is only functionally used when capturing via "By Bin Logs" — it must be unique across all MySQL replicas.
:::

### MariaDB Connector

MariaDB connector offers the same functionality as MySQL due to their compatibility, with optimizations for MariaDB-specific features.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Host | Text | localhost | MariaDB server hostname or IP address |
| Port | Number | 3306 | MariaDB server port number |
| Username | Text | - | Database username for authentication |
| Password | Password | - | Database password for authentication |
| Database | Text | - | Target database name |
| Data Processing Strategy | Dropdown | By Query | Method for capturing data changes |
| Server ID | Number | 1 | Unique server identifier (required for Bin Logs) |

- **By Query**: Standard SQL query-based data extraction
- **By Bin Logs**: Real-time monitoring of MariaDB binary logs
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record` (each record carries a `Data` map plus a `Meta` map for engine-internal position/cursor bookkeeping, e.g. CDC resume state)
- **By Write Operation**: Use as destination database with query generation for data insertion

### PostgreSQL Connector

PostgreSQL connector leverages advanced PostgreSQL features for efficient data processing and supports SSL connections for secure data transfer.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Host | Text | localhost | PostgreSQL server hostname or IP address |
| Port | Number | 5432 | PostgreSQL server port number |
| Username | Text | postgres | Database username for authentication |
| Password | Password | - | Database password for authentication |
| Database | Text | postgres | Target database name |
| SSL Mode | Dropdown | disable | SSL connection mode |
| Data Processing Strategy | Dropdown | By Query | Method for capturing data changes |
| Connect To Replica | Boolean | false | Connect to read replica (required for WAL) |

**SSL Mode Options:**
- **Disable**: No SSL encryption
- **Require**: SSL encryption required
- **Verify Full**: SSL with full certificate verification

**Data Processing Strategies:**
- **By Query**: Standard SQL query-based data extraction
- **By Notification Channel**: PostgreSQL LISTEN/NOTIFY mechanism
- **By WAL**: Write-Ahead Log monitoring for real-time changes
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record` (each record carries a `Data` map plus a `Meta` map for engine-internal position/cursor bookkeeping, e.g. CDC resume state)
- **By Write Operation**: Use as destination database with query generation for data insertion

:::tip
When using WAL (Write-Ahead Log) processing, ensure the "Connect To Replica" option is enabled for optimal performance and to avoid impacting the primary database.
:::

### Microsoft SQL Server Connector

SQL Server connector provides enterprise-grade integration with Microsoft SQL Server, supporting advanced change tracking features.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Host | Text | localhost | SQL Server hostname or IP address |
| Port | Number | 1433 | SQL Server port number |
| Username | Text | - | Database username for authentication |
| Password | Password | - | Database password for authentication |
| Database | Text | - | Target database name |
| Data Processing Strategy | Dropdown | By Query | Method for capturing data changes |

**Data Processing Strategies:**
- **By Query**: Standard SQL query-based data extraction
- **By Service Broker**: SQL Server Service Broker messaging
- **By Change Data Capture**: Built-in CDC functionality
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record` (each record carries a `Data` map plus a `Meta` map for engine-internal position/cursor bookkeeping, e.g. CDC resume state)
- **By Write Operation**: Use as destination database with query generation for data insertion

:::info
Change Data Capture (CDC) must be enabled at both database and table levels in SQL Server before using the CDC processing strategy.
:::

### Oracle Database Connector

Oracle connector supports enterprise Oracle databases with multiple change detection mechanisms for high-performance data processing.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Host | Text | localhost | Oracle server hostname or IP address |
| Port | Number | 1521 | Oracle listener port number |
| Username | Text | - | Database username for authentication |
| Password | Password | - | Database password for authentication |
| Database | Text | - | Oracle database service name or SID |
| Data Processing Strategy | Dropdown | By Query | Method for capturing data changes |

**Data Processing Strategies:**
- **By Query**: Standard SQL query-based data extraction
- **By Change Data Capture**: Oracle GoldenGate or Streams CDC
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record` (each record carries a `Data` map plus a `Meta` map for engine-internal position/cursor bookkeeping, e.g. CDC resume state)
- **By Write Operation**: Use as destination database with query generation for data insertion

## NoSQL Connectors

### Redis Connector

Redis connector enables integration with Redis key-value stores, supporting various Redis data structures and real-time streaming capabilities.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Host | Text | localhost | Redis server hostname or IP address |
| Port | Number | 6379 | Redis server port number |
| Username | Text | - | Redis username (Redis 6.0+) |
| Password | Password | - | Redis password or AUTH token |
| Database Index | Number | 0 | Redis database index (0-15) |
| Data Processing Strategy | Dropdown | By Keys | Method for data retrieval |

**Data Processing Strategies:**
- **By Keys**: Fetch data for all specified keys and pattern matches.
- **By Streams**: Redis Streams for real-time data processing
- **By Keyspace**: Keyspace notifications for change detection
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record` (each record carries a `Data` map plus a `Meta` map for engine-internal position/cursor bookkeeping, e.g. CDC resume state)
- **By Write Operation**: Use as destination Redis instance with command generation for data storage

:::warning
Keyspace notifications must be enabled in Redis configuration (`notify-keyspace-events`) to use the "By Keyspace" strategy.
:::

### MongoDB Connector

MongoDB connector provides comprehensive integration with MongoDB databases, supporting both standalone and Atlas cloud deployments.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Host | Text | localhost | MongoDB server hostname or IP address |
| Port | Number | 27017 | MongoDB server port number |
| Username | Text | - | MongoDB username for authentication |
| Password | Password | - | MongoDB password for authentication |
| Is Atlas | Boolean | false | Enable for MongoDB Atlas connections |
| Database | Text | - | Target database name |
| Data Processing Strategy | Dropdown | By Query | Method for data retrieval |

:::note
Collection is not part of the connection configuration — it's resolved per query/record on the read or write options instead, since a single connector instance can read from or write to multiple collections within one run.
:::

**Data Processing Strategies:**
- **By Query**: Execute MongoDB query to fetch data for matching documents
- **By Streams**: Change Streams for real-time monitoring
- **By Oplog Trailing**: Operation log tailing for change detection
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record` (each record carries a `Data` map plus a `Meta` map for engine-internal position/cursor bookkeeping, e.g. CDC resume state)
- **By Write Operation**: Use as destination MongoDB with operation generation for document insertion

:::tip
Change Streams require a replica set or sharded cluster configuration. For standalone MongoDB instances, use "By Oplog Trailing" or "By Query" strategies.
:::

### Elasticsearch Connector

Elasticsearch connector enables integration with Elasticsearch clusters for full-text search and analytics workloads.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| URL | Text | - | Elasticsearch cluster URL |
| Username | Text | - | Username for authentication |
| Password | Password | - | Password for authentication |
| Cloud ID | Text | - | Elastic Cloud deployment ID |
| API Key | Text | - | API key for authentication |
| Insecure Skip | Boolean | false | Skip TLS certificate verification |

**Data Processing Strategies:**
- **By Query**: DSL query-based document retrieval
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record` (each record carries a `Data` map plus a `Meta` map for engine-internal position/cursor bookkeeping, e.g. CDC resume state)
- **By Write Operation**: Use as destination with index operation generation for document insertion

### Cassandra Connector

Cassandra connector provides integration with Apache Cassandra clusters for high-throughput, distributed data workloads.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Hosts | List | - | Cassandra node hostnames or IP addresses |
| Port | Number | 9042 | Cassandra native transport port |
| Keyspace | Text | - | Target keyspace name |
| Username | Text | - | Cassandra username for authentication |
| Password | Password | - | Cassandra password for authentication |
| Consistency | Dropdown | quorum | Read/write consistency level |
| Data Center | Text | - | Data center name for DC-aware routing |
| TLS Enabled | Boolean | false | Enable TLS encryption |
| TLS Skip Verify | Boolean | false | Skip TLS certificate verification |

**Data Processing Strategies:**
- **By Query**: CQL query-based row retrieval
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record` (each record carries a `Data` map plus a `Meta` map for engine-internal position/cursor bookkeeping, e.g. CDC resume state)
- **By Write Operation**: Use as destination with CQL generation for row insertion

### RabbitMQ Connector

RabbitMQ connector provides integration with RabbitMQ message brokers for event-driven and streaming data pipelines.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Host | Text | localhost | RabbitMQ server hostname or IP address |
| Port | Number | 5672 | RabbitMQ AMQP port number |
| Username | Text | - | RabbitMQ username for authentication |
| Password | Password | - | RabbitMQ password for authentication |
| VHost | Text | / | Virtual host name |
| Use TLS | Boolean | false | Enable TLS encryption |

**Data Processing Strategies:**
- **By Queue**: Consume messages directly from a named queue in real time
- **By Exchange**: Bind to an exchange (with a routing key/pattern) and consume the resulting queue
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record` (each record carries a `Data` map plus a `Meta` map for engine-internal position/cursor bookkeeping, e.g. CDC resume state)
- **By Write Operation**: Use as destination with message publishing for data delivery

### Kafka Connector

Kafka connector enables integration with Apache Kafka clusters for high-throughput, fault-tolerant streaming data pipelines.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Brokers | List | - | Kafka broker addresses |
| Client ID | Text | - | Kafka client identifier |
| SASL Mechanism | Dropdown | - | SASL auth: PLAIN, SCRAM-SHA-256, SCRAM-SHA-512 |
| SASL Username | Text | - | SASL username |
| SASL Password | Password | - | SASL password |
| TLS Enabled | Boolean | false | Enable TLS encryption |
| TLS Skip Verify | Boolean | false | Skip TLS certificate verification |
| Kafka Version | Text | - | Broker version (e.g. 3.6.0); leave empty for auto-negotiate |

**Data Processing Strategies:**
- **By Topic Subscription**: Join a consumer group and subscribe to one or more topics, letting Kafka handle partition assignment
- **By Topic Assignment**: Explicitly assign specific topic-partitions to consume, bypassing consumer-group rebalancing
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record` (each record carries a `Data` map plus a `Meta` map for engine-internal position/cursor bookkeeping, e.g. CDC resume state)
- **By Write Operation**: Use as destination with message production for data delivery

### Qdrant Connector

Qdrant connector integrates with Qdrant vector collections, supporting scroll, get-by-ID, and vector search as a source, and batched point writes as a destination.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Host | Text | localhost | Qdrant server hostname or IP address |
| Port | Number | 6334 | Qdrant gRPC port number |
| API Key | Password | - | API key for authentication |
| Use TLS | Boolean | false | Enable TLS encryption |
| Skip TLS Verification | Boolean | false | Skip TLS certificate verification (only shown when Use TLS is on) |

**Data Processing Strategies:**
- **By Query**: Scroll through a collection, fetch points by ID, or run a vector search, depending on the query type returned
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record` (each record carries a `Data` map plus a `Meta` map for engine-internal position/cursor bookkeeping)
- **By Write Operation**: Use as destination; each payload upserts, deletes, or updates the payload of one point, batched per collection

### ActiveMQ Connector

ActiveMQ connector (Classic or Artemis) connects over AMQP 1.0, collapsing what RabbitMQ splits into exchange/queue/routing-key into a single address plus a routing type (`queue` or `topic`).

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Host | Text | - | Broker host |
| Port | Number | - | AMQP 1.0 port, usually 5672 |
| Username | Text | - | Broker user |
| Password | Password | - | Password for that user |
| Use TLS | Boolean | false | Connect over AMQPS |

**Data Processing Strategies:**
- **By Address**: One method covers both a queue read and a topic read; which one happens is decided by the routing type on the options returned
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record`
- **By Write Operation**: Use as destination; each payload is sent to the configured address

See the [ActiveMQ connector reference](nosql-activemq.md) for details.

### InfluxDB Connector

InfluxDB connector covers three distinct versions — 1.x, 2.x, and 3.x — each with its own wire client, query language, and connection shape, since no two of them share a client type.

| Version | Query language | Addressing |
|---|---|---|
| 1.x | InfluxQL | Database |
| 2.x | Flux | Organization + Bucket |
| 3.x | SQL (default) or InfluxQL | Database |

**Configuration Parameters (1.x):**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Host | Text | - | Server host |
| Port | Number | - | HTTP API port, usually 8086 |
| Database | Text | - | The one coarse namespace a connection queries or writes against |
| Username | Text | - | - |
| Password | Password | - | - |
| Use TLS | Boolean | false | - |

**Configuration Parameters (2.x):**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Host | Text | - | Server host |
| Port | Number | - | HTTP API port, usually 8086 |
| Token | Password | - | API token, replaces 1.x's username/password |
| Organization | Text | - | The namespace a connection needs to construct a read or write handle |
| Use TLS | Boolean | false | - |

**Configuration Parameters (3.x):**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Host | Text | - | Server host |
| Port | Number | - | HTTP API port, usually 8181 |
| Token | Password | - | API token |
| Database | Text | - | Namespace a connection queries or writes against |
| Use TLS | Boolean | false | - |

**Data Processing Strategies (all three versions):**
- **By Query**: Run one query in the version's query language per pipeline run
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record`
- **By Write Operation**: Use as destination; each payload is written as points (1.x and 3.x in one batch call, 2.x grouped and written per bucket)

See the [InfluxDB connector reference](nosql-influxdb.md) for the full per-version field list and hook interfaces.

## API Connectors

### REST API Connector

REST API connector enables integration with any HTTP/HTTPS API endpoint, supporting multiple authentication schemes.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Base URL | Text | - | Root URL of the API |
| Auth Type | Dropdown | none | Authentication method: none, bearer, basic, api_key, oauth2, oauth2Refresh, custom |
| Token | Text | - | Bearer token (for bearer auth) |
| API Key | Text | - | API key value |
| API Key Header | Text | - | Header name for the API key |
| Client ID | Text | - | OAuth2 client ID |
| Client Secret | Text | - | OAuth2 client secret |
| Refresh Token | Text | - | Stored refresh token (for oauth2Refresh) |
| Token URL | Text | - | OAuth2 token endpoint |
| Scopes | List | - | OAuth2 scopes |
| Username | Text | - | Username (for basic auth) |
| Password | Password | - | Password (for basic auth) |
| TLS Skip Verify | Boolean | false | Skip TLS certificate verification |

**oauth2Refresh** exchanges `Refresh Token` for an access token on the first request and again when it expires, using `Client ID` and `Token URL` (`Client Secret` is sent too, if set). It lives in the shared transport builder used by REST API, GraphQL and SOAP alike.

**Custom Auth Parameters** (when Auth Type is `custom`):

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Token URL | Text | - | Endpoint the connector calls to obtain a token (required) |
| Method | Dropdown | POST | HTTP method used for the token request; empty resolves to `POST` |
| Headers | Map | - | Extra headers sent with the token request, e.g. `Content-Type: application/json` |
| Body | Text | - | Raw request body for the token request |
| Token Path | Text | - | JSONPath into the token response body, e.g. `$.data.accessToken` (required) |
| Expiry Path | Text | - | Optional JSONPath to a seconds-until-expiry field in the token response |
| Token Prefix | Text | Bearer | Prefix applied ahead of the token when set on the outgoing `Authorization` header; empty resolves to `Bearer` |

**Data Processing Strategies:**
- **By Pagination**: Follow page/offset-based pagination across successive requests
- **By Webhook**: Receive records pushed to an inbound webhook endpoint rather than polling
- **By Cursor**: Follow a cursor/token returned by the API to fetch the next page
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record` (each record carries a `Data` map plus a `Meta` map for engine-internal position/cursor bookkeeping, e.g. CDC resume state)
- **By Write Operation**: Use as destination with HTTP request generation for data delivery

### GraphQL Connector

GraphQL connector enables integration with any GraphQL endpoint, running one query per source read (optionally cursor-paged through a `nodes`/`edges` connection) and one mutation per destination write. It shares its connection parameters and auth options with [REST API](#rest-api-connector).

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Endpoint | Text | - | GraphQL endpoint URL |
| Auth Type | Dropdown | none | Authentication method: none, bearer, basic, api_key, oauth2, oauth2Refresh, custom |
| Token | Text | - | Bearer token (for bearer auth) |
| API Key | Text | - | API key value |
| API Key Header | Text | - | Header name for the API key |
| Client ID | Text | - | OAuth2 client ID |
| Client Secret | Text | - | OAuth2 client secret |
| Refresh Token | Text | - | Stored refresh token (for oauth2Refresh) |
| Token URL | Text | - | OAuth2 token endpoint |
| Scopes | List | - | OAuth2 scopes |
| Username | Text | - | Username (for basic auth) |
| Password | Password | - | Password (for basic auth) |
| TLS Skip Verify | Boolean | false | Skip TLS certificate verification |

Custom Auth Parameters are the same as [REST API's](#rest-api-connector), when Auth Type is `custom`.

**Data Processing Strategies:**
- **By Query**: Run a GraphQL query, optionally cursor-paging through the result
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record` (each record carries a `Data` map plus a `Meta` map for engine-internal position/cursor bookkeeping)
- **By Write Operation**: Use as destination; each payload runs one mutation

See the [GraphQL connector reference](graphql.md) for the hook interfaces and how paging and record shapes work.

### SOAP Connector

SOAP connector enables integration with any SOAP 1.1 or 1.2 endpoint, wrapping each call in an envelope and running one request per source read (optionally cursor-paged by substituting a placeholder in the request body) and one request per destination write. It shares its connection parameters and auth options with [REST API](#rest-api-connector).

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Endpoint | Text | - | SOAP endpoint URL |
| SOAP Version | Dropdown | 1.1 | `1.1` or `1.2` |
| Auth Type | Dropdown | none | Authentication method: none, bearer, basic, api_key, oauth2, oauth2Refresh, custom |
| Token | Text | - | Bearer token (for bearer auth) |
| API Key | Text | - | API key value |
| API Key Header | Text | - | Header name for the API key |
| Client ID | Text | - | OAuth2 client ID |
| Client Secret | Text | - | OAuth2 client secret |
| Refresh Token | Text | - | Stored refresh token (for oauth2Refresh) |
| Token URL | Text | - | OAuth2 token endpoint |
| Scopes | List | - | OAuth2 scopes |
| Username | Text | - | Username (for basic auth) |
| Password | Password | - | Password (for basic auth) |
| TLS Skip Verify | Boolean | false | Skip TLS certificate verification |

Custom Auth Parameters are the same as [REST API's](#rest-api-connector), when Auth Type is `custom`.

**Data Processing Strategies:**
- **By Query**: Send a SOAP request body, optionally cursor-paging by re-sending it with an advancing placeholder
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record` (each record carries a `Data` map plus a `Meta` map for engine-internal position/cursor bookkeeping)
- **By Write Operation**: Use as destination; each payload sends one SOAP request

See the [SOAP connector reference](soap.md) for the hook interfaces and how paging and record shapes work.

## File Connectors

File connectors (CSV, JSON, Excel, Parquet, Avro, Fixed Width, Raw File) read from and write to files on disk rather than a database server, so their connection configuration is just a directory path — there is no host, port, or credentials to configure.

**Configuration Parameters (all seven file connectors):**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Directory | Text | - | Directory the connector scans (source) or writes into (destination) |

**Data Processing Strategies (all seven file connectors):**
- **By Full Scan**: Scan matching files in the directory and stream every row/record as a source
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record` (each record carries a `Data` map plus a `Meta` map for engine-internal position/cursor bookkeeping)
- **By Write Operation**: Use as a destination, writing records into files under the configured directory

Each file type has its own set of source-scan and destination-write options (delimiter/header handling for CSV, sheet name for Excel, schema for Parquet/Avro, field positions for Fixed Width, etc.) — see the dedicated page for each file connector for the full option set. Raw File is the exception within the group: it never parses a row, so one record is always one whole file's name and raw bytes, with no delimiter/header/schema options to set. See the [Raw File connector reference](file-rawfile.md).

Object storage (S3, GCS, ADLS) belongs to this same File category in the product — a bucket-prefix scan plays the same role as a directory scan, just over a bucket instead of a directory, with storage credentials instead of a bare path.

### Amazon S3 Connector

S3 connector lists objects under a bucket prefix as a source and writes objects as a destination. It works with Amazon S3 and S3-compatible services such as MinIO.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Region | Text | - | AWS region of the buckets |
| Credentials | Dropdown | Access Key | Access Key, or Instance Role (EC2 / ECS) |
| Access Key ID | Text | - | Required with Access Key |
| Secret Access Key | Password | - | Required with Access Key |
| Role ARN | Text | - | Optional role to assume on top of the credentials |
| Endpoint | Text | - | Optional base URL for S3-compatible services (uses path-style addressing) |
| Data Processing Strategy | Dropdown | By Prefix | Method for capturing data |

**Data Processing Strategies:**
- **By Prefix**: List the objects under a bucket prefix; one record per object (bucket, key, size, last modified). Object contents are not read
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record`
- **By Write Operation**: Use as destination; each payload is uploaded as one object

See the [S3 connector reference](s3.md) for details.

### Google Cloud Storage Connector

GCS connector lists objects under a bucket prefix as a source and writes objects as a destination. It works with Google Cloud Storage and emulators such as fake-gcs-server.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Credentials | Dropdown | Service Account Key | Service Account Key, or Application Default Credentials |
| Credentials JSON | Password | - | Required with Service Account Key: the text of the key |
| Endpoint | Text | - | Optional base URL of an alternative endpoint such as fake-gcs-server |
| Data Processing Strategy | Dropdown | By Prefix | Method for capturing data |

**Data Processing Strategies:**
- **By Prefix**: List the objects under a bucket prefix; one record per object (bucket, name, size, updated). Object contents are not read
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record`
- **By Write Operation**: Use as destination; each payload is uploaded as one object

See the [GCS connector reference](gcs.md) for details.

### Azure Data Lake Storage Connector

ADLS connector lists blobs under a prefix as a source and writes blobs as a destination — a flat Blob-API connector, symmetric with S3 and GCS, with no Gen2/hierarchical-namespace support. It works with Azure Blob Storage and emulators such as Azurite.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Storage Account Name | Text | - | The Azure storage account to reach |
| Authentication | Dropdown | - | Account Key, SAS Token, Service Principal, or Managed Identity |
| Account Key | Password | - | Required with Account Key |
| SAS Token | Password | - | Required with SAS Token |
| Tenant ID | Text | - | Required with Service Principal |
| Client ID | Text | - | Required with Service Principal; optional with Managed Identity |
| Client Secret | Password | - | Required with Service Principal |
| Endpoint | Text | - | Optional base URL of an alternative API endpoint such as Azurite |
| Data Processing Strategy | Dropdown | By Prefix | Method for capturing data |

**Data Processing Strategies:**
- **By Prefix**: List the blobs under a container prefix; one record per blob (container, name, size, last modified). Blob contents are not read
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record`
- **By Write Operation**: Use as destination; each payload is uploaded as one blob

See the [ADLS connector reference](adls.md) for details.

## Warehouse Connectors

### Snowflake Connector

Snowflake connector provides integration with Snowflake's cloud data warehouse, supporting one-shot queries and Snowflake Streams for change tracking as a source, and transactional batched writes as a destination.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Account | Text | - | Snowflake account identifier |
| Username | Text | - | Snowflake username for authentication |
| Database | Text | - | Target database name |
| Schema | Text | - | Target schema name |
| Warehouse | Text | - | Virtual warehouse to run queries on |
| Role | Text | - | Role to assume for the session |
| Password | Password | - | Password (used when Private Key and OAuth Token are both unset) |
| Private Key | Text | - | Base64-encoded PKCS8 RSA private key, for key-pair (JWT) authentication |
| OAuth Token | Text | - | OAuth access token |
| Data Processing Strategy | Dropdown | By Query | Method for capturing data changes |

**Data Processing Strategies:**
- **By Query**: Standard SQL query-based data extraction
- **By Stream**: Read from a Snowflake Stream; the stream's offset only advances once destination writes are confirmed
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record` (each record carries a `Data` map plus a `Meta` map for engine-internal position/cursor bookkeeping)
- **By Write Operation**: Use as destination database with query generation for data insertion

:::note
"By Stream" requires a **Consume Table** — any real table in the same schema — because Snowflake only advances a stream's offset when a transaction that reads it also writes to a table. See the [Snowflake connector reference](dw-snowflake.md#how-stream-consumption-works) for details.
:::

### Amazon Redshift Connector

Redshift connector provides integration with Amazon Redshift clusters and Redshift Serverless workgroups, supporting a single SQL query or a custom fetch as a source, and transactional batched writes as a destination. It connects over the PostgreSQL protocol with a database user and password.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Host | Text | - | Cluster or workgroup endpoint, without the port |
| Port | Number | - | TCP port, usually 5439 |
| Username | Text | - | Database user |
| Password | Password | - | Password for that user |
| Database | Text | - | Database to connect to |
| SSL Mode | Dropdown | - | `disable`, `require`, `verify-ca` or `verify-full` (Redshift expects `require` or stricter) |
| Data Processing Strategy | Dropdown | By Query | Method for capturing data |

**Data Processing Strategies:**
- **By Query**: Run one SQL statement per pipeline run
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record`
- **By Write Operation**: Use as destination database; each batch is written in a single transaction

See the [Redshift connector reference](dw-redshift.md) for the hook interfaces and how Redshift types arrive in records.

### Google BigQuery Connector

BigQuery connector provides integration with Google BigQuery, supporting a single SQL query, a Storage Read API table read, or a custom fetch as a source, and streaming inserts or Cloud Storage load jobs as a destination.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Project ID | Text | - | Google Cloud project that runs the jobs and is billed for them |
| Dataset | Text | - | Dataset the connector writes to by default |
| Location | Text | - | Optional location of query and load jobs, such as `US` or `asia-south1` |
| Credentials | Dropdown | Service Account Key | Service Account Key, or Application Default Credentials |
| Credentials JSON | Password | - | Required with Service Account Key: the text of the key |
| Endpoint | Text | - | Optional base URL of an alternative endpoint such as an emulator |
| Data Processing Strategy | Dropdown | By Query | Method for capturing data |

**Data Processing Strategies:**
- **By Query**: Run one standard SQL statement per pipeline run
- **By Storage API**: Read a table directly through the BigQuery Storage Read API, with optional column selection and row restriction
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record`
- **By Write Operation**: Use as destination; rows are streamed into existing tables, or Cloud Storage files are loaded with a load job

See the [BigQuery connector reference](dw-bigquery.md) for the hook interfaces and how BigQuery types arrive in records.

### Azure Synapse Analytics Connector

Synapse connector (dedicated SQL pools) supports a single SQL query as a source, and transactional batched writes as a destination, the same query-based shape as Snowflake and Redshift. It speaks the same TDS wire protocol as Microsoft SQL Server, so the driver and column conversion are shared with that connector.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Host | Text | - | Dedicated SQL pool endpoint, without the port |
| Port | Number | - | TCP port, usually 1433 |
| Database | Text | - | Database to connect to |
| Authentication | Dropdown | - | SQL Authentication, Service Principal, or Managed Identity |
| Username | Text | - | Required with SQL Authentication |
| Password | Password | - | Password for that user |
| Tenant ID | Text | - | Required with Service Principal |
| Client ID | Text | - | Required with Service Principal; optional with Managed Identity |
| Client Secret | Password | - | Required with Service Principal |
| Trust Server Certificate | Boolean | false | Skips TLS certificate-chain validation; test endpoints only |

**Data Processing Strategies:**
- **By Query**: Run one SQL statement per pipeline run
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record`
- **By Write Operation**: Use as destination database; each batch is written in a single transaction

See the [Synapse connector reference](dw-synapse.md) for the hook interfaces and authentication precedence.

### Apache Iceberg Connector

Iceberg connector has no server of its own: a table is a REST catalog entry backed by Parquet data files and metadata sitting in S3. v1 is append-only, with no row-level update or delete.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Catalog URI | Text | - | Base URL of the Iceberg REST catalog |
| Namespace | Text | - | The one catalog namespace this connection resolves tables against |
| Region | Text | - | AWS region of the bucket the catalog's files live in |
| Access Key ID | Text | - | AWS access key ID |
| Secret Access Key | Password | - | Secret for that access key |
| Role ARN | Text | - | A role to assume on top of the credentials above |
| Endpoint | Text | - | Base URL of an S3-compatible service |
| Use Instance Role | Boolean | false | Resolve S3 credentials from the AWS default chain |
| Auth Token | Password | - | A pre-obtained bearer token for the REST catalog |
| Client ID / Client Secret | Text / Password | - | OAuth2 client-credentials pair for the catalog |

**Data Processing Strategies:**
- **By Query**: Reads a table's current snapshot, or a specific historical one (time-travel read)
- **By CDC**: An incremental, append-only read between two snapshots
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record`
- **By Write Operation**: Use as destination; each flush adds a new Parquet data file and commits it to the catalog

See the [Iceberg connector reference](dw-iceberg.md) for details.

### Delta Lake Connector

Delta Lake connector is, like Iceberg, a table format backed by Parquet data files on object storage rather than a server — but with no catalog service: a table is a self-describing S3 path, with schema and transaction history in its own `_delta_log`. The connection config is exactly S3's storage auth. v1 is append-only and writes unpartitioned tables only.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Region | Text | - | AWS region of the bucket the table's files live in |
| Access Key ID | Text | - | AWS access key ID |
| Secret Access Key | Password | - | Secret for that access key |
| Role ARN | Text | - | A role to assume on top of the credentials above |
| Endpoint | Text | - | Base URL of an S3-compatible service |
| Use Instance Role | Boolean | false | Resolve credentials from the AWS default chain |

**Data Processing Strategies:**
- **By Query**: Reads a table's latest version, or a specific historical version (time-travel read)
- **By CDC**: An incremental, append-only read between two Delta log versions
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record`
- **By Write Operation**: Use as destination; each flush adds a new Parquet data file and commits it to `_delta_log`

See the [Delta Lake connector reference](dw-delta.md) for details.

### DuckDB Connector

DuckDB connector is an in-process, embedded analytical database — there is no server to dial. "Connecting" means opening an in-memory database, a local file, or a hosted MotherDuck database.

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Mode | Dropdown | In-Memory | In-Memory, File, or MotherDuck |
| File Path | Text | - | Required with File mode |
| MotherDuck Database | Text | - | Required with MotherDuck mode |
| MotherDuck Token | Password | - | Optional MotherDuck auth token |
| S3 Instance Role | Boolean | false | Use the runner host's instance role for httpfs S3 access |
| S3 Region | Text | - | Only needed if query text reads `s3://` Parquet/CSV via httpfs |
| S3 Access Key ID | Text | - | Ignored if S3 Instance Role is on |
| S3 Secret Access Key | Password | - | Ignored if S3 Instance Role is on |
| S3 Role ARN | Text | - | Optional — assume this role for S3 access |
| S3 Endpoint | Text | - | Optional — an S3-compatible endpoint other than AWS |

**Data Processing Strategies:**
- **By Query**: Run one SQL statement per pipeline run
- **By Custom Function**: User-implemented data extraction method returning `<-chan *models.Record`
- **By Write Operation**: Use as destination database; each batch is written in a single transaction

DuckDB has no change-data-capture mode; filter in your query and keep the high-water mark in a [checkpoint](checkpoint-hook.md) to load incrementally. See the [DuckDB connector reference](dw-duckdb.md) for details.

## Connection Management

## Tiers: Shared, Staging and Production

Every hub belongs to a **tier**, chosen when it is created and fixed afterwards. The **Hub** screen (**Builder › Hub**) shows the tiers as tabs:

| Tab | Used by | Managed by |
|---|---|---|
| **Shared** | Dev: your runs and draft runs | Anyone with `hub:dev:manage` (Developer and up) |
| **Staging** | Runs in Staging | Holders of `hub:staging:manage` (Release manager) |
| **Production** | Runs in Production, including its schedules | Holders of `hub:production:manage` (Production approver) |

A run only ever uses hubs of its own stage's tier, so staging can never read production data and dev can touch neither. The flow itself names no hub: each stage **binds** its flows to hubs of its own tier. See [Stages](./stages).

Staging and production hubs are changed directly by their owners, with no review. Their passwords are **write-only**: nobody can read one back, and every change is recorded with who changed which fields, never the values. A hub that a flow still uses cannot be deleted.

### Creating a New Connection

1. Open **Builder › Hub** and choose the tab for the tier you are creating a hub for.
2. Choose the add button and pick the database type.
3. Fill in the connection parameters. The tables above list every field of each connector.
4. Choose **Test connection** to check the address, the credentials and access.
5. Save.

### Testing Connections

The test checks that:

- the server can reach the database,
- the credentials are accepted, and
- the database or collection can be opened.

Remember that a **runner** opens the real connection when a job runs. A test from the server proves the credentials; it does not prove that the runner's machine can reach the database. If a run fails to connect while the test passed, check the network path from the runner.
