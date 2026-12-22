# Weekly online meeting

The Valkey community hosts a weekly meeting to discuss any topic that requires an online discussion. The meeting is every Monday at 8:00 Pacific time. (16:00 or 15:00 UTC). You can find the link and the exact details of the upcoming meetings here: https://zoom-lfx.platform.linuxfoundation.org/meetings/valkey?view=week.

Anyone is welcome to come and participate in the meeting. If you have a topic you would like to discuss, please add it under the [Next Agenda](https://github.com/valkey-io/valkey/wiki/Weekly-meetings#next-agendas) section in the following format. The discussion must include a link to the relevant pull request or issue to be discussed, we will not review topics that have not been previously discussed in the community.

## Format and introduction

Notes will take the form of:
1. Top level topic
    1. Discussion point 1
    1. Discussion point 2
1. Top level topic
    ...

Meeting notes are sometimes posted as bullets under each discussion point, but they're often posted only as comments on the linked issues and pull requests.

## Next agendas

If you are an active contributor you can add items here to be discussed in the next invite. If you are a new contributor, please make sure you have opened an issue or pull request. A member of the community will talk you through the expectations for the meeting.

### Core Team Sync 2027-01-XX (15:00 UTC)
0. NOTICE: This is far in the future. The next meeting is below.
1. https://github.com/valkey-io/valkey/issues/4276 - RFC to create Valkey-Samples project
2. Cross Cluster Replication https://github.com/valkey-io/valkey/issues/3066

### Core Team Sync 2026-12-21 (15:00 UTC)
1. Revisit data tiering design document: https://github.com/valkey-io/valkey/pull/5760/changes
2. Roaring bitmaps: https://github.com/valkey-io/valkey/pull/5344 (https://github.com/valkey-io/valkey/issues/1480). On 11-09 we agreed it belongs in core, with a preference for keeping it transparent to users, and asked for a design doc comparing a new type with the string encoding. #5344 adds a new type. Does the design doc change that preference, and is the 2^32 offset limit acceptable?
3. Decouple full sync from persistence for 10.0: https://github.com/valkey-io/valkey/pull/5061. Temp file only when the format differs from dump.rdb, or always a separate `repl-rdbfilename` file? Middle ground: empty by default means a temp file.
4. Review if time permitting: https://github.com/valkey-io/valkey/pull/5975

### Core Team Sync 2026-12-14 (15:00 UTC)
1. Detailed review of inline compression: https://github.com/valkey-io/valkey/pull/4965
2. Restore the replication offset from the AOF after a restart https://github.com/valkey-io/valkey/pull/5425 and allow PSYNC to ignore trailing non-data commands via REPLCONF data-offset https://github.com/valkey-io/valkey/pull/5765
3. Introduce https://github.com/valkey-io/valkey/pull/5975

### Core Team Sync 2026-12-07 (15:00 UTC)
1. Backport `tls-groups` to 9.2 for post-quantum key exchange: https://github.com/valkey-io/valkey/pull/4502 (https://github.com/valkey-io/valkey/issues/4501). Approved as a major decision on 11-30 but not merged to unstable yet, and no `backport` label. Without it, 9.2 can only require or prefer `X25519MLKEM768` through an OpenSSL config file (https://github.com/valkey-io/valkey-doc/pull/577). Do we take a new config in a 9.2 patch release? 
2. Inline compression detailed design approval - https://github.com/valkey-io/valkey/pull/4965. In particular, [this document](https://github.com/eifrah-aws/valkey/blob/valkey-inline-compression-pr-1/design-docs/inline-compression.md) we introduced the highlevel inline-compression idea on 2026-09-07 via https://github.com/valkey-io/valkey/issues/3423, This is a slot to review the detailed design of inline-compression.
3. Start reviewing the data tiering design document. https://github.com/valkey-io/valkey/pull/5760/changes
4. End-of-EXEC signal for modules: https://github.com/valkey-io/valkey/pull/4692 vs https://github.com/valkey-io/valkey/pull/5466. Blockable notification, server event, a non-writing AddPostNotificationJob, or a change-tracking interface for indexing modules?

## Past meetings


### Core Team Sync 2026-11-30 (15:00 UTC)
1. Redis compatibility. When Redis 8.x and Valkey both add a feature, do we match Redis syntax, reply shape and field positions, and when is a Valkey-only superset OK? Open PRs:
    1. TLS groups, `tls-groups` (Redis 8.12): https://github.com/valkey-io/valkey/pull/4502 and https://github.com/valkey-io/valkey/pull/4767 (https://github.com/valkey-io/valkey/issues/4501)
    1. Set member expiration, SEXPIRE family (Redis 8.12): https://github.com/valkey-io/valkey/pull/4959
    1. Stream RDB format (Redis 8.6 type 26, 8.8+ type 27): https://github.com/valkey-io/valkey/pull/5585
2. Import Redis 8.6 stream RDB format: https://github.com/valkey-io/valkey/pull/5585. It only covers Redis 8.6 (type 26); 8.8+ writes type 27. A one-version importer, or the Redis-namespace switch in `rdbLoadObject` that zuiderkwast suggested, covering types 26 and 27 and later the field-expiry hash types?

### Core Team Sync 2026-11-23 (15:00 UTC)
1. Revisit durability design document: https://github.com/valkey-io/valkey/pull/5286/
2. Discuss approach for https://github.com/valkey-io/valkey/issues/5506 given the comments in https://github.com/valkey-io/valkey/pull/2999

### Core Team Sync 2026-11-16 (15:00 UTC)
1. 9.2 release status and triage
    1. Sarthak will follow up with Roshan about support for forkless and ASM for bloom and search. Search won't support forkless replication.
    1. Kyle, Viktor, Roberto, and Madelyn will split up the pending documentation.
    2. Dmitry will do a valkey module release on 11/17 so that bloom can release.
1. https://github.com/valkey-io/valkey/pull/5340 Valkey metrics for hot keys
    1. Merged
1. Triage and close lingering PRs: https://github.com/valkey-io/valkey/issues/5012


### Core Team Sync 2026-11-09 (15:00 UTC)
1. Roaring bitmaps: https://github.com/valkey-io/valkey/issues/1480. Core data type, or a module (valkey-roaring, redis-roaring)? lemire offered a core implementation: https://github.com/valkey-io/valkey/compare/unstable...lemire:valkey:roaring-bitmaps
2. Allow module to invoke renamed commands https://github.com/valkey-io/valkey/pull/4987
3. ~~Compact sparse B+tree leaves inline on the sorted set delete path https://github.com/valkey-io/valkey/pull/4526~~
4. Decouple full sync from persistence: https://github.com/valkey-io/valkey/pull/5061
   - On the primary, does the full-sync RDB get a named `repl-rdbfilename` config (soloestoy, 11-02, kept for debugging) or a temp file unlinked once the round's replicas have opened it (zuiderkwast, 10-30)?
5. Start reviewing the durability design document: https://github.com/valkey-io/valkey/pull/5286/
6. Sync from replica: https://github.com/valkey-io/valkey/pull/3724, agree on the highlevel design and roadmap for next release

### Core Team Sync 2026-11-02 (15:00 UTC)
1. Path Hash API changes for 9.2 (GA 11-15). Tracking: https://github.com/valkey-io/valkey/issues/4706
   - Vote, need 5 of 9 TSC on each:
     - https://github.com/valkey-io/valkey/pull/5066 PHSCAN + PHPATHSCAN
     - https://github.com/valkey-io/valkey/pull/5067 PHPATHDEL
     - https://github.com/valkey-io/valkey/pull/5068 Delete empty keys
     - https://github.com/valkey-io/valkey/pull/5069 PHPATHEXISTS
     - https://github.com/valkey-io/valkey/pull/5070 PHPREFIXES EXCLUDESELF (drops PHLONGEST)
     - https://github.com/valkey-io/valkey/pull/5071 PHPATHCOUNT
   - Backport all six to 9.2 as a hard break from rc1.
   - PHDEL: keep the whole-path form `PHDEL key path` now that PHPATHDEL exists?
   - PHMSET / PHMGET: Keep?
   - PHPATHCOUNT is SLOW, PHCARD was FAST.
2. Forkless Full-Sync: https://github.com/valkey-io/valkey/pull/4797 / https://github.com/valkey-io/valkey/issues/4220
   - Gate inline commands on a new `REPLCONF capa` (10-26 record) or on RDB 81 via `REPLCONF VERSION`?
   - Replicas without inline support: fall back to fork (10-26 record), or require a forkless fallback without inline commands before merge?

### Core Team Sync 2026-10-26 (15:00 UTC)
1. Followup on the Pre-GA items for PathHash - https://github.com/valkey-io/valkey/issues/4706
    1. Recommendations are recorded at https://github.com/valkey-io/valkey/issues/4706#issuecomment-6420638850. Follow-up PRs are #5066 to #5071.
2. We really need to make a decision on https://github.com/valkey-io/valkey/pull/3911.
    1. Approved. Labeled `major-decision-approved` on 2026-10-26, merged 2026-10-29.
3. Forkless:
   - Punt forkless sync? If yes, we still change the config to `forkless-policy` in 9.2-rc2? (Need separate PR.)
   - `prefer-fork`: Do we ever fallback to forkless? Skip this option?
   - `require-forkless`: Implies valkey never forks? Practically not possible until forkless ASM and AOF-rewrite are also supported. Defer introducing `require-forkless` until we support all of them?
     - Not in 9.2, so falling back to fork is OK. When we add it in 10.0, we also support forkless full sync without inline commands, and fall back to that instead of refusing the sync. https://github.com/valkey-io/valkey/issues/4220#issuecomment-6427248712
   - Major decisions about forkless with/without RBB inline commands (forkless sync): https://github.com/valkey-io/valkey/issues/4220#issuecomment-6412079047
     - Only send inline commands in the RDB if the replica announces a REPLCONF CAPA for them. Allow them in RDB files on disk, for disk-based load on replicas. https://github.com/valkey-io/valkey/issues/4220#issuecomment-6427248712
4. Adopt modern Lua in 10.0 - https://github.com/valkey-io/valkey/issues/5028
    1. Preference is valkey-luau for 10.0. @dvkashapov to follow up on compatibility, and on whether it is the default or an option in the container and released distribution. https://github.com/valkey-io/valkey/issues/5028#issuecomment-6421504961

### Core Team Sync 2026-10-19 (15:00 UTC)
1. PQC. https://github.com/valkey-io/valkey/pull/3717 (9.2-rc1) added below text in valkey.conf, which is wrong. Do we need another config for choosing the PQC algorithms?
   ```
   # The ordering of the primary and secondary certificate does not matter as
   # the most secure one will be chosen automatically if supported on both the
   # client and server.
   ```
2. https://github.com/valkey-io/valkey/pull/4054 / issue 3483: TSC left 'break it or define it' open in April, but the fix is ready so let's decide. The broader policy decision is "should we fix obvious bugs or keep legacy Redis behavior for compatibility?"
    1. Internal decision is that for now we will record all the odd internal behavior, and write tests to codify the undocumented behavior, so that if we don't accidentally change it. We will not change documentation. 
    2. For #3483, changes that make previously undefined behavior conform with the stated API spec are bugs. Merged #4054. https://github.com/valkey-io/valkey/issues/3483#issuecomment-6270573747
3. Add CLUSTER MYSHARD to return the current shard’s ID, slot ranges, and nodes https://github.com/valkey-io/valkey/pull/4835.  
    1. Wait for 10.0, and make sure it's the right decision for cross-cluster replication. https://github.com/valkey-io/valkey/pull/4835#issuecomment-6271169717
4. Review status for Forkless Sync (https://github.com/valkey-io/valkey/pull/4797)

### Core Team Sync 2026-10-12 (15:00 UTC)
1. Forkless save/sync: fallback to fork or not, change/rename some config?
    1. General alignment to make this a policy decision. (prefer-forkless, prefer-fork, require-fork, require-forkless). Name of the config (forkless-policy was the winner over having more). 
      - The config is for on disk snapshots, sending the full snapshot for replication, or sending the slot migration.
    2. For modules that don't support it, should we fail to load the module earlier? We'll define the exact behavior in the PR. This will get merged in or modified on the forkless PR (https://github.com/valkey-io/valkey/pull/4797) 
    3. Handed to the PR author: https://github.com/valkey-io/valkey/pull/4797#issuecomment-6143131114

### Core Team Sync 2026-10-05 (**CANCELLED**)

### Core Team Sync 2026-09-28 (15:00 UTC)

1. House keeping: ValkeyConf and Valkey contributor summit.
1. Valkey-proxy: A Lightweight, High-Performance Proxy for Valkey/Redis Cluster https://github.com/valkey-io/valkey/issues/4761
    1. We support adding a proxy to the project. lucasyonge will create the repo and put the code there. https://github.com/valkey-io/valkey/issues/4761#issuecomment-5873806252
1. Add per command histograms to track the end to end latency - https://github.com/valkey-io/valkey/pull/4631 

### Core Team Sync 2026-09-21 (15:00 UTC)

1. @kevinmcgehee and @KarthikSubbarao: https://github.com/valkey-io/valkey/issues/4743 - Proposal for a large object module, supporting both RDMA transfer and NVMe tiering
    1. Accepted as a repo under valkey-io, with commands named `BLOB.GET`, `BLOB.SET`, etc. The API stays experimental until the module releases 1.0. https://github.com/valkey-io/valkey/issues/4743#issuecomment-5766728140

### Core Team Sync 2026-09-14 (15:00 UTC)
1. @roshkhatri: https://github.com/valkey-io/valkey/pull/3853 - Streaming Compression support for Replication - Decide on info field additions, configs naming.
    1. Add the `repl_` prefix to the info fields. We finalize the remaining behavior with ZSTD after rc1. https://github.com/valkey-io/valkey/pull/3853#issuecomment-5667113856
2. Discuss upcoming 9.2 RC1 cutoff.  Outstanding issues?  Directives for RC1?  https://github.com/valkey-io/valkey/issues/4218
   * `maxmemory-scripts` https://github.com/valkey-io/valkey/pull/866
     * Aligned on OOM for SCRIPT LOAD. Approved. https://github.com/valkey-io/valkey/pull/866#pullrequestreview-5207765287
3. More Redis-compat commands:
   * `DELEX key <IFEQ | IFNE> value` https://github.com/valkey-io/valkey/issues/4596
     * Positive on adding it. If it's ready within a few weeks, it can probably go in 9.2. https://github.com/valkey-io/valkey/pull/4607#issuecomment-5670292551
   * `INCREX UBOUND/LBOUND/SATURATE` additional arguments missing in our INCREX command: https://github.com/valkey-io/valkey/pull/3253
4. Decision about the RAX type for 9.2. [PR #4506](https://github.com/valkey-io/valkey/pull/4506) / [issue #4498](https://github.com/valkey-io/valkey/issues/4498)
    1. Split 3-3. Approved for RC1 if soloestoy and enjoy-binbin (or PingXie) are aligned, with the expectation that we evolve the API before GA. https://github.com/valkey-io/valkey/pull/4506#issuecomment-5666861734
    2. Merged for 9.2, with the commands renamed from `RAX*` to `PH*` (path hash). https://github.com/valkey-io/valkey/pull/4506#issuecomment-5674526751
5. Merge QoS [PR #4076](https://github.com/valkey-io/valkey/pull/4076) & Connection Reservation [PR #4005](https://github.com/valkey-io/valkey/pull/4005)
    1. Approved. Both labeled `major-decision-approved` and merged 2026-09-14.

### Core Team Sync 2026-09-07 (15:00 UTC)

1. https://github.com/valkey-io/valkey/pull/4076  and https://github.com/valkey-io/valkey/pull/4005 – QoS / Prioritized connections (cluster, replication): finalize user-facing changes (config name, `CLIENT` flag, `CLUSTER LINKS` field, `INFO` field prefix)
    1. Naming suggestions are on both PRs: https://github.com/valkey-io/valkey/pull/4076#pullrequestreview-5133466513 and https://github.com/valkey-io/valkey/pull/4005#pullrequestreview-5133561843
    2. We merge #4005 for 9.2 unless there are concerns, and can revert it after the release candidate. https://github.com/valkey-io/valkey/pull/4005#issuecomment-5572834831
2. https://github.com/valkey-io/valkey/pull/4128 – `VM_IncrExternalMemory` and `VM_DecrExternalMemory`. Naming is resolved, 3 votes recorded, no dissent. Vote to close it out.
    1. Naming is OK. We merge for 9.2 unless anyone has concerns. https://github.com/valkey-io/valkey/pull/4128#issuecomment-5572893120
3. https://github.com/valkey-io/valkey/pull/3438 – Cluster bus I/O offload. 9.2 flagship in #4218, still `major-decision-pending` with no recorded votes. Open question is whether outbound connect offload lands here or as a follow-up.
    1. We merge for 9.2 if nobody has concerns. Offloading `connects` is a future optimization that needs no new major decision. https://github.com/valkey-io/valkey/pull/3438#issuecomment-5572973217
4. https://github.com/valkey-io/valkey/pull/4506 – Radix tree data type, carried from 2026-08-24. `RAX*` prefix looks settled; open are the emptiness/NULL semantics (ties back to #68) and the `RAXMSET`/`RAXMGET` grammar.
5. https://github.com/valkey-io/valkey/issues/3423 – Inline in-memory value compression. 9.2 flagship in #4218. Does the compression interface land for 9.2, or wait to be unified with the SSD tiering interface?
6. https://github.com/valkey-io/valkey/pull/4230 – `DENYOOM` on SUBSCRIBE/PSUBSCRIBE/SSUBSCRIBE/WATCH. Affects Sentinel's internal `__sentinel__:hello` subscription. Exempt internal channels or accept the break?
7. https://github.com/valkey-io/valkey/pull/2275 – `keyspace-hits` / `keyspace-misses` per-slot fields in CLUSTER SLOT-STATS. No votes recorded.
8. https://github.com/valkey-io/valkey/pull/3967 - ACL Role 
    1. Preference for the db semantics: comma separated `role=role_name,role_name_2`. https://github.com/valkey-io/valkey/pull/3967#discussion_r3951273553

### Core Team Sync 2026-08-31 (15:00 UTC)
1. Discuss WBL durability PR details and get final sign-off (for 9.2? or no): https://github.com/valkey-io/valkey/pull/3381
    1. Not for 9.2. Merge after the rc1 cutoff, targeting 10.0. We want the complete feature with the followups done, not just a debug flag. https://github.com/valkey-io/valkey/pull/3381#issuecomment-5480684892
2. https://github.com/valkey-io/valkey/issues/4508 - Create langchainjs-valkey project
    1. Approved, go ahead and create the repo. https://github.com/valkey-io/valkey/issues/4508#issuecomment-5480974756
3. https://github.com/valkey-io/valkey/issues/4509 - Create n8n-nodes-valkey project

### Core Team Sync 2026-08-24 (15:00 UTC)
1. Forkless Save, Merge of `forkless` branch to unstable is pending: https://github.com/valkey-io/valkey/pull/4460.  An extensive list of surface impact has been raised by Jacob on the PR.  This will take some time to discuss.
    1. Drop the new BGSAVE arguments and rely on the default method config. Rename `forkless-options-supported` to `forkless-infrastructure-enabled` and `default-bgsave-method` to `bgsave-default-method`. https://github.com/valkey-io/valkey/pull/4460#issuecomment-5397991264
    2. Approved 2026-09-03, 5/9 votes recorded via Slack. https://github.com/valkey-io/valkey/pull/4460#issuecomment-5528176345
2. New Radix Tree data type for KV Cache placement index (major decision): https://github.com/valkey-io/valkey/pull/4506. @yangbodong22011 is actively working on the implementation and coordinating with the SGLang community on design alignment.

### Core Team Sync 2026-08-17 (15:00 UTC)
1. Steady-State Replication Throttling, decision signoff for 9.2: https://github.com/valkey-io/valkey/pull/4356
    1. Only change: rename `repl-throttle-steady-state-enabled` to `repl-throttling-enabled`. We will also move some INFO fields to the debug section. https://github.com/valkey-io/valkey/pull/4356#issuecomment-5317385918
1. Forkless Save, Merge of `forkless` branch to unstable is pending: https://github.com/valkey-io/valkey/pull/4460

### Core Team Sync 2026-08-10 (15:00 UTC)
1. https://github.com/valkey-io/valkey/pull/3708/changes - Let's a final review of this. We talked about it last week.
2. https://github.com/valkey-io/valkey/issues/4261 - minor change to add EXEC to commandlog.  Do we want this?
    1. Approved. More context would be nice, but we can add it later in a backwards compatible way. https://github.com/valkey-io/valkey/pull/4267#issuecomment-5242272533
3. https://github.com/valkey-io/valkey/issues/4276 - RFC to create Valkey-Samples project
    1. We allow the repo for now and re-evaluate in 6 months. If it isn't working, we archive it and find another home for the samples. https://github.com/valkey-io/valkey/issues/4276#issuecomment-5242766385
4. https://github.com/valkey-io/valkey/issues/4203 - Inconsistent behaviour for encodings
    1. Fix alongside #3479, no backport, can go in a minor version. Create a topic page for encodings and their transitions. https://github.com/valkey-io/valkey/issues/4203#issuecomment-5242952470
5. https://github.com/valkey-io/valkey/issues/4373 - [NEW] Feature Request: Repo Taxonomy
    1. Moving forward only. Existing repos keep their names. https://github.com/valkey-io/valkey/issues/4373#issuecomment-5243425305
6. https://github.com/valkey-io/valkey/issues/4374 - [NEW] Feature Request: Probabilistic Modules
    1. Punted to the next week. https://github.com/valkey-io/valkey/issues/4374#issuecomment-5243140656
    2. Decided 2026-08-17: adopt the more unified standard moving forward. Existing modules are up to their teams. https://github.com/valkey-io/valkey/issues/4374#issuecomment-5317697809

### Core Team Sync 2026-08-03 (15:00 UTC)
1. Discuss WBL durability PR details and get final sign-off (for 9.2? or no): https://github.com/valkey-io/valkey/pull/3381
  1. We will not hold the release for it, but if it get's reviewed and is safe in unstable as experimental we can merge it.
2. https://github.com/valkey-io/valkey/pull/3212 - efficiency improvements for HFE of small hashes - discuss rdb version bump
  1. Still trending for 9.2. Prefer to avoid bumping the RDB version, but needs help reviewing. https://github.com/valkey-io/valkey/pull/3212#discussion_r3705948984
3. https://github.com/valkey-io/valkey/pull/4197 - A new metric `primary_last_full_sync_duration_ms` to track the most recent full sync duration
  1. Satheesha will follow up on providing more concrete use cases. https://github.com/valkey-io/valkey/pull/4197#issuecomment-5168643318
4. https://github.com/valkey-io/valkey/pull/3721 - Should we backport on this.
  1. Yes, we should.

### Core Team Sync 2026-07-27 (15:00 UTC)
1. Discuss data tiering - https://github.com/dubey02/valkey-data-tiering/blob/unstable/design-docs/data-tiering/valkey-data-tiering-tsc-alignment.md
2. https://github.com/valkey-io/valkey/issues/2392 - Discuss Atomic Slot Migration AUTH
3. https://github.com/valkey-io/valkey/issues/3062 - Major decision on new repo for Lua 5.5 module
4. https://github.com/valkey-io/valkey/pull/3940 - Nested prefetching for hash and zset inner hashtables and https://github.com/valkey-io/valkey/pull/3389 - Optimize multi key commands prefetching

### Core Team Sync 2026-07-20 (15:00 UTC)
1. Go over the plan for 9.2/10.0 https://github.com/valkey-io/valkey/issues/4218

### Core Team Sync 2026-07-13 (15:00 UTC)
   
1. https://github.com/valkey-io/valkey-doc/pull/454 - Forkless: created a centralized documentation page for forkless operations, covering all aspects delivered and in progress. Wanted to confirm this is the format and place we want for documenting the project.
2. https://github.com/valkey-io/valkey/issues/3983 - Disabling default user results in silent data loss with AOF
3. https://github.com/valkey-io/valkey/pull/3565 - AOF data integrity check followup

### Core Team Sync 2026-07-05 (15:00 UTC)

1. https://github.com/valkey-io/valkey/pull/3986 - Do not count key misses for EXISTS command
2. https://github.com/valkey-io/valkey/pull/3708 - lets close on top-keys analysis. the author addressed the PR comments and provided updated benchmark results
3. https://github.com/valkey-io/valkey/pull/3911 - Can we get major decision on making lightweight VM_CallArgv API public?

### Core Team Sync 2026-06-29 (15:00 UTC)
1. https://github.com/valkey-io/valkey/issues/4062 - Will propose a strategy for "Doing less with Less" and saying no more. Also will propose assigning a TSC for major decision shepherd.

### Core Team Sync 2026-06-22 (15:00 UTC)
1. @stockholmux [proposal for a strategy](https://gist.github.com/stockholmux/1d1738d61cb1eb5e207db41dead3189b) of ownership areas to help encourage new folks.
3. https://github.com/valkey-io/valkey/pull/3880 - per slot memory stats by @eifrah-aws

### Core Team Sync 2026-06-15 (15:00 UTC)
1. QoS based on Trusted Sources - https://github.com/valkey-io/valkey/issues/3927
2. Steady-state replication throttle - https://github.com/valkey-io/valkey/issues/3963

### Core Team Sync 2026-06-08 (15:00 UTC)
1. Hot key observability HLD review - Lets agree on the interface, commands highlevel algorithem and limitaitons. - https://github.com/valkey-io/valkey/pull/3708
1. CLUSTER SHARDS compatibility issue - https://github.com/valkey-io/valkey/issues/3909
1. DB-level ACL breaking ACL LIST compatibility - https://github.com/valkey-io/valkey/issues/3915
1. A/A design discussion - https://github.com/valkey-io/valkey/issues/512


### Core Team Sync 2026-06-01 (15:00 UTC)
1. Inline compression - https://github.com/valkey-io/valkey/issues/3423
1. ACL Group. https://github.com/valkey-io/valkey/issues/3726 
1. Fix cluster AUX-field control-character and delimiter injection [#3848](https://github.com/valkey-io/valkey/pull/3848) - backport or not?

### Core Team Sync 2026-05-25 (15:00 UTC)
1. Allow to restrict user authentication to external authentication module   https://github.com/valkey-io/valkey/issues/2203
1. https://github.com/valkey-io/valkey/issues/2203#issuecomment-4535460112

### Core Team Sync 2026-05-18 (15:00 UTC)
1. Valkey 9.1 go/no-go: https://github.com/orgs/valkey-io/projects/41/views/1

### Core Team Sync 2026-05-11 (15:00 UTC)
1. https://github.com/valkey-io/valkey/issues/3403 - Support dual certificates (PQC and RSA)
2. https://github.com/valkey-io/valkey/pull/3646 - major decision, change default config value for commandlog to gain performance back.
3. https://github.com/valkey-io/valkey/issues/3429. [BUG] Stream commands missing signalModifiedKey calls

### Core Team Sync 2026-05-04 (15:00 UTC)
1. https://github.com/valkey-io/valkey/pull/3565 - major decision pending

### Core Team Sync 2026-04-27 (15:00 UTC)
1. https://github.com/valkey-io/valkey/issues/2991 - Can we major-decision approve the opt-in solution to MOVE keyless readonly commands? 
2. https://github.com/valkey-io/valkey/pull/3522 - major decision pending

### Core Team Sync 2026-04-20 (15:00 UTC)
1. Configuration to retain encodings during RDB reload - https://github.com/valkey-io/valkey/issues/3479
    1. We'll add the config. 
2. Modernizing Valkey AOF - https://github.com/valkey-io/valkey/issues/3515
    1. High level alignment, next step will be followup items.
3. Patch fixes for well long existing syntax bugs - https://github.com/valkey-io/valkey/issues/3483, should we break it or define it?
    1. Unclear what the specific steps are here, we didn't really get much broad alignment on the issue.

### Core team sync 2026-04-13 (15:00 UTC)
1. Persist cluster config in BIO - https://github.com/valkey-io/valkey/pull/2555
    1. Madelyn and Jacob are supposed to review this, and then follow up.
2. Add support for CONFIG INFO <config> to display config type and valid values - https://github.com/valkey-io/valkey/pull/3050
    1. Major decision deferred because of lack of quorum, but will be auto approved.
3. New revision of module command result callback API: https://github.com/valkey-io/valkey/pull/2936
    1. Made decisions to try to get this in to rc2.
4. Automatically detect test failures from daily CI runs: https://github.com/valkey-io/valkey/pull/3358
    1. Decision was to go for it. Not technically a major decision, so we'll merge it.
5. Optimize multi key commands using sliding window prefetching https://github.com/valkey-io/valkey/pull/3389
    1. Generally looks good, just need to refine and merge.

### Core team sync 2026-04-06 (15:00 UTC)

1. New revision of module command result callback API: https://github.com/valkey-io/valkey/pull/2936
    1. The API still seems reasonable at a high level, but still questions about the specifics.

### Core team sync 2026-03-30 (15:00 UTC)
1. 9.1/unstable status (TL;DR many failed tests - https://github.com/valkey-io/valkey/actions/runs/23722657826)
    1. Reviewed the status. Key PRs to merge are the queue improvements.
1. Discuss Valkey-Skills repo: https://github.com/avifenesh/valkey-skills/
    1. Follow up with Avi about: 1) What is the governance structure. 2) What are the specific end users that we are targeting 3) What specific initial recommendations should we be doing.

### Core team sync 2026-03-23 (15:00 UTC)

1. Discuss analysis of perf regression introduced by #2516 (removes pointer overhead, saves 20–30% memory for embstr): https://github.com/Nikhil-Manglore/valkey/blob/analysis/PR2516_Analysis.md Questions: Do we keep the tradeoff? Do we want to raise embstr threshold, take tradeoff for larger size range?
   1. We will accept the perf degradation for the embedded strings memory improvement.
   2. @Nikhil-Manglore will do performance testing to make sure increasing the embedded string limit 128 bytes.
1. Discuss LuaJIT module (up to 80% faster than default Lua module, 0 patches to LuaJIT):
   1. https://github.com/valkey-io/valkey/issues/1229#issuecomment-4067466902
   1. https://github.com/secwall/valkey-luajit
1. Discuss static linking of default LUA module (https://github.com/valkey-io/valkey/pull/3392)
1. Any issues with https://github.com/valkey-io/valkey/pull/2823 for benchmark?

### Core team sync 2026-03-16 (15:00 UTC)

1. (Highest priority) Valkey 9.1 RC floating items
    1. Do we wait on https://github.com/valkey-io/valkey/pull/3324 or just do it? (Madelyn thinks we should do iot)
1. Discuss proposals for Data Tiering
    1. https://github.com/valkey-io/valkey/pull/3296 (RFC [#26](https://github.com/valkey-io/valkey-rfc/pull/26))
    1. https://github.com/valkey-io/valkey/issues/3326
1. https://github.com/valkey-io/valkey/pull/1032#discussion_r2660129652
1. Participants; how do we accept more companies who support Valkey?

### Core team sync 2026-03-09 (15:00 UTC)

1. Closing Valkey 9.1 discussions
    1. Valkey 9.1-rc1 should go out this week! Kyle will write an RC blog.
1. https://github.com/valkey-io/valkey/pull/866
    1. Let's try to get this merged in for 9.1 as well. Will close on it offline.
1. Replace fast_float with ffc.h (plain C, PR by Daniel Lemire): https://github.com/valkey-io/valkey/pull/3329
    1. Yes, let's bring it in for 9.1 if we can merge it in the next few days.

### Core team sync 2026-03-02 (16:00 UTC)

1. Remind people that the meeting will shift by an hour if you aren't in the US/Canada.
2. Discuss ZSET refactor (skiplist replacement): https://github.com/valkey-io/valkey/issues/3166
3. Discuss **valkey-sink** module: https://github.com/valkey-io/valkey/issues/3290

### Core team sync 2026-02-23 (16:00 UTC)
1. Discuss this PR which seems to be dangling: https://github.com/valkey-io/valkey/pull/2846
    1. We will merge it for 9.0
1. Discuss Replication compression: https://github.com/valkey-io/valkey/issues/3195
    1. We are good to move forward. Sarthak will open a PR.

### Core team sync 2026-02-16 (16:00 UTC)

1. Fast approval cycle on: https://github.com/valkey-io/valkey/pull/3217
    1. We were in fact not fast. But have consensus.
2. Re-evaluate the migration C++ unit tests.
3. Discuss refactor of RFC process https://github.com/valkey-io/valkey/issues/3172

### Core team sync 2026-02-09 (16:00 UTC)
1. Adds new ValkeyModule_CallArgv API function   https://github.com/valkey-io/valkey/pull/3122
    - The new API seems good. We will continue to watch the performance numbers and make a later decision.
2. https://github.com/valkey-io/valkey/pull/3091 - We suggest to add an info field to count hashes removed during load 
when all their fields expired. 
    - Only a log is sufficient. No info field.
3. Discuss major decision around cluster scan - https://github.com/valkey-io/valkey/pull/2934
    - Approval given but with some refactoring suggested in the versioning scheme.
4. https://github.com/valkey-io/valkey-rfc/pull/34 - kickstart on top key analysis high level specifications
    - Monitor performance results in Valkey admin (If needed)

### Core team sync 2026-02-02 (16:00 UTC)

1. Patch releases. What's the plan?
    1. Ran will open an issue for automatically doing performance.
    2. Viktor will do the the patch release 9.0 tomorrow. Anything else will go with the security release happening later. 
2. New MSETEX command allows to set an expiration time with MSET   https://github.com/valkey-io/valkey/pull/3121
    1. Approved, we will continue to support APIs as they are requested.
3. Adds new ValkeyModule_CallArgv API function   https://github.com/valkey-io/valkey/pull/3122
    1. Pushing discussion to next week, as we are missing Ricardo.
4. Add remaining_repl_size field in CLUSTER MIGRATESLOTS output: https://github.com/valkey-io/valkey/pull/3135
    1. Approved.
    1. Also approved related PR: https://github.com/valkey-io/valkey/pull/2924
5. Redesign IO threading communication PR: https://github.com/valkey-io/valkey/pull/2909
    1. Came up with some guidance on the major decision parts. Will ping the core team as well since they weren't @'d
6. Add server side TLS certificate expiry tracking and INFO telemetry #2913
    1. Moved to approve since we have more of a quorum now.

### Core team sync 2026-01-26 (16:00 UTC)

1. Module API: command result callback (AKA monitor API): https://github.com/valkey-io/valkey/pull/2936
2. Track request payload distribution in INFO stats: https://github.com/valkey-io/valkey/pull/3106
3. Add support for CONFIG HELP <config> to display config type and valid values https://github.com/valkey-io/valkey/pull/3050

### Core team sync 2026-01-19 (16:00 UTC)

1. Discuss RESPB https://github.com/valkey-io/valkey/issues/2992
2. Decision about TLS module and Lua and Module. We should decide to deprecate TLS. Static building all of the modules. Also the performance degradation from https://github.com/valkey-io/valkey/issues/3031#issuecomment-3730677903.
3. Add used_memory_overhead_human and used_memory_dataset_human info fields https://github.com/valkey-io/valkey/pull/2971
4. Backport HFE bug fixes: 
   https://github.com/valkey-io/valkey/pull/3060
   https://github.com/valkey-io/valkey/pull/3001

### Core team sync 2026-01-12 (16:00 UTC)
1. Review https://github.com/valkey-io/valkey/pull/2943 explicit includes of fmacros.h
    - JimB123: Can open a PR with a different approach.
2. There's at least 3 PRs for TLS cert reload, which one to support or none at all?
    1. Issue https://github.com/valkey-io/valkey/issues/2649
    2. https://github.com/valkey-io/valkey/pull/1870
    3. https://github.com/valkey-io/valkey/pull/2650
    4. https://github.com/valkey-io/valkey/pull/3020 👈 (This one looks close)
    - Major decision approved, need to finalize the PR and merge it.
3. Try again to make a decision about CPU utilization metric when I/O threads are used and threads to busy-looping:
   * PR: [Cumulative metric for active main thread usage #2931](https://github.com/valkey-io/valkey/pull/2931)
   * Issue: [[New] IO threads utilization INFO field #2065](https://github.com/valkey-io/valkey/issues/2065)
   - Major decision approved with some requests.
4. Copy-avoidance bugs and performance issue
   * Original bug: [Fix commandlog large-reply when using reply copy avoidance #2652](https://github.com/valkey-io/valkey/pull/2652) released in 9.0.1 introduced perf regression and another bug
   * New bug: [[BUG] Slot stats is recorded twice with copy-avoidance #3043](https://github.com/valkey-io/valkey/issues/3043)
   * Incomplete perf fix (closed): [Fix perf regression from #2652 #3035](https://github.com/valkey-io/valkey/pull/3035)
   * Complete perf fix needs large redesign. What to do?
     - Skip command log for copy-avoidance replies is a breaking change? Discussion here: https://github.com/valkey-io/valkey/pull/3035#issuecomment-3728581558
5. [Makes CLUSTER KEYSLOT available in standalone mode](https://github.com/valkey-io/valkey/pull/3040)
   - Done!

### Core team sync 2026-01-05 (16:00 UTC)
1. Lets re-discuss strategy regarding empty sets
    1. https://github.com/valkey-io/valkey/issues/68
    2. https://github.com/valkey-io/valkey/pull/2972
    3. https://github.com/valkey-io/valkey/issues/2977
    - https://github.com/valkey-io/valkey/issues/68#issuecomment-3711245758
1. @JimB123 wants to discuss using gtest again https://github.com/valkey-io/valkey/pull/2956
    - Major decision approved
1. Discussing READONLY keyless commands on non-readonly replicas
    1. https://github.com/valkey-io/valkey/issues/2991
    1. https://github.com/valkey-io/valkey/issues/2991#issuecomment-3711431045
    - Decision was that Yana was going to come up with a more concrete proposal.

