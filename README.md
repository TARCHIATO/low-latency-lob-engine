# Deterministic Limit Order Book Engine

## Deterministic reconstruction under discontinuous feeds

C++20 normalized order-book reconstruction, bounded publication, replay and durable recovery.

## Accepted prefixes, state ownership and recovery

The engineering question is whether live ingestion, replay and restart reconstruct the same authoritative book for the same accepted event prefix. Byte parsing, sequence admission and order mutation have separate interfaces. A malformed message fails admission before becoming a book mutation.

The owner maintains both an order-id index and price-level FIFO membership. A partial cancellation must update quantity consistently in both views. Replacement and deletion must preserve the declared identity and membership invariants. Complete snapshots and ordered journal suffixes provide a recovery boundary. Consumers receive state together with session and sequence context.

```mermaid
flowchart LR
 A[Immutable packet view] --> B[Session and sequence admission]
 B --> C[Protocol decoding]
 C --> D[Normalized event]
 D --> E[Single-owner book transition]
 E --> F[Snapshot and journal boundary]
 E --> G[Bounded publication]
 B --> H[Gap and recovery coordinator]
 H --> B
```

## Event-prefix model

For normalized events $e_n$, reconstruction is $B_{n+1}=F(B_n,e_n)$. Session and feed-sequence admission determine the accepted event prefix. Add, replace, cancel and trade events update price-level aggregates; snapshots must not mix incompatible prefixes. Recovery composes a complete snapshot with its committed journal suffix. Normalization, state mutation and persistence have separate contracts. Bounded and allocation-free behavior applies to documented paths, not every executable. Nasdaq adapters are implementations, not exchange certifications.

## Book structures and ownership

src/, include/, tests/, tools/

[Detailed technical notes](docs/TECHNICAL_NOTES.md) document the implementation and model boundaries.

## Invariants behind the tests

| Contract | Implementation responsibility | Validation concern |
| --- | --- | --- |
| One accepted event prefix | Sequence and session state | Duplicates, gaps and transitions |
| Order index agrees with the book | Owner-thread mutations and pooled lifetime | Event lifecycle and consistency inspection |
| FIFO membership stays reachable | Intrusive price-level queues | Add, replace, partial execution and deletion |
| Recovery starts at a coherent boundary | Complete snapshot and journal codecs | Replay and restart equivalence |
| Publication carries provenance | Bounded publication and interpretation delivery | Consumer/recovery state transitions |

These invariants explain why the suite tests failure and restart boundaries alongside ordinary market events. The performance experiment then measures the cost of the local mutation paths under a declared capacity.

## Memory and tail amplification

The benchmark's default pool and direct-index configuration consumes about **496 MiB** before active price levels. That capacity is a material engineering cost. A deployment needs a deliberate sizing decision. The retained experiment measures one default configuration, so it cannot establish a capacity-scaling curve.

The next plot divides p99 by the mean for each measured path. A large ratio identifies where average latency gives a weak description of tail behavior.

## Performance & Quantitative Results

**Measurement protocol.** Apple M2, macOS 15.7.3, AppleClang 17, C++20 Release unless stated otherwise. The retained local runs had no CPU pinning or frequency control. The harness measures 10,000 calls after 1,000 warm-up calls per scenario with publication disabled.

| Operation | Mean (ns) | p99 (ns) | p99.9 (ns) | Max (ns) |
| --- | ---: | ---: | ---: | ---: |
| Add at existing level | 353.1 | 3416.0 | 9542.0 | 206709.3 |
| Partial cancel | 48.9 | 167.0 | 250.0 | 542.0 |
| Partial execution | 51.1 | 167.0 | 250.0 | 4000.0 |
| Replace order | 86.1 | 208.0 | 250.0 | 375.0 |
| Add new level | 75.8 | 250.0 | 3125.0 | 15500.0 |

![Log-scale dot plot of mean, p99 and p99.9 for five book operations](docs/figures/book-operation-latency.svg)

### Interpretation

Partial cancellation and partial execution both measured **167 ns at p99**. Adding at an existing level reached **3,416 ns at p99** and **9,542 ns at p99.9** in this workload. The difference identifies which path to profile first. The benchmark does not isolate a cause for the longer tail. The default pool and direct order index consume **520,093,696 bytes** (about 496 MiB) before active price levels, a material cost of the configured capacity.

### Validation and limits

The **131-case Release suite** and the **131-case native ASan/UBSan suite** cover book and replay behavior. These timings cover local mutations with publication disabled. An end-to-end feed measurement would need decoding, publication and transport under a specified workload. Tail estimates from 10,000 calls per path have limited resolution. [Raw benchmark](docs/BENCHMARK.log) · [Local validation](docs/LOCAL_VALIDATION.md).

![Ratios of measured p99 to mean for five local book operations](docs/figures/book-tail-amplification.svg)

### What the tail identifies

The add-at-existing-level path has the largest measured p99/mean ratio. A targeted follow-up would vary book occupancy, price-level distribution and order-id locality while holding the event mix fixed. The present data identifies a path worth investigating. It does not isolate a particular cache, allocator or scheduling mechanism. The raw maximum and p99.9 remain visible in the main table.

## Build & Usage

CMake 3.15+, C++20, Python 3; POSIX sockets/mmap for runtime tools.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DLOB_USE_NATIVE_ARCH=OFF
cmake --build build --parallel 4
ctest --test-dir build --output-on-failure
./build/lob-sim pcap examples/minimal.dsl build/minimal.pcap
```

The [local validation record](docs/LOCAL_VALIDATION.md) gives the tested configuration and the scope of its checks.


Benchmark used for the reported measurement:

```sh
./build/performance_benchmark 10000 1000
```

The optional profiles were qualified on the documented host; see [configuration results](docs/OPTIONAL_CONFIGURATIONS.md). Non-host SIMD was rejected explicitly, not benchmarked.

## Related Work & Documentation

- [Technical notes](docs/TECHNICAL_NOTES.md).
- Companion project: [kinetic-lob-engine](https://github.com/TARCHIATO/kinetic-lob-engine).
- [Numerical Accuracy and Model Misspecification in Optimal Execution](docs/NUMERICAL_ACCURACY_AND_MODEL_MISSPECIFICATION.md).
