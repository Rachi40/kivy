Accordion: open items that are added with collapse=False

**Before:** an item that is created with `collapse=False` in Python isn't opened:

```python
accordion = Accordion()
for x in range(3):
    accordion.add_widget(AccordionItem(title=str(x), collapse=x != 1))
```

All three items look closed. A tap on the second one doesn't open it either, because its `collapse` is already `False`.

**After:** the item is open from the start. If several items are added like this, the last one is open, as if they had been selected one after the other.

`collapse` is set before the item has an accordion, so `on_collapse` returns early and nobody updates `collapse_alpha`, which decides about the size. `Accordion.add_widget` now takes care of it. In kv the item is added first, so this already worked.

The new tests fail without the change.

Assisted by Claude Code
