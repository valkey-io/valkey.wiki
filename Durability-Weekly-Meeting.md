# Meeting notes

## Format and introduction

Notes will take the form of:
1. Top level topic
    1. Discussion point 1
        1. Comment about discussion point 1
    1. Discussion point 2
        1. Comment about discussion point 2
1. Top level topic
    ...

Meeting notes are sometimes posted as bullets under each discussion point, but they're often posted only as comments on the linked issues and pull requests.

## Next agenda

If you are an active contributor and on the invite, you can add items here to be discussed in the next invite. 

### Sync 2025-12-02 (16:00 UTC)

* Batching and rudimentary RAFT logic - https://github.com/hpatro/valkey/commits/durability/

### Sync 2025-11-25 (16:00 UTC)

* Jules presented the key blocking PR - https://github.com/valkey-io/valkey/pull/2865 (Looking for feedback)

### Sync 2025-11-11 (16:00 UTC)

* Provide prototype/API for others to provide feedback and integrate into other system.
* Sketch out cluster-enabled and 2 node in a shard setup (witness) approach for durability.

### Sync 2025-11-04 (16:00 UTC)

* Jules (AWS) will share insights into Amazon’s challenges with WAL implementation.
* Finalized to progress with WBL and tracking dirty keys.
* Looking for early feedback on https://github.com/valkey-io/valkey-rfc/pull/33/

### Sync 2025-10-30 (15:00 UTC)

* Discuss WBL vs WAL. Yair (Google) presented his perspective on WAL/WBL.

### Sync 2025-10-21 (15:00 UTC)

* Chit chat

### Sync 2025-10-14 (15:00 UTC)

* Alignment on the P0 requirements with @PingXie
* Draft review date - 2025-10-21

### Sync 2025-10-07 (15:00 UTC)
* Harkrishn to continue updating the high-level workflows in the wiki.
* Reviewers (volunteers any?) to look at the requirements for the high-level design.
* Madelyn to compile and share research on write-ahead vs write-behind logging approaches from MemoryDB.

### Sync 2025-09-30 (15:00 UTC)

* Harkrishn to update the wiki with the high-level design document based on discussions with Madelyn and Viktor.
* Harkrishn / Ping to finalize the requirements document and move it to a proposed state.
* Team to gather requirements on how to make the durability feature pluggable (AWS / Alibaba / ?).
* Team to gather requirements from modules on interface needs.
* Team to create milestone breakdown for the durability implementation.
* Team to define the interface for the consensus mechanism.
* Team to wait for Ping to get his input on the durability requirements.

