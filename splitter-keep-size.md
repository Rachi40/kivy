Splitter: keep the size with rescale_with_parent until the parent is resized

**Before:** with `rescale_with_parent=True`, a splitter ignores its size and shrinks to `min_size` as soon as it's added to its parent:

```python
Splitter(size_hint=(None, 1), width=400, rescale_with_parent=True)
```

It also stays at `min_size` when the window is resized. This only changes once the user has dragged the strip.

**After:** it keeps its size, and keeps its proportion of the parent when the parent is resized.

The proportion was only stored while dragging and was 0 before that. Now it's stored whenever the splitter gets a new size from somewhere else, such as from code or from a double tap on the strip. That happens in the next frame, so that sizes from before the first layout don't count. Sizes that come from the rescaling itself aren't stored, so a splitter that was held at `min_size` or `max_size` gets back to its old proportion.

The new tests cover all four sides and fail without the change.

Assisted by Claude Code
