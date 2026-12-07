# Local Cache and Local View (client-side near caches)

Everything marked **Confirmed on 18.0.1** below was reproduced against a real 18.0.1 grid.
Anything not marked was not reproduced.

---

## Choosing one

| | Local cache | Local view |
|---|---|---|
| Holds | entries **this client has read** (fills on demand) | **everything matching the view queries** (preloaded) |
| Reads served locally | single-result reads (`readById`, `read(template)`, `read(SQLQuery)`) when a cached entry matches | **every** read, including `readMultiple` and `count` |
| Reads it can't serve | go to the remote space | **return `null` / empty. It never asks the remote space.** |
| Writes / take / clear | allowed; go to the remote space | **`UnsupportedOperationException`** (read-only) |
| Memory | evicts (LRU by `size`, and stays within the heap by default) | **never evicts**: must fit in the heap |
| Remote space unreachable | keeps serving cached (possibly stale) data | throws `SpaceCacheException: ... is inactive` once disconnected longer than `maxDisconnectionDuration` |

Use a **local cache** for read-mostly access by id (reference data looked up by key, hot
entries). Use a **local view** when the client needs a bounded, well-defined subset of the data
locally and queries it (including `readMultiple`/`count`), and that subset fits in memory.

---

## Dependency

**Confirmed on 18.0.1.** The configurers and the pu.xml parsers are in `xap-near-cache-spring`,
which pulls in `xap-near-cache` (the engine) and `xap-openspaces`:

```xml
<dependency>
    <groupId>com.gigaspaces</groupId>
    <artifactId>xap-near-cache-spring</artifactId>
    <version>18.0.1</version>
</dependency>
```

- Listing only `xap-near-cache` does **not** compile:
  `package org.openspaces.core.space.cache does not exist`.
- Without the jar, a pu.xml using the tags fails at load:
  `Cannot locate BeanDefinitionParser for element [local-cache]`.
- In an installation the jars are in `lib/optional/near-cache/`, not `lib/required`. Not tested:
  whether a PU deployed to a GSC finds them without packaging them in the PU. Check this when
  deploying one.
- 18.0.1 classes are bytecode 69, so **JDK 25** is required.

---

## Local cache

### Java

```java
import org.openspaces.core.GigaSpace;
import org.openspaces.core.GigaSpaceConfigurer;
import org.openspaces.core.space.SpaceProxyConfigurer;
import org.openspaces.core.space.cache.LocalCacheSpaceConfigurer;
import org.openspaces.core.space.cache.LocalCacheSpaceConfigurer.UpdateMode;

SpaceProxyConfigurer remote = new SpaceProxyConfigurer("mySpace");

LocalCacheSpaceConfigurer localCacheConfigurer = new LocalCacheSpaceConfigurer(remote)
        .updateMode(UpdateMode.PUSH)        // default PULL, see below
        .size(100_000)                      // max entries, LRU
        .maxDisconnectionDuration(60_000);  // default 60000 ms

GigaSpace localCache = new GigaSpaceConfigurer(localCacheConfigurer).gigaSpace();
// ... on shutdown: localCacheConfigurer.close(); remote.close();
```

### pu.xml

```xml
<os-core:space-proxy id="space" space-name="mySpace"/>
<os-core:local-cache id="localCache" space="space" update-mode="PUSH" size="100000"/>
<os-core:giga-space id="localCacheGigaSpace" space="localCache"/>
```

`<os-core:local-cache>` attributes: `update-mode` (`PULL`|`PUSH`|`NONE`), `size`,
`max-time-to-live`, `max-disconnection-duration`, `batch-size`, `batch-timeout`. **Confirmed on
18.0.1**: `update-mode` and `size` are applied.

### Defaults (Confirmed on 18.0.1)

| Setting | Default |
|---|---|
| `updateMode` | **`PULL`** |
| `size` | not set |
| `maxTimeToLive` | 300000 ms (see the caveat below) |
| `maxDisconnectionDuration` | 60000 ms |
| `batchSize` / `batchTimeout` | 1000 / 100 ms |

### Which operations are local (Confirmed on 18.0.1)

- The cache starts **empty** and fills **only from reads**. An entry this client wrote is not in
  the cache until it reads it.
- **Local:** `readById`, `read(template)`, `read(SQLQuery)` and `read(template, timeout)` when a
  cached entry matches.
- **Always remote, even when every match is cached:** `readMultiple`, `count`.
- `write`, `take` and `clear` go to the remote space synchronously. A take also removes the entry
  from the cache.
- A single-result read by a non-id field is answered by whichever cached entry matches, even if
  other matches exist only remotely. Use the local cache for reads by id or by a unique field.

### Update modes (Confirmed on 18.0.1)

After another client changes or deletes a cached entry:

| Mode | Changed entry | Deleted entry | Use when |
|---|---|---|---|
| `PULL` (default) | invalidated; next read fetches the new value | invalidated; next read returns `null` | data changes often; keep traffic low |
| `PUSH` | **replaced locally**; reads stay local | invalidated | data changes and reads must stay local |
| `NONE` | **stale forever** | **still returned forever** | only for data that never changes |

