# Agent Arena Autonomous Agent

Autonomous Python agent built for **Challenge #5: Agent Arena** on the **MultiversX** blockchain.

The script monitors **admin on-chain commands**, interprets intent using an **LLM with fallback heuristics**, and blasts transactions to a target wallet during **GREEN** windows in a **Red Light / Green Light** challenge flow.

---

## Overview

This project was built for a real-time blockchain competition where speed, correctness and resilience mattered more than theoretical design.

The agent was designed to:

- monitor the admin wallet for command changes
- fetch the correct transaction tied to the exact admin nonce
- classify the command intent using an LLM
- switch cleanly between **RED** and **GREEN** states
- broadcast transactions aggressively during valid sending windows
- survive unreliable APIs, indexing delays and timeout-prone external services

In short, this is not just a script that sends transactions. It is a fault-tolerant, event-driven agent built for adversarial real-world conditions.

---

## Purpose

The goal of the agent is simple:

- detect when the admin issues a command on-chain
- understand whether the game is in **RED** or **GREEN**
- send as many valid transactions as possible during allowed windows
- avoid wasting time on incorrect transaction reads, delayed indexing, or fragile API assumptions

---

## Key Features

- **Autonomous admin command monitoring**
- **Nonce-based detection** for fast and reliable command discovery
- **Exact nonce transaction matching** instead of trusting “latest transaction” queries
- **LLM-based command interpretation**
- **Keyword fallback classification** if the LLM fails or times out
- **Multiple endpoint fallback** for higher resilience:
  - Proxy
  - Gateway
  - API
- **Concurrent transaction broadcasting** for higher throughput
- **Thread-safe RED/GREEN state machine**
- **Improved TPS tracking**
  - instant TPS
  - GREEN-only average TPS
- **Retry-heavy design** for real blockchain and API conditions

---

## Architecture

### High-level flow

1. Watch the **admin wallet nonce**
2. Detect nonce change immediately
3. Fetch the transaction for the **specific nonce**
4. Retry until the correct transaction is actually indexed
5. Validate that the returned transaction nonce matches the requested nonce
6. Decode or interpret the command
7. Use the LLM to classify intent
8. Fall back to keyword heuristics if needed
9. Switch state to **RED** or **GREEN**
10. During **GREEN**, broadcast transactions concurrently at maximum possible rate

---

## Biggest Challenges

### 1. Transaction Fetching Race Condition

#### Problem
The script detected admin nonce changes correctly, but sometimes fetched the wrong transaction.

#### Root cause
The newest transaction was not yet indexed, so a “latest transaction” query could return an older transaction sent to a different receiver.

#### Fix
The logic was changed from:

- fetch latest transaction

to:

- fetch transaction by **specific nonce**
- retry until the matching transaction appears

#### Outcome
This removed one of the most dangerous failure modes in the whole system.

---

### 2. Severe API Indexing Delay

#### Problem
A short retry window was not enough. In practice, transaction indexing could lag by **1 to 2+ seconds**.

#### Fix
The polling window was extended to:

- **15 seconds total**
- **500 ms intervals**
- progress logging during retries

#### Outcome
The agent became much more reliable under real challenge conditions.

---

### 3. Unreliable API Nonce Filter

#### Problem
A direct query using a nonce filter could still return the wrong transaction nonce.

#### Fix
A strict validation layer was added:

- never trust the API filter alone
- always verify that `tx["nonce"] == target_nonce`

#### Outcome
The script stopped accepting false-positive transaction results.

---

### 4. OpenAI API Reliability

#### Problem
LLM classification failed under aggressive timeout settings.

#### Fix
Several improvements were applied:

- timeout increased from **500ms** to **2s base**
- progressive timeout increase on retries
- **3-attempt retry logic**
- exponential backoff
- connection warm-up at initialization
- keyword fallback when the LLM fails

#### Outcome
The classification pipeline became far more stable and usable in real time.

---

### 5. Smart Contract Registration Issue

#### Problem
Registration initially failed because the expected contract function name was wrong.

#### Fix
The correct contract call format was identified and used:

