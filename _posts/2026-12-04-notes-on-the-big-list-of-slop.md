---
title: "Notes on \"The Big List of Slop\""
date: 2026-12-04 16:50:00 +0900
tags: [ai, code-review, code-quality]
---

[The Big List of Slop](https://ohadravid.github.io/posts/2026-11-list-of-slop/), published on Ohad Ravid's blog *Tea and Bits* on November 30, 2026, is a ranked catalogue of patterns that show up in LLM-written code, each with a "treatment". These are my notes on it: what I think the list is really saying, and what I want to do differently when I write and review code with an AI assistant.

## What the article says

The post opens with a definition that does most of the work:

> Slop: code (or any writing) that is statistically likely but provides no value.

It then lists nine patterns (one has a sub-variant). Each gets two ratings: how machine-made it looks, and how much damage it does, from "meh" through "hazardous" to "ticking time bomb".

| Pattern | In short | Harm rating |
|---|---|---|
| MacGyver Class | A low-level primitive cobbled together from common parts, such as a socket plus a lock, with no clear purpose | Time bomb |
| Validate, Don't Parse | Re-checking a property the code just established instead of putting it in a type | Meh |
| Load-bearing Façade | A wrapper that survives a refactor only because tests still call it | Meh |
| Paranoia-Driven Tests | Tests asserting that unrelated or impossible things do not happen | Hazardous |
| Insanity-Driven Tests | Tests asserting log lines and metric calls | Hazardous |
| Sneaky Dict Side Dish | An untyped dict smuggled alongside the real return value | Time bomb |
| Thesaurus-Oriented Naming | `Nexus`, `Conduit`, `Junction` where `Connection` would do | Hazardous |
| Pinching Keystrokes | Private abbreviations such as `import json as j` | Meh |
| Parsing XML with Regexes | Regexes and chained `replace` calls on structured formats | Hazardous |
| Disposable Reusable Closure | A named, documented, tested abstraction that is used exactly once | Hazardous |

The author also notes that the post itself, code and prose, was written without an LLM.

## Insights

### Slop is not wrong code

Every line of slop is plausible, which is why it gets through review. The sortedness check after building a sorted list is correct. The test that a sum is not 5 passes. The definition puts the problem where it belongs: the code is *likely* but pays for nothing. Its cost lands on whoever reads, runs and maintains it later.

That changes what review is for. "Is this correct?" does not catch slop. "What would break if I deleted this?" does.

### Almost none of it is new

Not-invented-here classes, dict soup, change-detector tests (Google's testing blog wrote about them in 2015) and regexes on XML all predate LLMs. The article says so itself when it points out that `Mock.assert_not_called` has been in Python since 3.5.

What changed is the price. Writing a pointless wrapper, with a docstring and a test, used to take a person twenty minutes, and that effort filtered most of them out. Now it costs nothing to produce, so the filter has to come from the reviewer.

### Each pattern is an addition nobody asked for

Read the list as a whole and one shape repeats: a check, a wrapper, a test, a name or an abstraction that is defensible on its own and required by nothing. Nearly every treatment is the same too. Delete it, or fix the design that made it look necessary.

The author's line about tests applies to all of it:

> Each test must produce shareholder value. You are the shareholder.

### "Looks AI-written" and "is harmful" are separate axes

This is the part I found most useful. The untyped side-channel dict gets the *lowest* machine-made rating in the list and the *highest* harm rating. It looks like something a person in a hurry would write, and it is what the author most regrets shipping.

So hunting for an "AI smell" is the wrong review habit. Code that looks obviously generated is often just fluff. The dangerous code looks ordinary.

## What to watch for when developing

**Ask what requires each new thing.** A new class, closure or interface needs a second caller or a stated reason. If it has one caller, inline it.

**Put invariants in types, or drop the check.** Checking twice is not safer; it adds a second place to be wrong.

**Do not return loose dicts next to real values.** Name the fields.

```python
# Before: callers have to guess the keys
def process_order(order) -> tuple[int, dict]:
    ...
    return total, {"took_ms": took_ms, "skipped": skipped}


# After: the shape is part of the signature
@dataclass(frozen=True)
class OrderResult:
    total: int
    took_ms: float
    skipped: list[str]


def process_order(order) -> OrderResult: ...
```

**Hold tests to a standard.** A test should fail for a bug a user would notice and survive a refactor that changes no behaviour. Tests that assert log text, or that something unrelated did not happen, fail both ways round.

**Use a parser for structured data.** JSON, XML, URLs and SQL all have one. A regex here usually means the data arrived in the wrong shape somewhere upstream, and that is the thing to fix.

**Name things with the plainest word.** Spell names out unless the abbreviation is one everybody already uses, like `np`.

**Clean up after refactors.** If a function is only still alive because its own test calls it, delete both.

**Keep AI diffs small enough to actually read.** Review them as you would a pull request from a stranger, and write the rules above into the agent's instruction file so they apply before the code is generated rather than after.

## Where I would be careful

Three of the rules need a boundary, in my view.

- Validation at a trust boundary (user input, a network response, a file) is not slop. The article's target is re-checking what your own code just guaranteed.
- A log line can be a contract. If an audit trail or an alert depends on it, testing it is reasonable.
- "Always use the full name" is partly taste. The underlying rule is that a reader should not need a glossary.

## Takeaway

The patterns will date as models change. The definition will not. Before merging anything, generated or not, I want to be able to say what it is for and what would break without it.
