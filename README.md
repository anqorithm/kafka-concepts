# Kafka Concepts

This document explains the core Kafka pieces and walks you through a quick hands-on spin-up with Docker plus a topic, a producer, and a consumer.

<p align="center">
  <img src="assets/kafka-architecture.svg" alt="High-level Kafka flow diagram showing producers, brokers, and consumer groups" />
  <br />
  <em>Figure 1. High-level Kafka flow with producers sending events to brokers and consumer groups reading partitions.</em>
</p>

<p align="center">
  <img src="assets/kafka-stream.png" alt="Kafka stream-centric architecture showing databases and applications around a Kafka cluster" />
  <br />
  <em>Figure 2. Kafka cluster acting as the central event hub for databases and applications that produce and consume streams.</em>
</p>

## Core concepts

| Piece | Plain meaning |
| --- | --- |
| Broker | One Kafka server; a cluster is just several brokers working together. |
| Topic | Named stream where producers write events and consumers read them. |
| Partition | Slice of a topic for scale and ordering; each record stays ordered inside its partition. |
| Offset | The running number for each record inside a partition, used by consumers to know progress. |
| Producer | Any app that writes events into a topic and chooses which partition to use. |
| Consumer | Any app that reads events; can read everything or share work with other consumers. |
| Consumer group | Named set of consumers that split partitions so each partition goes to only one group member. |
| Replication factor | Number of brokers holding a copy of a partition, giving redundancy and availability. |
| ZooKeeper / Controller | Cluster coordinator that tracks metadata, leaders, and broker health (ZooKeeper for older, KRaft controller for newer). |

## Run Kafka with Docker Compose

1. From this folder run `docker compose up -d`.
2. Wait a few seconds, then check logs if needed: `docker compose logs -f broker`.
3. When you are done: `docker compose down` (this keeps data in the Docker volumes; use `docker compose down -v` to wipe it).

<p align="center">
  <img src="assets/demo/1.png" alt="Terminal screenshot running docker compose up" />
  <br />
  <em>Figure 3. Bringing up Zookeeper and Kafka with `docker compose up -d`.</em>
</p>

<p align="center">
  <img src="assets/demo/2.png" alt="Container logs after starting Kafka" />
  <br />
  <em>Figure 4. Checking broker logs with `docker compose logs -f broker`.</em>
</p>

## Create and list topics

Open a shell inside the Kafka container or use the bundled CLI binaries on your host if you mounted them. To attach to the broker container from your host, run `docker exec -it kafka-concepts-broker-1 bash` and you should see a prompt similar to `[appuser@0788e98da5bd ~]$`.

```bash
$ kafka-topics --list --bootstrap-server localhost:9092
$ kafka-topics --create \
  --topic service-topic \
  --bootstrap-server localhost:9092 \
  --partitions 2 \
  --replication-factor 1
$ kafka-topics --list --bootstrap-server localhost:9092
```

If everything is working you will see `service-topic` in the list.

## Produce and consume messages

1. Start a console consumer to read from the beginning of `service-topic`:

```bash
kafka-console-consumer --topic service-topic \
  --bootstrap-server localhost:9092 \
  --from-beginning
```

You will see every message that was ever written to that topic, including the sample chatty ones like “Hello Bro!!!” and “Is the exam easy?”.

1. In another terminal start a console producer for the same topic:

```bash
kafka-console-producer --topic service-topic --bootstrap-server localhost:9092
```

Type any line and press Enter to send it. The consumer window should show the same lines almost instantly.

1. Stop with `Ctrl+C` when you are done.

<p align="center">
  <img src="assets/demo/3.png" alt="Console consumer reading service-topic from the beginning" />
  <br />
  <em>Figure 5. `kafka-console-producer` pushing new lines into `service-topic`.</em>
</p>

<p align="center">
  <img src="assets/demo/4.png" alt="Console producer writing to service-topic" />
  <br />
  <em>Figure 6. `kafka-console-consumer` reading those lines from `service-topic` in real time.</em>
</p>

That’s all you need for a quick smoke test. Build real apps by hooking your code into the producer and consumer APIs that match your programming language, but the concepts stay the same: topics hold ordered events, producers write, consumers read, and partitions handle scale.

## References

- [Apache Kafka architecture basics](https://kafka.apache.org/documentation/#introduction)
- [Confluent Kafka fundamentals](https://developer.confluent.io/get-started/kafka/)
- [Kafka: a Distributed Messaging System for Log Processing (Jay Kreps et al.)](https://kafka.apache.org/08/documentation/kafka.pdf)
