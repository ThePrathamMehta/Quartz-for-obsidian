

Database is the most important component of the system it makes or breaks the system. Hence it is critical to understand how to scale them. there are mainly two technique to scale the 
database

## Vertical Scaling

In vertical scaling, we increase the resources of the database by adding more CPU, RAM, and disk. This works well when the load can be handled by a single database. However, vertical
scaling has limitations: it can only scale up to a certain point because of hardware constraints, and the database experiences downtime when it is rebooted. So, when a single database
is no longer sufficient to handle our operations, we move to horizontal scaling.

```mermaid
flowchart TB
    subgraph row [" "]
        direction LR
        A[("Small Database<br/>2 CPU · 4 GB RAM")]
        B[("BIG DATABASE<br/>32 CPU · 128 GB RAM")]
        A ==>|"Scale Up"| B
    end

    row ~~~ C["<b>Vertical Scaling</b>"]

    classDef small fill:#dbeafe,stroke:#3b82f6,stroke-width:2px,font-size:12px;
    classDef big fill:#bfdbfe,stroke:#1d4ed8,stroke-width:4px,font-size:22px;
    classDef label fill:none,stroke:none,font-size:20px;

    class A small;
    class B big;
    class C label;
    style row fill:none,stroke:none
```

Horizontal Scaling

In horizontal scaling, rather than increasing the size of the database, we break it into multiple databases. So now we have more than one database. Here, we use techniques like database
replication, Sharding, and partitioning.

```mermaid
flowchart LR
    A[("Database<br/>2 CPU · 4 GB RAM")]

    subgraph scaled [" "]
        direction TB
        B1[("Database 1<br/>2 CPU · 4 GB RAM")]
        B2[("Database 2<br/>2 CPU · 4 GB RAM")]
        B3[("Database 3<br/>2 CPU · 4 GB RAM")]
    end

    A ==>|"Scale Out"| scaled
    scaled ~~~ C["<b>Horizontal Scaling</b>"]

    classDef db fill:#dbeafe,stroke:#3b82f6,stroke-width:2px,font-size:12px;
    classDef label fill:none,stroke:none,font-size:20px;

    class A,B1,B2,B3 db;
    class C label;
    style scaled fill:none,stroke:none
```

Database Replication (in Postgres)

Database replication seems easy. The basic idea is to copy data from one database to another. So now we have two databases: a primary database (which handles write operations) and a
secondary database (which handles read operations). However, there are a lot of things we need to understand, such as synchronous vs. asynchronous replication, logical vs. physical
replication, single-leader vs. multi-leader replication, replication lag, fencing, etc.

```mermaid
flowchart TB
    App["Application"]
    P[("Primary database<br/>Handles writes")]
    S1[("Secondary 1<br/>Handles reads")]
    S2[("Secondary 2<br/>Handles reads")]
    C["<b>Database Replication</b>"]

    App -->|"Writes"| P
    P ==>|"Replication"| S1
    P ==>|"Replication"| S2
    S1 -.->|"Reads"| App
    S2 -.->|"Reads"| App
    S1 ~~~ C
    S2 ~~~ C

    classDef app fill:#f3f4f6,stroke:#6b7280,stroke-width:2px;
    classDef primary fill:#bfdbfe,stroke:#1d4ed8,stroke-width:3px;
    classDef secondary fill:#ccfbf1,stroke:#0f766e,stroke-width:2px;
    classDef label fill:none,stroke:none,font-size:20px;

    class App app;
    class P primary;
    class S1,S2 secondary;
    class C label;
```

How does a primary database send data to the secondary databases?

In replication, the secondary databases have to make a connection to the primary database. Usually, the databases are on different servers. The primary database typically listens on
port 5432 (the PostgreSQL default), so the secondary databases create a TCP connection to it. Once the connection is established, the primary database starts sending data to the
secondary databases.

Primary Database will share the RAW SQL query to the Replicas for an Example:

```sql
CREATE TABLE orders (
    order_id     SERIAL PRIMARY KEY,
    customer_id  INT NOT NULL,
    status       VARCHAR(20) NOT NULL DEFAULT 'pending',
    total_amount NUMERIC(10, 2) NOT NULL,
    created_at   TIMESTAMP NOT NULL DEFAULT NOW()
);
```

There is a problem with queries that use non-deterministic functions like NOW(). The primary database runs the query and creates the order row with its own NOW() value. If the primary
then sends the same query to the secondary database, the secondary runs it with its own NOW(). So the two databases can end up with different values. For example, the primary may store
2026-11-28 14:35:42.123456 while the secondary stores 2026-11-28 14:36:42.123456.

