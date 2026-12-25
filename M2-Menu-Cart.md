# M2: Menu and cart

**PR:** [#3](https://github.com/taskin-saadman/drive-thru-assistant/pull/3) · **Merged:** 2026-12-25 · **Refs:** D6, D7, D8

## Goal

Give the agent a menu to sell from and a cart that is the only source of truth for what the customer has ordered. The model chooses which tool to call. The code checks every option against the menu, computes every price and keeps the order consistent.

## What was built

| Package | File | Contents |
| --- | --- | --- |
| `menu/` | `models.py` | `MenuItem`, `Modifier`, `Menu`, and the `MenuError` type |
| `menu/` | `loader.py` | `load_menu(path)`: reads the JSON file and rejects malformed data |
| `cart/` | `order.py` | `Order` and `LineItem`: the cart, its rules and its totals |
| `cart/` | `tools.py` | `TOOL_SPECS` (the five tool definitions) and `CartTools` (the dispatcher) |
| `data/fixtures/` | `menu_sample.json` | The v0.1.0 menu: 15 popular items |

### How the pieces fit

![The menu and cart: the agent edits the order, and the order reads prices from the menu](images/menu-cart.svg)

*The cart never works out a price for itself: it asks the menu. Rejected actions raise `CartError`, which the tools return to the model as an error result. PlantUML source: [`images/menu-cart.puml`](images/menu-cart.puml).*

### The menu

Each item has a name, a category, and prices by size:

- `sizes` holds the à la carte prices. An item sold in one size uses the key `regular`.
- `meal_sizes` holds the full meal prices, where a meal is a main with fries and a drink. An item without `meal_sizes` cannot be ordered as a meal.
- `modifiers` lists the extras and changes, each with its surcharge.

Every price is an integer number of cents, so totals never involve floating-point rounding. The loader rejects negative prices, booleans used as prices, duplicate ids and missing fields, and it names the item in each error message.

### The cart

`Order` holds line items. Each line has a line id, an item id, a size, a quantity, a meal flag and a list of modifier ids.

- **Prices are computed, never supplied.** A line's unit price is the meal price or the à la carte price for its size, plus the surcharge for each modifier. The line total is the unit price times the quantity. The order total is the sum of the line totals.
- **Options are checked before anything changes.** Every add or update is validated first. If anything is wrong, the order stays exactly as it was.
- **Switching a line between meal and à la carte re-resolves its size.** Turning a line into a meal needs a meal size. Turning it back gives the single à la carte size. A size that doesn't fit the new mode is rejected.

### The agent tools

The model sees five tools, each described with a JSON Schema:

| Tool | Purpose |
| --- | --- |
| `search_menu` | Find items by name or category. Returns ids, sizes, meal sizes, modifiers and prices, and says whether results were cut to 10 |
| `add_item` | Add a line, optionally as a meal, with modifiers |
| `update_item` | Change a line's size, quantity, meal flag or modifiers |
| `remove_item` | Remove a line by its line id |
| `get_order` | Return every line and the order total |

Every tool returns a plain dictionary that can be turned into JSON. A rejected action returns `{"error": ...}` with a message the model can read and act on. It is not raised as an exception.

## Design decisions

- **Hand-curated fixture for v0.1.0 (D7).** A full menu import is a separate project. A 15-item file is enough to test and demo the ordering flow, and the loader can be replaced later without touching the cart.
- **JSON for the menu file (D8).** Python reads JSON without any extra dependency, and the nested sizes and modifiers map directly onto it. SQLite would add a database for a menu this small.
- **Integer cents.** Floating-point arithmetic can give totals like `8.549999`. Integer cents are exact.
- **Readable string ids.** Ids like `big-mac` are easy for the model to produce and check, and they stay meaningful when the menu changes. Numeric ids would need a lookup table and would break when items are renumbered.
- **A meal is its own price, not a sum.** Stores price a meal per size, with the main, fries and drink included. Storing the meal price directly avoids a second set of rules that could disagree with the menu.
- **Quantity capped at 99 per line.** Without a cap, one line's total could grow without limit. The tool schemas advertise the same maximum, so the model sees the limit too.
- **A boolean is not a number.** Python treats `True` as `1`, so the cart and loader reject booleans wherever a number is expected.
- **Only argument-binding errors reach the model as "invalid arguments".** A real bug inside a handler is raised, not hidden behind a message that looks like bad input.
- **Substring search for now.** `search_menu` matched names and categories. M3 replaced it with retrieval behind the `Retriever` interface; see [[M3: Retrieval|M3-Retrieval]].

## Testing

- **Menu tests** (`tests/test_menu.py`) cover loading the fixture, meal and size prices, search, price validation, duplicate ids, malformed files, and hashability.
- **Cart tests** (`tests/test_cart.py`) cover adding, updating and removing lines, meal and modifier pricing, quantity limits, and rejected options that leave the order unchanged.
- **Tool tests** (`tests/test_cart_tools.py`) cover each tool's result shape, the error results, and that every result can be turned into JSON.

Each test has a docstring that lists what must hold, so the rules can be read without tracing the assertions.

## How to verify

```bash
uv run pytest tests/test_menu.py tests/test_cart.py tests/test_cart_tools.py
uv run python -c "from pathlib import Path; from drivethru.menu import load_menu; print(len(load_menu(Path('data/fixtures/menu_sample.json')).items), 'items')"
```

The first command should report all tests passing. The second should print `15 items`.

## Known limitations

- **Prices are approximate.** They were taken from a public snapshot and have not been checked against the live menu.
- **The menu is small.** Fifteen items, one store, no breakfast.
- **The modifier list is partial.** Only verified surcharges are included, and meal drink swaps are not modelled.
- **Search was a substring match.** Misspellings and spoken variants did not match until M3 replaced it with retrieval.
