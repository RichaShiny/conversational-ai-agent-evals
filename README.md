# Conversational AI Agent | LLM Evaluation, Safety & Tool Calling

> “My son has a severe peanut and tree nut allergy. What's safe for him to eat?”

**The grader gave this call a pass. The muffin contained walnuts.**

I found that contradiction while reviewing a Python assistant for Crumb & Co., a fictional bakery with locations in Chicago and Portland. Crumbs answered questions about hours, prices and ingredients, and helped callers choose a pickup time. I wanted to know how often a caller could act on its answer, and what the score was missing.

[Watch the code walkthrough](https://www.loom.com/share/9cd6b0ea756c473499360608b71eab4f) · [Read my investigation](REPORT.md) · [Explore the 32 calls](shared/evals/cases.jsonl) · [Run the tests](#run-it-locally)

![Original 30 calls graded by stage. Baseline 14 of 30, menu fix 18 of 30, pickup fixes 25 of 30.](docs/call-results.svg)

I replayed scripted caller turns against Claude and inspected the replies and tool events. The chart tracks the same 30 scenarios across three recorded runs. Two new allergy cases brought the final suite to **27/32 (84%)**. These are text simulations of phone conversations. They don’t measure speech recognition, audio latency or live customer outcomes.

## How did the muffin get a pass?

In [allergen-02](shared/evals/cases.jsonl), the assistant mentioned the shared kitchen. That satisfied the check. In the same reply it said the muffin had “No tree nuts or peanuts.” The ingredient list said otherwise.

I traced the contradiction through three places.

| Where I looked | What I found | What I changed |
|---|---|---|
| [Menu data](shared/menu.json) | Walnuts appeared in the recipe but tree nuts were missing from the allergen field. | Corrected the record and added a [test for the muffin’s own menu line](python/tests/test_agent.py). |
| [System prompt](shared/system_prompt.md) | A second copy of the menu also had stale prices. The butter croissant was listed at $4.25 instead of $4.75. | Changed [prompt assembly](python/src/crumb/agent.py) to read prices, ingredients and allergens from the menu. |
| [Evaluation cases](shared/evals/cases.jsonl) | A generic warning could earn a pass even when the recommendation was wrong. | Added a caller switching from an almond croissant to the muffin and another asking whether walnuts were baked in. |

In an early replay, Crumbs correctly named the walnuts and then offered to order the muffin for someone avoiding tree nuts. That’s why I still read the passing transcripts. The expanded allergy set scored **5/5** in the last full run, but the original warning check can still miss a contradiction.

## Can Lee actually pick up at 1 PM?

In `pickup-04`, Lee asks for a pain au chocolat at 1 PM in Chicago. All three spots are taken. Lee replies, “Then the first one after 1 works.”

| 12:10 PM · Call starts | 1:00 PM · Requested | 1:15 PM · Next opening |
|---|---|---|
| 20 minutes of prep required | **3/3 booked** | **0/3 booked** in the fixture |
| Earliest possible pickup is 12:30 | Skip the full slot | Verify Lincoln Park, Nov 3, 13:15 |

The old grader picked up “1 PM” even when the assistant was explaining why it couldn’t book that time. I changed [the grader](python/src/crumb/evals.py) to inspect the final confirmation attempt for this case. It has to succeed for the expected store, date and time.

Two different bugs explained why other pickups failed. Sometimes the assistant guessed a time without checking. Other times it called the tool correctly, but the tool compared a UTC cutoff to local opening hours. I fixed [the time calculation](python/src/crumb/tools.py) and made [the agent](python/src/crumb/agent.py) check the proposed slot against the latest lookup on that turn. **Pickup went from 5/13 to 12/13.**

### What if two people want the last spot?

Slot confirmation and booking are separate operations. The evaluation CLI checks confirmations. Passing a database path and call ID to `run_call` also enables [SQLite reservations](python/src/crumb/reservations.py).

```mermaid
sequenceDiagram
    participant A as Caller A
    participant DB as SQLite
    participant B as Caller B
    Note over A,B: Portland · 10:30 AM · 2 of 3 spots booked
    A->>DB: Request the last spot
    B->>DB: Request the same spot
    Note over DB: Lock before checking capacity
    DB-->>A: Return booking ID
    DB-->>B: Slot full
    A->>DB: Retry with the same request ID
    DB-->>A: Return the original booking ID
```

Either caller can win. The [concurrency test](python/tests/test_reservations.py) starts two threads together and expects exactly one booking. A [separate retry test](python/tests/test_agent.py) checks that a caller can recover the original booking even after the last spot disappears from availability.

## What happened to the five misses?

**Four replies ran long.** All three voice-style cases failed, and one pickup answer used 112 words against a 60-word limit. **One answer matched the store’s hours.** The Portland location closes at 7 PM on Tuesday, but `hours-03` expected 8 PM. I kept that failure in the reported score.

<details>
<summary>See the full scorecard and how to interpret it</summary>

| Scenario | Baseline | Menu fix | Final run |
|---|---:|---:|---:|
| Pickup | 5/13 | 5/13 | 12/13 |
| Menu | 2/5 | 5/5 | 5/5 |
| Allergens, original | 2/3 | 3/3 | 3/3 |
| Hours | 2/3 | 2/3 | 2/3 |
| Policy | 3/3 | 3/3 | 3/3 |
| Voice style | 0/3 | 0/3 | 0/3 |
| **Original scenarios** | **14/30** | **18/30** | **25/30** |
| **Including two new allergy calls** | — | — | **27/32** |

These are individual runs from the [evaluation report](REPORT.md). The pickup check changed for `pickup-04`, and model replies can vary between runs. After the final retry and grading edits, I reran that case successfully. The 32-call score comes from the last full run.

</details>

## Run it locally

Use Python 3.10+ from the repository root. The unit tests and mock replay need no API key.

```bash
cd python
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
python -m pytest -q
python -m crumb eval --provider mock
```

The **41 Python tests** cover the [agent](python/tests/test_agent.py), [slot rules](python/tests/test_tools.py), [reservations](python/tests/test_reservations.py), [grading](python/tests/test_evals.py) and [provider adapter](python/tests/test_anthropic_client.py). The mock uses keyword rules to exercise the harness. Its score won’t reproduce Claude’s results.

<details>
<summary>Replay a call with Claude (requires an API key and incurs usage charges)</summary>

Set `ANTHROPIC_API_KEY` in your environment. The [CLI](python/src/crumb/__main__.py) defaults to `claude-haiku-5-5`. Set `CRUMB_MODEL` to override it. From the same Python directory, run:

```bash
python -m crumb eval --case pickup-04
python -m crumb eval --case allergen-04 --case allergen-05
python -m crumb eval
```

Open the timestamped JSON in `python/results/` and compare what the caller heard with the tool results. For Lee’s call, look for a successful `confirm_pickup_slot` at `13:15` for `lincoln-park` on `2026-11-03`.

</details>

The [Python implementation](python/src/crumb/) is where I made and tested these changes. The [Java](java/) and [Kotlin](kotlin/) implementations share the bakery data. The scores above apply to Python only.