To solve this Problem we can use a method called Statement Based Replication (postges doesn't support that)

Instead of sending SQL queries for replication, we send the exact data changes to the secondary databases. For this, we use something very important called the WAL (write-ahead log).
Whenever a write operation happens in a database, the change is first recorded in the WAL before it is applied to the actual data files. This matters most when the database crashes:
after a crash, the database replays the WAL to bring itself back to its last consistent state.

Raw WAL records with pg_waldump

Run this on the primary's server:

```bash
pg_waldump -p /var/lib/postgresql/16/main/pg_wal 000000010000000000000001
```

The output for one insert looks like this:

```
rmgr: Heap        len (rec/tot): 79/79, tx: 742, lsn: 0/01A3F2B8, prev 0/01A3F280, desc: INSERT off: 3, flags: 0x00, blkref #0: rel 1663/16384/16397 blk 0
rmgr: Transaction len (rec/tot): 34/34, tx: 742, lsn: 0/01A3F308, prev 0/01A3F2B8, desc: COMMIT 2026-11-28 14:35:42.123456 IST
```

As you can see, the WAL record already contains the computed timestamp. So we can send these WAL records directly to the replicas, which solves the data inconsistency problem. This is
called physical replication, where we send the WAL records directly to the replica.

The alternative is logical replication, where we convert the raw WAL records into row-level changes (INSERT, UPDATE, DELETE) and send those to the replicas.

- Physical replication: sends the raw WAL records to the replicas.
- Logical replication: converts the WAL records into row-level changes and sends those to the replicas.

Physical Replication Deep Dive

How a Replica Receive the WAL and apply the changes?

A replica can't follow the primary's new changes until it has the data that already exists on the primary. So a new physical replica usually begins with a base backup, which is a
snapshot of the primary's database files on disk, including the pages that hold the tables and indexes.

After that, the replica replays the WAL to catch up with the primary. As the primary keeps producing new WAL records, it sends them to the replica over a live connection, and the
replica applies them one by one to stay current. This continuous process is known as streaming replication.

To keep track of its progress, the replica needs a way to identify positions in the WAL .that's where the LSN (Log Sequence Number) is Used

In the Above Example of the WAL Record you can see the LSN. by comparing the primary current LSN and the LSN of the replica it has replayed up to. you can tell how far behind the
replicas is (this is called Replica Lag).

In PostgreSQL streaming replication, the replica starts by connecting to the primary and telling it the latest LSN (log sequence number) it has. From this, the primary can work out how
far behind the replica is.

1. If the replica's LSN already matches the primary's, the two are in sync, and the primary has nothing to send at that moment.
2. If the replica's LSN is behind, the primary sends all the WAL data from that point onward. The replica takes in this data and writes it straight into its own WAL.

While the primary keeps accepting writes from clients and adding them to its WAL, it continues to stream the new WAL records to its replicas. The replicas, in turn, regularly tell the
primary which LSN they have reached.

Every time a replica receives WAL records from the primary, it does two things:

1. Store the WAL data in its own WAL, so the data is durable and survives a restart.
2. Replay the WAL data, which means applying the changes the records describe to the replica's own database pages.

```mermaid
flowchart LR
    Client["Client"]

    subgraph P ["Primary database"]
        PW["WAL<br/>Appends every write"]
        PD[("Data pages")]
        PW --> PD
    end

    subgraph R ["Replica"]
        RW["WAL<br/>Durable copy"]
        RD[("Data pages<br/>Replays the WAL")]
        RW --> RD
    end

    Client -->|"Writes"| PW
    PW ==>|"Streams WAL"| RW
    RW -.->|"Sends LSN"| PW
```

But there's another problem we haven't considered yet. The primary can't keep its WAL around forever. At some point, it needs to clean up its old WAL data, so how do we prevent it from
removing WAL that a replica still needs?

In Postgres, this is solved using something called replication slots. A replication slot keeps track of which WAL data a replica still needs and prevents the primary from removing it.
This does introduce another problem though. If a replica goes offline for an extended period of time, the WAL on the primary can keep accumulating until it runs out of disk space.

Hands-on Example with Docker

Enough of Theory Part. Let's Create an example of a Replication (you can install Postgres in your machine I will use docker for performing Replication, you can install Docker Desktop
from this link https://docs.docker.com/get-docker/).

1. Create a network

```bash
docker network create pg-net
```

This creates a private virtual network called pg-net. Containers on the same user-defined network can reach each other by container name. That is why the replica can later connect to
the primary using pg-primary as the hostname instead of an IP address.

2. Start the primary

```bash
docker run -d --name pg-primary \
    --network pg-net \
    -e POSTGRES_PASSWORD=secret \
    -p 5432:5432 \
    -v pg-primary-data:/var/lib/postgresql/data \
    postgres:16 \
    -c wal_level=replica \
    -c max_wal_senders=10 \
    -c max_replication_slots=10
```

Docker options (before the image name):

- -d runs the container in the background.
- --name pg-primary gives the container a fixed name.
- --network pg-net attaches it to the network from step 1.
- -e POSTGRES_PASSWORD=secret sets the password for the postgres superuser. The image requires this.
- -p 5432:5432 maps the container's port 5432 to port 5432 on your machine.
- -v pg-primary-data:/var/lib/postgresql/data stores the database files in a named volume, so the data survives if the container is removed.
- postgres:16 is the image. Pinning version 16 matters, because newer major versions of the image changed the data directory path, and the volume paths in this guide would no longer
  match.

PostgreSQL settings (after the image name, passed to the server):

- wal_level=replica makes PostgreSQL write enough information into the WAL to support replication.
- max_wal_senders=10 is the maximum number of connections that can stream WAL to replicas.
- max_replication_slots=10 is the maximum number of replication slots

3. Create a replication user and allow it to connect

```bash
docker exec pg-primary psql -U postgres -c \
    "CREATE USER replicator WITH REPLICATION ENCRYPTED PASSWORD 'replpass';"

docker exec pg-primary bash -c \
    "echo 'host replication replicator all scram-sha-256' >> /var/lib/postgresql/data/pg_hba.conf"

docker exec pg-primary psql -U postgres -c "SELECT pg_reload_conf();"
```

The pg_hba.conf line is needed because the default rule host all all all does not cover replication connections.

4. Take a base backup for the replica

```bash
docker run --rm --user postgres \
    --network pg-net \
    -e PGPASSWORD=replpass \
    -v pg-replica-data:/var/lib/postgresql/data \
    postgres:16 \
    pg_basebackup -h pg-primary -U replicator \
    -D /var/lib/postgresql/data \
    -Fp -Xs -P -R -C -S replica1_slot
```