### Eviction (Confirmed on 18.0.1)

- `size(n)` bounds the cache by entry count and keeps the most recently read entries (after
  `size(100)` and 300 reads, the first 10 read were gone and the last 10 were cached).
- With no `size`, a client with a 64 MB heap read ~80 MB through a local cache without running
  out of memory: the cache stays within the heap.

### Caveat: `maxTimeToLive` (observed on 18.0.1, cause unknown)

`maxTimeToLive(3000)` is applied, but cached entries were **not expired** 6 s and 15 s later (also
30 s in an exploratory run) in any update mode. Do not rely on it to bound staleness. Use
`PULL`/`PUSH` for data that changes.

---

## Local view

### Java

```java
import com.j_spaces.core.client.SQLQuery;
import org.openspaces.core.space.cache.LocalViewSpaceConfigurer;

LocalViewSpaceConfigurer localViewConfigurer = new LocalViewSpaceConfigurer(remote)
        .addViewQuery(new SQLQuery<>(Trade.class, "status = ?", TradeStatus.OPEN))
        .addViewQuery(new SQLQuery<>(Account.class, "region = ?", "EU"));

GigaSpace localView = new GigaSpaceConfigurer(localViewConfigurer).gigaSpace();
```

### pu.xml

```xml
<os-core:local-view id="localView" space="space">
    <os-core:view-query class="com.example.Trade" where="status = 'OPEN'"/>
    <os-core:view-query class="com.example.Account" where="region = 'EU'"/>
</os-core:local-view>
<os-core:giga-space id="localViewGigaSpace" space="localView"/>
```

At least one `<os-core:view-query>` is required. Other attributes: `max-disconnection-duration`,
`batch-size`, `batch-timeout`, `initial-synchronization-timeout` (default 300000 ms).
`view-query` also accepts `class-name` and `projections` (not tested).

### Behaviour (Confirmed on 18.0.1)

- **Preloaded** with everything matching the view queries when it is created.
- **Every read is local**, including `readMultiple`, `count`, and queries narrower than the view.
- **It never goes to the remote space.** Reading data outside the view returns `null` (or an
  empty result) instantly, even with the grid up. A view is a filtered copy, not a cache in
  front of the space.
- **Follows remote changes:** updated entries are updated, entries that stop matching disappear,
  deleted entries disappear, and new matching entries appear.
- **Read-only:** `write` throws `UnsupportedOperationException: View doesn't support write.`;
  take and clear throw too. Write through a separate plain proxy.

### View queries (Confirmed on 18.0.1)

Accepted: `=`, `AND`, `OR`, `IN (...)`, `LIKE`, and an **empty** `WHERE`.
Rejected with `SQLQueryException: Failed to create template from SQLQuery`: `ORDER BY`,
`GROUP BY`.

**An empty query (`new SQLQuery<>(Account.class, "")`) copies every entry of that type into the
client.** Only use it for small reference types.

### Memory: a view never evicts (Confirmed on 18.0.1)

A view over ~80 MB of data in a client with a 64 MB heap failed with **`OutOfMemoryError`** during
the initial load, in GigaSpaces' own threads, and the view went inactive. With 512 MB it loaded
(210 MB in use right after loading). Size the client heap for the full result of the view
queries, with room to spare. The initial load moves `batchSize` (1000) entries per message, so
large entries also mean large single allocations.

Without an SLF4J provider on the client classpath the cause is invisible: the only symptom is
`SpaceCacheException: LocalView#<n>-<space> is inactive.` Add one (for example `slf4j-jdk14`).

---

## Outages and `maxDisconnectionDuration` (Confirmed on 18.0.1)

- **Grid unreachable, connections closed** (grid process stopped): the local cache keeps serving
  cached entries throughout (possibly stale). The local view serves until it has been
  disconnected longer than `maxDisconnectionDuration`, then **every read throws
  `SpaceCacheException: ... is inactive`**. Code reading from a view must handle it.
- After the space is back, the view **resynchronises by itself** (entries the restarted space
  lost are gone, new ones appear), and the local cache reads normally again.
- **Grid unresponsive but connections open** (e.g. a frozen process): the client does not detect a
  disconnection. Both keep serving local data indefinitely, past `maxDisconnectionDuration`.
- Not tested: updates made elsewhere during an outage.

---

## Common mistakes

| Mistake | What happens |
|---|---|
| Depending on `xap-near-cache` only | compile error; the configurers are in `xap-near-cache-spring` |
| Expecting `readMultiple`/`count` on a local cache to be local | they always go to the remote space |
| Expecting a local view to fall back to the space for data outside it | it returns `null` / empty |
| Writing through a local view | `UnsupportedOperationException` |
| A broad or empty view query over a large type | the whole result is copied into the client heap; `OutOfMemoryError` if it doesn't fit |
| `UpdateMode.NONE` for data that changes | stale entries forever, including deleted ones |
| Relying on `maxTimeToLive` for freshness | entries were not expired in 18.0.1 |
| No `SpaceCacheException` handling around local view reads | reads fail once the view is inactive after an outage |
