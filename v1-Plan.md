# v1 Plan

The reception to `topicctl` has been very positive so far, but we've gotten feedback that there are a number of missing features that are preventing users from adopting the tool or using it to its full potential.

The purpose of this document is to describe these missing features and a plan for addressing them. Once these are implemented, we can graduate `topicctl` from its current, v0 status to a more widely adoptable v1!

*Note:* See the [v1 branch](https://github.com/segmentio/topicctl/pull/32) for our latest progress.

## Missing Features

### Remove ZK Requirement

Currently, `topicctl` depends on ZooKeeper (ZK) for almost all administrative functionality, i.e. any task that's not directly related to fetching messages. This includes getting information about brokers and topics, updating partition assignments, and running leader elections.

This works, but has a few downsides:

1. ZK will be removed from Kafka in a future version; see [KIP-500](https://cwiki.apache.org/confluence/display/KAFKA/KIP-500%3A+Replace+ZooKeeper+with+a+Self-Managed+Metadata+Quorum) for details.
2. Some commercial Kafka offerings such as [Confluent Cloud](https://www.confluent.io/confluent-cloud/) don't expose ZK to users at all
3. Implementing fine-grained access control for ZK is a pain; it's much easier from a security standpoint to just block most access to it

The highest priority for v1 is removing this dependency and support doing all `topicctl` administrative actions through broker APIs for newer cluster versions.

We should continue to support the old, ZK-based access to keep the tool compatible with older cluster versions. However, newer features like ACLs might only be implemented in the ZK-free client.

### Support TLS

We need to support TLS (referred to by the older term "SSL" in some Kafka documentation) on `topicctl` connections to brokers. Currently, we only support unencrypted communication, which isn't great from a security standpoint and prevents adoption by some users.

### Support ACLs

Kafka exposes a [fairly rich API](https://docs.confluent.io/current/kafka/authorization.html) for configuring who can do what in the cluster. It would be nice if `topicctl` supported configuring these authorization rules in the existing YAML configs or perhaps in a separate set of configs (design TBD). 

## Rough Plan

#### Step 1: Update kafka-go to support missing APIs

We currently use [kafka-go](https://github.com/segmentio/kafka-go) for all broker communication. While this supports some administrative actions (e.g., listing info about topics), there are a number of Kafka APIs that are missing. As a prerequisite for replacing ZK, we need to expand kafka-go to support these missing APIs. 

See the section below for more details.

#### Step 2: Create alternative admin client implementation

Once kafka-go supports all of the APIs we'll need, we can create an alternative implementation of [`admin.Client`](https://github.com/segmentio/topicctl/blob/master/pkg/admin/client.go#L43) that doesn't depend on ZK. We can use a go interface for this client (currently it's just a `struct`) and allow users to switch between the implementations via upstream configuration.

#### Step 3: Add TLS, ACLs and other missing features

The final step is to add the missing security features on top of the new client implementation. kafka-go already supports TLS, so this part shouldn't be too hard. Supporting ACLs should also be straightforward provided that the underlying APIs have already been added into kafka-go.


## Details: kafka-go APIs

The following table lists the administrative functionality exposed by the current, ZK-based `admin.Client` along with notes on whether kafka-go exposes the associated broker APIs.

| Admin function  | Supported? |  Notes |
|---|---|---|
| `GetBrokers`  | partial  | Supports fetching basic metadata, but need to get configs too (via `DescribeConfigs`) |
|  `GetTopics` | partial  | Supports fetching basic metadata, but need to get configs too (via `DescribeConfigs`)  |
| `UpdateTopicConfig`  | no  | Can use the new `IncrementalAlterConfigs` API |
| `UpdateBrokerConfig` | no | Can use the new `IncrementalAlterConfigs` API |
| `AssignPartitions` | no | Can use `AlterPartitionReassignments` API (?) |
| `AddPartitions` | no | Can use `CreatePartitions` API |
| `RunLeaderElection` | no | Can use `ElectLeaders` API |

Note that this does not include:

- Admin functionality that already goes through broker APIs, e.g. `CreateTopic`
- Locking and some other, non-core functionality that can probably be omitted in v1
- Extra methods to be added for ACLs, quotas, and other new functionality

## Current Status (Updated Nov 25, 2020)
All changes are in the [v1 branch](https://github.com/segmentio/topicctl/pull/32). The latter currently includes an alternative, broker-based admin client which seems to work, but requires a bit more testing. TLS and SASL authentication are also implemented.

We have not yet started on the ACL-related features.