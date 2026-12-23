# Trading OMS/RMS Demo

A C++20 demo application showcasing core **Order Management System (OMS)** and **Risk Management System (RMS)** concepts in trading software.

## Problem

Trading systems need to process orders correctly, deterministically, and with clear risk controls. Building a realistic OMS/RMS from scratch is complex: order matching, lifecycle management, validation, idempotency, pre-trade risk, and observability all interact.

This repository is an **educational C++20 simulation** that incrementally implements core OMS/RMS concepts with synthetic data and deterministic tests. It is **not a production exchange** or a production-ready trading platform.

## Architecture

```mermaid
flowchart LR
    Client[Client / Generator] -->|EngineCommand| ME[MatchingEngine<br/>single-threaded sequencer]
    ME -->|validate| VAL[Validation<br/>instrument specs]
    ME -->|risk + halt + idempotency| OMS[Oms facade]
    OMS -->|pre-trade checks| RISK[RiskCheckPipeline<br/>size/notional/rate/position]
    OMS -->|submit/cancel/replace| OB[OrderBook<br/>price-time FIFO]
    OB -->|events| SINK[EventSink]
    OMS -->|events| SINK
    SINK --> JOURNAL[EventJournal / tests / observers]

    MD[MarketDataSimulator] -->|UDP quotes + seq| UDP[UDP datagrams]
    UDP --> FH[FeedHandler<br/>seq validation + gap detection]
    FH -->|try_push Quote| RB[SpscRingBuffer<Quote>]
    RB -->|consumer| CONS[Downstream consumer]
```

## Design Decisions

- **Integer tick prices (`Price`)**: avoid floating-point precision errors; all prices are integer ticks. See [ADR-001](docs/adr/0001-why-integer-prices.md).
- **Order book data structure**: `std::map` price levels + FIFO `std::list` per level + `OrderId` index for O(1) cancel lookup. See [ADR-002](docs/adr/0002-order-book-data-structure.md).
- **Single-writer sequencer**: `MatchingEngine` processes commands in order on one thread; validation, risk, then matching for deterministic behavior. See [ADR-004](docs/adr/0004-single-writer-design.md).
- **Event journal/replay**: append-only input journal enables deterministic replay/rebuild. See [ADR-003](docs/adr/0003-event-journal-and-replay.md).
- **Composable pre-trade risk**: risk checks implement `RiskCheck` and short-circuit in `RiskCheckPipeline`; OMS enforces halt and idempotency before matching.
- **Deterministic testing**: seeded generators, injectable clocks, and reference-model invariants tests prioritize reproducibility.
- **Clear limitations**: synthetic data, no real market connectivity, no persistence beyond in-memory structures, no auth/multi-process production hardening.

## Implemented Features

### S0.1 - Project skeleton and build
- Reproducible C++20 CMake project.
- Standard directory layout: `include/`, `src/`, `tests/`, `bench/`, `docs/adr/`.
- Strict warnings for GCC/Clang/AppleClang: `-Wall -Wextra -Werror`.
- Minimal executable target: `trading_oms_rms_demo`.

### S0.2 - CI pipeline
- GitHub Actions workflow (`.github/workflows/ci.yml`) on `push` and `pull_request`.
- Build and test matrix: GCC and Clang, `Debug` and `Release` (on `ubuntu-latest`).
- Separate sanitizer jobs: **ASan+UBSan** and **ThreadSanitizer (TSan)**.

### S0.3 - Test harness
- GoogleTest integrated via CMake `FetchContent` (pinned version).
- Tests registered with CTest (`gtest_discover_tests`).
- Smoke test validates the test harness.

### S1.1 - Core domain types
- Strongly typed domain primitives in `include/oms/types.hpp`:
  - `Price` - integer ticks (`int64_t`), floating-point construction is not allowed.
  - `Quantity` - unsigned integer quantity (`uint64_t`).
  - `OrderId`, `AccountId` - typed identifiers.
  - `Side` (`Buy`, `Sell`), `OrderType` (`Limit`), `TimeInForce` (`GTC`, `IOC`).
