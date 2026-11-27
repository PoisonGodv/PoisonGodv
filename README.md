<a href="https://github.com/PoisonGodv">
  <img src="https://komarev.com/ghpvc/?username=PoisonGodv&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views" align="right" />
</a>

I'm **[PoisonGodv](https://github.com/PoisonGodv)**.

I'm a backend engineer interested in **Go**, **Python**, distributed systems, databases, and LLM agents.

Currently building backend services and exploring agent infrastructure, MCP, and multi-tenant SaaS systems.

<div style="clear: both;"></div>

<hr>

<h4>Open source contributions</h4>

- &nbsp; **32 merged pull requests across 10 public upstream repositories**;
- &nbsp; Contributor to [Redis](https://github.com/redis/redis)/[Valkey](https://github.com/valkey-io/valkey) (C), with contributions to database internals, command behavior, and replication;
- &nbsp; Contributor to [Tencent/WeKnora](https://github.com/Tencent/WeKnora), an open-source RAG knowledge base built in Go, and [TiDB](https://github.com/pingcap/tidb) (Go);
- &nbsp; Contributor to [ARGI](https://github.com/agentic-ai-java/argi)/[ARGI Extensions](https://github.com/agentic-ai-java/argi-extensions) (Java), an agent runtime and persistence ecosystem;
- &nbsp; Contributor to [Apache Kvrocks](https://github.com/apache/kvrocks) (C++) and [Apache ShenYu](https://github.com/apache/shenyu) (Java);
- &nbsp; Contributor to [redis/mcp-redis](https://github.com/redis/mcp-redis) (Python), the official Redis MCP server, and [AgentScope Java](https://github.com/agentscope-ai/agentscope-java) (Java).

**[Redis (C)](https://github.com/redis/redis/pulls?q=is%3Apr+author%3APoisonGodv+is%3Amerged)**

- MSETEX with repeated EX/PX options left redundant expiry arguments in the command propagated to AOF and replicas, which failed on reload with a syntax error and silently dropped keys; the propagated command now carries a single PXAT (#16096)

**[Valkey (C)](https://github.com/valkey-io/valkey/pulls?q=is%3Apr+author%3APoisonGodv+is%3Amerged)**

- Stabilize the flaky dual-channel full-sync-with-compression test, which failed intermittently on slow machines, by using key-load-delay to hold the replica's RDB load open; test-only change (#5076)
- Fix uninitialized variable use in valkey-cli's clusterManagerMigrateKeysInSlot (#5311)
- Correct the documented "since" version of the SISMEMBER XX option to 9.2.0 (#5310)

**[WeKnora (Go)](https://github.com/Tencent/WeKnora/pulls?q=is%3Apr+author%3APoisonGodv+is%3Amerged)**

- Support self-hosted MinerU 4.1: the old upload and Jobs routes were removed, so the health check still passed while parsing returned 404; add a Tasks adapter selected by capability probing (#5121)
- Fix cited images from a knowledge base shared across workspaces returning 403: record citation-source image handles as message evidence when merging retrieval results, without loosening the authorization check (#5396)
- Bound the PaddleOCR-VL Cloud submit upload with the configured timeout instead of a hard-coded 60 seconds (#5590)
- Skip replaying finished sync rounds on retry (#5038)
- Reject parser-reported attachment failures instead of treating the attachment as parsed with no content (#5383)
- Stop the expired-attachment cleanup batch after delete failures, instead of re-reading the same batch in a tight loop (#5384)
- Return passage processing errors from the synchronous create path instead of recording success (#5385)
- Let self-hosted MinerU be selected to parse xlsx (#5039)
- Add a handler-level regression test pinning shared-space knowledge-base visibility to actual shares (#5668)

**[TiDB (Go)](https://github.com/pingcap/tidb/pulls?q=is%3Apr+author%3APoisonGodv+is%3Amerged)**

- Fix DISTINCT dropping rows over GROUPING() columns of one ROLLUP: grouping() calls on different columns compared equal and were merged; compare the grouping mode and marks as well (#72548)

**[ARGI Extensions (Java)](https://github.com/agentic-ai-java/argi-extensions/pulls?q=is%3Apr+author%3APoisonGodv+is%3Amerged)**

- Add a Redis RunStore for durable runs: agent run state is committed atomically by a Lua script and is still readable after an AOF reload (#27)
- Add a unified leased progress store with stale-owner fencing: each operation checks owner, fence token and revision in Lua and rejects stale owners (#69)
- Publish chat-memory snapshots atomically: saving used to delete and then re-insert, so readers saw an empty window; Jedis, Lettuce and Redisson now share one Lua script that writes a temporary list and publishes it with RENAME (#73)
- Add bounded session directory discovery and an advisory index-repair scan that only gives suggestions and does not modify data (#74)
- Preserve nested filter objects in mem0 search requests instead of serializing them to strings (#75)

**[ARGI (Java)](https://github.com/agentic-ai-java/argi/pulls?q=is%3Apr+author%3APoisonGodv+is%3Amerged)**

- Preserve complete tool results instead of truncating them to the first text part or null: empty, composite, JSON and binary results are kept, and result handling is moved out of the retry loop so a successful tool call is not replayed (#355)
- Publish the graph-core test-jar so backend modules can extend the RunStore contract tests (#165)

**[Apache Kvrocks (C++)](https://github.com/apache/kvrocks/pulls?q=is%3Apr+author%3APoisonGodv+is%3Amerged)**

- Add the SUNIONCARD command: returns the cardinality of the union without returning members, with exact and APPROX (HyperLogLog) modes and early termination at LIMIT; all keys are type-checked first so early termination cannot mask a WRONGTYPE (#3746)
- Fix JSON keys that are persistent at the source expiring early on the replay target: RESP replay now emits PEXPIREAT or PERSIST in the EXPIRE/PERSIST branch, while a plain JSON.SET still appends no expiry command (#3753)
- Fix XDEL leaving the stream's first/last entry boundary on entries deleted by the same command, which made a later XTRIM MINID delete entries that should survive; skip the IDs of the current batch when advancing the boundary (#3771)
- Reject trailing arguments in ZDIFFSTORE: an invalid invocation used to execute and overwrite the destination (#3772)
- Register the source key for ZRANGESTORE so COMMAND GETKEYS reports it and cluster slot checking rejects a cross-slot invocation (#3773)
- Return success from SMOVE when the moved member already exists at the destination, since it was still removed from the source (#3774)
- Bound LTRIM work by the list length: an index range starting beyond the list end no longer walks and deletes indices that cannot exist (#3775)

**[Apache ShenYu (Java)](https://github.com/apache/shenyu/pulls?q=is%3Apr+author%3APoisonGodv+is%3Amerged)**

- Make supportSwaggerPluginSet a volatile instance field so the set written at startup is visible to discovery sync callbacks on other threads (#7604)
- Export selected divide HTTP selector configurations, so one set of routes can be moved without the whole namespace (#8296)

**[redis/mcp-redis (Python)](https://github.com/redis/mcp-redis/pulls?q=is%3Apr+author%3APoisonGodv+is%3Amerged)**

- Accept multiple values in lpush and rpush so an agent can push a whole list in one command instead of leaving it half-written when interrupted; an empty list is rejected without calling Redis (#188)

**[agentscope-java (Java)](https://github.com/agentscope-ai/agentscope-java/pulls?q=is%3Apr+author%3APoisonGodv+is%3Amerged)**

- Support Lettuce clients in RedisSnapshotSpec, so applications using Lettuce no longer need a second Redis client just for snapshots (#3822)

[View all merged pull requests →](https://github.com/search?q=author%3APoisonGodv+is%3Apr+is%3Amerged&type=pullrequests)

<h4>Focus</h4>

- Go and Python backend services
- Distributed storage, caching, and database internals
- LLM agents, MCP, and multi-tenant SaaS infrastructure
