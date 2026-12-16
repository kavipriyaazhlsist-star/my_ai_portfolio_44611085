# AI Coding: Bug Discovery & Fix

## How I Found the Bug
While testing a Pandas filter helper generated for my mini-project, I passed a user query where `max_price` was `None` (no budget limit specified) and `exclude_allergens` was `["nuts"]`. The script threw a `TypeError` because it compared `df["price"] <= max_price` directly without checking for `None`, and case-sensitive string matching missed `"Nuts"` in the dataset.

## AI-Generated Code (Before Fix)

```python
def filter_items(df, max_price, exclude_allergens):
    filtered = df[df["price"] <= max_price]
    for allergen in exclude_allergens:
        filtered = filtered[filtered["allergens"] != allergen]
    return filtered
```

## Fixed Code (After Fix)

```python
def filter_items(df, max_price=None, exclude_allergens=None):
    if df is None or df.empty:
        return df

    filtered = df.copy()

    if max_price is not None and "price" in filtered.columns:
        filtered = filtered[filtered["price"] <= max_price]

    if exclude_allergens and "allergens" in filtered.columns:
        blocked = {str(a).strip().lower() for a in exclude_allergens if a}
        filtered = filtered[
            ~filtered["allergens"].astype(str).str.strip().str.lower().isin(blocked)
        ]

    return filtered
```

## Summary of Fix
Added guard checks for empty DataFrames and `None` budget values, normalized allergen strings to lowercase before exclusion, and avoided mutating the caller's original DataFrame.