- `Order` (`include/oms/order.hpp`, `src/order.cpp`) with validated construction:
  - non-zero order/account IDs,
  - positive quantity,
  - positive price for limit orders.
- ADR: [ADR-001 - Why Integer Prices](docs/adr/0001-why-integer-prices.md).

### S1.2 - Events and sink
- Domain events in `include/oms/events.hpp`:
  - `OrderAccepted`
  - `OrderRejected` (with reason)
  - `Fill` (trade/fill event with order id, price, quantity)
  - `OrderCanceled`
  - `CancelRejected` (with reason)
- `Event` as `std::variant` of supported event types.
- `EventSink` interface and `InMemoryEventSink` implementation in `include/oms/event_sink.hpp` for test observation.

### S2.1 - Order book structure
- `OrderBook` (`include/oms/order_book.hpp`, `src/order_book.cpp`) with price-time priority structure:
  - Bids: `std::map<Price, PriceLevel, std::greater<Price>>`.
  - Asks: `std::map<Price, PriceLevel, std::less<Price>>`.
  - Each price level is a FIFO `std::list<Order>`.
- Supports:
  - adding resting orders,
  - querying best bid/ask,
  - querying depth at a side/price level.
- ADR: [ADR-002 - Order Book Data Structure](docs/adr/0002-order-book-data-structure.md).

### S2.2 - Match incoming limit orders
- `OrderBook::submit` matches incoming limit orders against the opposite side.
- Enforces **price-time priority**.
- Executes trades at the **resting order price**.
- Supports **partial fills**.
- Remainder handling:
  - `GTC`: remaining quantity rests in the book.
  - `IOC`: remaining quantity is canceled (`OrderCanceled`).
- Emits domain events during processing (`OrderAccepted`, `Fill`, `OrderCanceled`).

### S2.3 - Cancel order
- `OrderBook::cancel` cancels a resting order by `OrderId`.
- Uses an `OrderId -> location` index for **O(1) lookup** (no full book scan).
- Cancels resting orders and publishes `OrderCanceled`.
- Unknown or already filled orders publish `CancelRejected` with a reason.

### S2.4 - Market orders
- `OrderType::Market` supported in the domain model.
- `OrderBook::submit` executes market orders immediately against best available prices on the opposite side.
- Market orders do not rest in the book; any unfilled remainder is canceled (`OrderCanceled`).
- Tests cover empty book and partial liquidity scenarios.

### S2.5 - Cancel/replace
- `OrderBook::replace` modifies a resting order by `OrderId`.
- **Price change or quantity increase:** loses time priority (re-queued at back of price level).
- **Quantity decrease at same price:** keeps time priority (updated in place).
- Unknown or already filled orders publish `CancelRejected`.

### S2.6 - Invariants and randomized tests
- Seeded randomized order flow tests compare `OrderBook` against a naive reference implementation.
- Checks invariants/properties:
  - book never crossed after matching,
  - FIFO/behavior matches reference event sequence,
  - quantity/depth state matches reference (conservation).

### S3.1 - Order state machine
- Explicit order lifecycle states: `New`, `Accepted`, `PartiallyFilled`, `Filled`, `Canceled`, `Rejected`.
- Explicit transition table and triggers (`Accept`, `Reject`, `PartialFill`, `Fill`, `Cancel`).
- Illegal transitions return an error result; allowed transitions return next state.
- Unit tests cover every allowed and illegal transition.

### S3.2 - Idempotency
- `ClientOrderId` added to domain model; `Oms` facade provides idempotent submit.
- Duplicate `(AccountId, ClientOrderId)` submissions replay the original result without reprocessing.
- Duplicate cancels are idempotent: canceling an already-canceled order returns `OrderCanceled` again instead of rejection.
- Canceling an already filled (not canceled) order remains rejected.

### S3.3 - Validation
- `RejectReason` enum with distinct reasons: `InvalidQuantity`, `InvalidPrice`, `InvalidTickSize`, `InvalidLotSize`, `UnknownSymbol`.
- `validate_order` validates raw `OrderRequest` (and `Order`) against instrument specs (tick size, lot size, known symbol).
- Early OMS validation checks positive quantity/price, tick/lot alignment, and known symbol.

