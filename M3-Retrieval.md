# M3: Retrieval

**PR:** [#5](https://github.com/taskin-saadman/drive-thru-assistant/pull/5) · **Merged:** 2026-12-26 · **Refs:** D1

## Goal

Find the menu items that match what a customer says, and rank the best match first. Each turn, the agent will pass only these items to the model, so the model sees a short, relevant list instead of the whole menu. Retrieval sits behind a `Retriever` interface, so a better ranker can replace the v0.1 one later without changing the callers.

## What was built

| Package | File | Contents |
| --- | --- | --- |
| `retrieval/` | `retriever.py` | `Retriever`: the protocol, `search(query, k)`, which returns matches best first |
| `retrieval/` | `bm25.py` | `BM25Retriever`: the v0.1 implementation, built on BM25 scoring |
| `retrieval/` | `__init__.py` | Public exports for the package |
| `cart/` | `tools.py` | `CartTools` takes an optional retriever and uses it for `search_menu` |
| `menu/` | `models.py` | The substring `Menu.search` is removed; retrieval replaces it |

`tests/test_retrieval.py` covers the ranker over the real fixture.

### How a query is ranked

Each menu item is indexed once, when the retriever is created. Its indexed text is:

- its **name**, counted three times, because a match on the name should count for more;
- its **category**, its **size names** and a **meal** flag for items sold as meals;
- its **modifier names** (for example "bacon").

The contents of a meal (fries, a drink) are not indexed. That stops a meal item from outranking the item it contains.

A query goes through the same normalisation as the index:

1. Lower-case it and strip accents, so "Crème" matches "creme".
2. Split it into words and drop filler words such as "a", "the", "I", "can" and "please".
3. Reduce plurals to one form: "burgers" matches "burger", "fries" matches "fry", and "pies" matches "pie".
4. Also try each pair of adjacent words joined, so "cheese burger" finds Cheeseburger.

Items are then scored with BM25 over those terms. Only items that match at least one word are returned, and ties keep menu order so results are repeatable.

### The agent tool

`search_menu` asks the retriever for 11 matches, returns the first 10 and sets `truncated` when there were more. The tool description tells the model that results are ranked best first.

## Design decisions

- **BM25, not embeddings.** It runs in plain Python with no model, so it doesn't compete with the LLM for the 4 GB GPU. It is deterministic, so the tests are reliable. Embeddings would need a second model and could only be tested with fakes in CI.
- **Standard library only.** The ranker needs no new dependency, in line with the rule that dependencies are added only with approval.
- **Item names count three times.** A customer who says "fries" means the fries item, not an item that merely offers fries as a meal.
- **Meal contents are not indexed.** Otherwise a meal item would match every query for its fries or drink.
- **"Mc" names are indexed with and without the prefix.** "Nuggets" should find McNuggets, and "chicken" should find both chicken items.
- **Adjacent words are also tried joined.** Speech often splits a compound word ("cheese burger"), so the joined form is matched too.
- **Whole-word matching.** A word matches only a whole word in the index. This keeps results focused, at the cost described below.
- **`Menu.search` removed.** Keeping the substring search alongside the new ranker would give two sources of truth for the same tool.

## Testing

`tests/test_retrieval.py` runs against the 15-item fixture and checks:

- **The M3 done criterion:** "large fries" returns the fries item first.
- **Spoken phrasings:** a parametrised list of phrasings, each with the item it must rank first (for example "cheese burger", "nuggets", "quarter pounder", "apple pie").
- **Plurals and accents:** "pie" and "pies" both match, and "creme" finds "Crème Brûlée".
- **Categories and multi-item utterances:** "drinks" returns the drinks, and "a big mac and a coke" returns both items near the top.
- **Edge cases:** unknown words, blank queries, filler-only queries, the `k` limit, and `k` below 1 being rejected.
- **Ties:** equal items come back in menu order.

The `search_menu` truncation test in `tests/test_cart_tools.py` checks that a query matching 11 items returns 10 and sets `truncated`.

## How to verify

```bash
uv run pytest tests/test_retrieval.py
uv run python -c "from pathlib import Path; from drivethru.menu import load_menu; from drivethru.retrieval import BM25Retriever; r = BM25Retriever(load_menu(Path('data/fixtures/menu_sample.json'))); print([i.id for i in r.search('large fries')])"
```

The first command should report all tests passing. The second should print a list starting with `'fries'`.

## Review

The medium code review on PR #5 found five issues. Four were fixed in the PR: plural "pie" matching, accented names, two stopwords, and a misleading test docstring. The fifth, "cheese" not finding Cheeseburger, is a consequence of whole-word matching and is recorded as a known limitation.

## Known limitations

- **Whole words only.** "Cheese" does not find "Cheeseburger", because matching inside words would add noise. It finds the items where cheese is a modifier.
- **No synonyms.** "Soda" won't find "Coke", and "junior burger" (a hamburger) won't find an item unless the menu has a hamburger item. The fixture has none. Synonyms and aliases are v0.3.0 work.
- **No phonetic matching.** Mis-hearings from speech-to-text won't match unless they are spelled the same way.
- **Linear scan.** Each query scores every item. That is fast for a menu of this size and would need an inverted index for a large menu.