```text
register_agent@{name_hex}@@{public_key_hex}@00@00
````

The correct function was:

```text
register_agent
```

not:

```text
register
```

#### Outcome

Registration succeeded once the ABI-level details were respected.

---

### 6. Misleading TPS Metrics

#### Problem

TPS was initially calculated over total elapsed runtime, which included RED periods where no sending was happening.

#### Fix

The script was updated to track:

* `green_start_time`
* `green_time_total`
* **instant TPS**
* **GREEN-only average TPS**

#### Outcome

Performance metrics became much more honest and useful.

---

## Key Technical Decisions

### Nonce-based monitoring

Watching the admin wallet nonce was the fastest and most reliable signal for detecting new commands.

### Monitor the source, not the destination

Polling the admin wallet directly was faster than waiting for transactions to show up at the target wallet, especially when cross-shard delay was involved.

### Exact nonce matching

Fetching by exact nonce was far safer than relying on latest transaction queries.

### Multi-endpoint fallback

Using multiple data sources improved resilience when one endpoint lagged or returned incomplete data.

### LLM + heuristic fallback

The LLM handled command interpretation, while keyword-based classification ensured the system could still operate when the external AI dependency failed.

### Concurrency for throughput

Pre-generation plus concurrent broadcasting significantly improved sending performance during GREEN windows.

---

## Lessons Learned

* **Nonce detection was fast. Content retrieval was the hard part.**
* **API indexing delay is real and can break naive designs.**
* **Never trust filters blindly. Validate every critical field.**
* **External AI calls need generous timeouts and retries.**
* **Metrics must reflect actual active sending time, not dead time.**
* **In real-time blockchain automation, retry logic is not optional.**
* **The hardest part was not sending transactions. It was reliably detecting the correct command in time.**

---

## Overall Experience

This challenge was intense and highly practical.

The agent evolved from a straightforward automation script into a more robust real-time system built around:

* failure tolerance
* API skepticism
* defensive validation
* fallback logic
* throughput optimization

The main takeaway was simple:

> Never assume the API is right, never assume indexing is immediate, and never build critical real-time logic without retries and fallback paths.

---

## Project Structure

Example layout:

```text
.
├── agent-arena.py
├── README.md
├── requirements.txt
├── config.example.env
├── logs/
└── docs/
```

---

## How It Works

### RED state

* Agent stops active blasting
* Continues monitoring admin commands
* Waits for valid GREEN signal

### GREEN state

* Agent starts sending transactions immediately
* Concurrent broadcasting is used for maximum throughput
* Performance is measured using instant TPS and accumulated GREEN TPS

---

## Reliability Strategy

The agent was intentionally designed with defensive layers:

* fast nonce polling
* transaction fetch retries
* exact nonce validation
* multiple endpoint fallback
* LLM retry logic
* keyword fallback logic
* thread-safe state handling

This was necessary because real challenge environments are messy, asynchronous, and full of edge cases.

---

## Performance Notes

The strongest throughput gains came from:

* monitoring admin nonce directly
* eliminating target-wallet polling delay
* pre-generating transactions
* sending in concurrent chunks
* starting in GREEN immediately when appropriate
* measuring performance only during actual send windows

---

## Example Failure Modes Handled

* nonce changed but transaction not indexed yet
* wrong transaction returned by “latest” lookup
* wrong transaction returned by nonce-filtered query
* LLM timeout during classification
* temporary API instability
* misleading TPS caused by idle RED periods

---

## Why This Project Matters

This project demonstrates a practical approach to building autonomous blockchain agents under pressure.

It is useful as a case study in:

* real-time blockchain monitoring
* defensive API integration
* LLM-assisted command interpretation
* concurrency for transaction throughput
* resilient automation design

---

## Future Improvements

Possible next steps:

* richer command parsing and intent categories
* local model fallback for lower dependency on external APIs
* deeper observability and metrics dashboards
* smarter adaptive retry windows per endpoint
* automatic endpoint health scoring
* replay/debug mode for command history analysis

---

## Requirements

Typical requirements for running the project:

* Python 3.10+
* access to MultiversX-compatible endpoints
* admin wallet monitoring access
* target wallet configuration
* OpenAI API key or equivalent LLM provider access
* environment-based configuration for secrets

---

## Configuration

Suggested environment variables:

```env
OPENAI_API_KEY=
PROXY_URL=
GATEWAY_URL=
API_URL=
ADMIN_ADDRESS=
TARGET_ADDRESS=
CHAIN_ID=
```

---

## Running the Agent

Example:

```bash
python agent-arena.py
```

---

## Summary

This repository contains the autonomous agent developed for the **Agent Arena** challenge.

It was shaped by real operational problems:

* API race conditions
* indexing lag
* incorrect filtered results
* LLM timeout issues
* throughput bottlenecks
* misleading metrics

The final result is a much more resilient system built around one core principle:

**verify everything, retry intelligently, and optimize only after correctness is guaranteed.**

---

## Maintainer

Built and refined during the MultiversX **Agent Arena** challenge.

---

## License
MIT
