# v1 Plan

The reception to `topicctl` has been very positive so far, but we've gotten feedback that there are a number of missing features that are preventing users from adopting the tool or using it to its full potential.

The purpose of this document is to describe these missing features and a plan for addressing them. Once these are implemented, we can graduate `topicctl` from its current, v0 status to a more widely adoptable v1!

## Missing Features

### Remove ZK Dependency

Currently, `topicctl` depends on ZooKeeper for almost all "administrative" functionality, i.e. any task that's not directly related to fetching messages. This includes getting information about brokers and topics, updating partition assignments, and running leader elections.

### Support TLS



### Support ACLs and Users