### S3.4 - Journal and replay
- Append-only `EventJournal` records order-processing inputs (`Submit`, `Cancel`, `Replace`).
- `replay` applies entries in original order to a fresh `OrderBook`, reproducing identical state/events (determinism test).
- ADR: [ADR-003 - Event Journal and Replay](docs/adr/0003-event-journal-and-replay.md).

### S4.1 - Risk check pipeline
- Composable pre-trade `RiskCheck` interface and `RiskCheckPipeline`.
- Each check returns pass or reject(reason); pipeline short-circuits on first rejection.
- `Oms` runs risk pipeline before submitting to the book; rejected orders emit `OrderRejected` and do not reach matching.

### S4.2 - Size and notional limits
- `MaxOrderSizeCheck`: rejects orders exceeding configured max quantity.
- `MaxNotionalCheck`: rejects limit orders exceeding configured max notional (`price ticks * quantity`).
- Designed as composable `RiskCheck` implementations to block fat-finger errors pre-trade.

### S4.3 - Position tracking and limits
- `PositionTracker` tracks net positions per account/symbol from fills and tracks open-order exposure.
- `PositionLimitCheck` enforces max long/short limits considering worst-case exposure including open orders.
- `Oms` integrates tracker updates (register/apply events) so positions and exposure stay consistent.
- Tests cover long and short limits and fill-driven position updates.

### S4.4 - Order rate limit
- `RateLimitCheck` enforces a per-account token-bucket rate limit to throttle runaway algorithms.
- Uses an injectable clock so rate-limit behavior is deterministic in tests.
- Designed as a composable `RiskCheck` that rejects orders with `rate limit exceeded` when exhausted.

### S4.5 - Account halt / kill switch
- `Oms` supports halting/resuming accounts (`halt_account`, `resume_account`, `is_account_halted`).
- New orders and replaces for a halted account are rejected with `account halted`.
- Cancels remain allowed so risk/operators can reduce exposure while an account is halted.

### S5.1 - Matching engine facade
- `MatchingEngine` provides a single entry point that processes `EngineCommand`s (`Submit`, `Cancel`, `Replace`) in order.
- A single-threaded sequencer applies validation, risk, then matching; the same input sequence produces deterministic output.
- ADR: [ADR-004 - Single-Writer Design](docs/adr/0004-single-writer-design.md).

### S5.2 - SPSC ring buffer
- `SpscRingBuffer<T>` provides a bounded lock-free single-producer/single-consumer queue for gateway-to-engine handoff.
- `try_push`/`try_pop` are wait-free; memory ordering is documented in the header (acquire/release on head/tail indices).
- Stress-tested with concurrent producer/consumer tests and a dedicated ThreadSanitizer CI job.

### S6.1 - Order flow generator
- `OrderFlowGenerator` produces a reproducible, seeded synthetic workload as `EngineCommand`s.
- Configurable mix includes passive new limit orders, aggressive crossing limit orders, and cancels.

### S6.2 - Latency measurement
- `bench/latency_bench.cpp` measures per-`MatchingEngine::process` command latency on a reproducible seeded workload.
- Reports warm-up phase and percentile latencies: p50, p90, p99, p99.9, max.
- Results below are honest local measurements from this machine/build (not normalized or cherry-picked). Latency tails/max are OS-noisy on a desktop OS.

**Environment**
- Hardware: Apple M5 Pro (Mac17,9, arm64)
- OS: Darwin 27.0.0 (macOS)
- Compiler: Apple clang 21.0.0 (clang-2100.4.1.1), target arm64-apple-darwin27.0.0
- Build: `Release` (`-O3` via CMake Release defaults), `CMAKE_CXX_STANDARD=20`

**Command**
```bash
cmake -S . -B build-release -DCMAKE_BUILD_TYPE=Release
cmake --build build-release --target latency_bench -j4
./build-release/bench/latency_bench
```

**Results (seed=42, warm-up=5000, measured=50000; median of 10 runs)**

| Metric | ns (median of 10) |
|---|---:|
| p50 | 125.0 |
| p90 | 208.5 |
| p99 | 896.0 |
| p99.9 | 1521.0 |
| max | 95041.5 |

The same workload was also built and run on **Linux (Ubuntu 24.04, g++ 13.3.0, aarch64)** inside Docker; see [Benchmark Results](#benchmark-results) for the Linux median-of-10 table and environment notes.

### S6.3 - Optimization pass
- **Profile first:** baseline measured with `/usr/bin/time -l` on `./build-release/bench/latency_bench` (same seed/config/build as S6.2). The main avoidable churn was event-sink vector growth/reallocations in the benchmark sink and per-submit `CaptureSink`.
- **Change:** added `InMemoryEventSink::reserve(size_t)`, reserved `commands.size() * 4` in `bench/latency_bench.cpp`, and reserved `4` events in OMS `CaptureSink` (`src/oms.cpp`). No behavior change.
- **Before/after (same machine/compiler/build, one measured run each; memory/instructions are the acceptance signal, not latency):**

| Metric | Before | After |
|---|---:|---:|
| peak memory footprint bytes | 49709440 | 32293224 |
| page reclaims | 3252 | 2193 |
| instructions retired | 283105775 | 241497468 |

Notes: the memory/instruction reduction is consistent with removing sink reallocations. Latency percentiles were sampled but are OS-noisy on this desktop macOS machine (single-run tails/max vary run-to-run), so latency was not used as the pass/fail signal for this change; see S6.2 for median-of-10 latency measurements.

### S7.1 - Market data simulator
- `MarketDataSimulator` generates reproducible synthetic quotes with monotonic sequence numbers (`Quote`: seq, symbol, bid/ask, bid/ask qty).
- `encode_quote`/`decode_quote` provide a fixed-size native-byte-order wire format for UDP payloads.
- `UdpMarketDataSender` sends encoded quotes as UDP datagrams to a configured host/port.

### S7.2 - Feed handler
- `FeedHandler` receives datagrams, decodes quotes, validates sequence numbers, detects gaps, and pushes parsed quotes into an `SpscRingBuffer<Quote>`.
- Tracks stats for invalid datagrams, gap events/missing sequences, duplicates/late messages, pushed, and dropped (ring full).

### S8.3 - Demo scenario CLI
- `scenario_cli` replays a line-based scenario file through `MatchingEngine` and prints trades/rejections/cancels and final book state.
- Supports `INSTRUMENT`, `SUBMIT`, `CANCEL`, and `REPLACE` commands; sample scenario provided in `scenarios/sample.scenario`.

## Project Structure

```text
.
├── .github/workflows/
│   └── ci.yml                        # CI: build/test matrix + ASan/UBSan + TSan jobs
├── bench/
│   ├── CMakeLists.txt                # Benchmark targets
│   └── latency_bench.cpp             # Per-command latency benchmark
├── docs/
│   └── adr/
│       ├── 0001-why-integer-prices.md
│       ├── 0002-order-book-data-structure.md
│       ├── 0003-event-journal-and-replay.md
│       └── 0004-single-writer-design.md
├── scenarios/
│   └── sample.scenario               # Sample replay scenario
├── include/
│   └── oms/
│       ├── event_sink.hpp            # EventSink interface + in-memory sink
│       ├── events.hpp                # Domain events and Event variant
│       ├── feed_handler.hpp          # UDP/datagram feed handler with seq gap detection
│       ├── journal.hpp               # Append-only event journal and replay
│       ├── market_data.hpp            # Synthetic market data quotes and UDP sender
│       ├── matching_engine.hpp       # Single-entry sequencer: validation, risk, matching
│       ├── oms.hpp                   # OMS facade with idempotent submission
│       ├── order.hpp                 # Order model with validation
│       ├── order_book.hpp            # Order book API
│       ├── order_flow_generator.hpp   # Seeded synthetic workload generator
│       ├── order_state.hpp           # Order lifecycle state machine
│       ├── position.hpp              # Position tracking and position limits
│       ├── risk.hpp                  # Composable pre-trade risk checks
│       ├── spsc_ring_buffer.hpp      # Bounded lock-free SPSC queue
│       ├── types.hpp                 # Strong domain primitives/enums
│       └── validation.hpp            # Order validation and reject reasons
├── src/
│   ├── feed_handler.cpp             # Feed handler sequence validation and gap detection
│   ├── journal.cpp                   # Journal append/replay implementation
│   ├── main.cpp                      # Demo executable entry point
│   ├── market_data.cpp               # Market data simulator and UDP sender
│   ├── matching_engine.cpp           # Matching engine facade/sequencer
│   ├── oms.cpp                       # OMS idempotency facade
│   ├── order.cpp                     # Order validation/formatting
│   ├── order_book.cpp                # Add/match/cancel/replace/depth logic
│   ├── order_flow_generator.cpp      # Synthetic workload generation
│   ├── order_state.cpp               # Order lifecycle transition table
│   ├── scenario_cli.cpp              # Scenario replay CLI
│   └── validation.cpp                # Order validation rules
├── tests/
│   ├── cancel_test.cpp
│   ├── events_test.cpp
│   ├── feed_handler_test.cpp
│   ├── idempotency_test.cpp
│   ├── invariants_test.cpp
│   ├── journal_test.cpp
│   ├── market_data_test.cpp
│   ├── market_order_test.cpp
│   ├── matching_test.cpp
│   ├── matching_engine_test.cpp
│   ├── order_book_test.cpp
│   ├── order_flow_generator_test.cpp
│   ├── order_state_test.cpp
│   ├── position_test.cpp
│   ├── rate_limit_test.cpp
│   ├── account_halt_test.cpp
│   ├── replace_test.cpp
│   ├── risk_limits_test.cpp
│   ├── risk_test.cpp
│   ├── spsc_ring_buffer_test.cpp
│   ├── smoke_test.cpp
│   ├── types_test.cpp
│   └── validation_test.cpp
├── CMakeLists.txt
└── README.md
```

## Requirements

- CMake >= 3.20
- A C++20-compatible compiler:
  - GCC
  - Clang / AppleClang

## Build

Configure and build from the repository root:

```bash
cmake -S . -B build
cmake --build build
```

Run the demo executable:

```bash
./build/trading_oms_rms_demo
```

Run the scenario replay CLI:

```bash
./build/scenario_cli scenarios/sample.scenario
```

## Test

Run all tests with CTest:

```bash
ctest --test-dir build --output-on-failure
```

Current test suites cover:
- smoke/harness sanity,
- domain types and order validation,
- events and in-memory event sink,
- order book structure/depth/best prices,
- matching behavior (no match, exact, multi-level sweep, partial fill, GTC/IOC),
- market order behavior (empty book, partial liquidity, best available prices),
- cancel/replace behavior (priority loss/keep rules),
- cancellation behavior (success, unknown/filled, FIFO preservation),
- seeded randomized invariants against a naive reference implementation,
- order lifecycle state machine transitions (allowed and illegal),
- idempotent submission and duplicate cancel behavior,
- order validation with distinct reject reasons,
- append-only journal replay determinism,
- composable pre-trade risk checks with short-circuit rejection,
- max order size and max notional fat-finger limits,
- position tracking and per-account/symbol position limits (long/short),
- per-account token-bucket order rate limiting with deterministic clock injection,
- account halt/kill switch (new orders/replaces rejected, cancels allowed),
- matching engine facade sequencing commands with validation, risk, then matching deterministically,
- bounded SPSC ring buffer with wait-free producer/consumer operations and concurrent stress tests,
- reproducible seeded order-flow generation with passive, aggressive, and cancel commands,
- market data simulator generating deterministic sequenced quotes and UDP send/receive round-trip,
- feed handler sequence validation, gap/duplicate detection, and ring-buffer push/drop behavior.

## Benchmark Results

Measured with `bench/latency_bench.cpp` (seeded workload, per `MatchingEngine::process` command). Results are honest local measurements; latency tails/max are OS-noisy on a desktop OS.

**Environment (local benchmark run)**
- Hardware: Apple M5 Pro (Mac17,9, arm64)
- OS: Darwin 27.0.0 (macOS)
- Compiler: Apple clang 21.0.0 (clang-2100.4.1.1), target arm64-apple-darwin27.0.0
- Build: Release (`CMAKE_CXX_STANDARD=20`)

CI builds and tests also run on **Ubuntu Linux** (`ubuntu-latest`, GCC/Clang) — see [Continuous Integration](#continuous-integration).

**Latency (S6.2, seed=42, warm-up=5000, measured=50000; median of 10 runs) — macOS (local)**

| Metric | ns (median of 10) |
|---|---:|
| p50 | 125.0 |
| p90 | 208.5 |
| p99 | 896.0 |
| p99.9 | 1521.0 |
| max | 95041.5 |

**Latency (same workload/config; median of 10 runs) — Linux (Docker, Ubuntu 24.04)**

Environment: Ubuntu 24.04 container on Docker Desktop (macOS host, Apple M5 Pro), aarch64, `g++ 13.3.0`, CMake 3.28.3, Release (`-O3`), CPU not pinned (`nproc=15` visible to container).

| Metric | ns (median of 10) |
|---|---:|
| p50 | 125.0 |
| p90 | 292.0 |
| p99 | 958.0 |
| p99.9 | 2792.0 |
| max | 576374.5 |

Note: this confirms the benchmark builds and runs on Linux. It is not a bare-metal Linux measurement (runs inside a Docker VM on macOS); for a stricter comparison, run on a dedicated Linux host with CPU affinity fixed (e.g., `taskset`/`isolcpus`).

Repro command (Docker):

```bash
docker run --rm -v "$PWD":/work:ro ubuntu:24.04 bash -lc '
  apt-get update && apt-get install -y --no-install-recommends cmake g++ make ca-certificates git
  cp -r /work /tmp/src && rm -rf /tmp/src/build*
  cmake -S /tmp/src -B /tmp/build -DCMAKE_BUILD_TYPE=Release
  cmake --build /tmp/build --target latency_bench -j2
  for i in 1 2 3 4 5; do echo "--- run $i ---"; /tmp/build/bench/latency_bench; done
'
```

**Optimization pass (S6.3, same workload/config, one measured run each; memory/instructions are the clearest signal)**

| Metric | Before | After |
|---|---:|---:|
| peak memory footprint bytes | 49709440 | 32293224 |
| page reclaims | 3252 | 2193 |
| instructions retired | 283105775 | 241497468 |

See S6.2/S6.3 in [Implemented Features](#implemented-features) for full details and latency-variance notes.

## Continuous Integration

GitHub Actions CI (`.github/workflows/ci.yml`) runs on every push and pull request on **Ubuntu Linux** runners (`ubuntu-latest`):

- **Build & Test:** GCC and Clang, in both `Debug` and `Release` configurations.
- **Sanitizers (ASan + UBSan):** runs tests with AddressSanitizer and UndefinedBehaviorSanitizer.
- **ThreadSanitizer (TSan):** runs tests with ThreadSanitizer in a separate job (TSan is incompatible with ASan, so it runs independently).

## Architecture Decision Records

- [ADR-001: Why Integer Prices](docs/adr/0001-why-integer-prices.md)
- [ADR-002: Order Book Data Structure](docs/adr/0002-order-book-data-structure.md)
- [ADR-003: Event Journal and Replay](docs/adr/0003-event-journal-and-replay.md)
- [ADR-004: Single-Writer Design](docs/adr/0004-single-writer-design.md)

## Limitations

- **Educational simulation:** this project is for learning/demo purposes and uses synthetic data/workloads; it is **not a production exchange**.
- **No production connectivity:** no FIX/gateway, real market-data feeds, persistence durability guarantees, or exchange/broker integrations.
- **Simplified model:** single-process, in-memory components; limited instrument/risk/account model; not hardened for adversarial inputs or operational requirements.
- **Performance numbers are contextual:** benchmark results are honest but machine/OS/compiler dependent and can be noisy, especially latency tails/max.

## Development Notes

- The build is configured for C++20 (`CMAKE_CXX_STANDARD 20`, no compiler extensions).
- Compiler warnings are treated as errors for GCC/Clang/AppleClang: `-Wall -Wextra -Werror`.
- The project is developed incrementally, story by story.
