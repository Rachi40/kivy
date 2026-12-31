TreeView: clear the selection when a parent of the selected node is removed

**Before:** `remove_node` clears the selection only if the removed node itself is selected. If the selected node is somewhere below it, `selected_node` still returns that node, although it's no longer in the tree. An app that deletes or edits the selected entry then works on one that's gone.

**After:** the selection is cleared in this case too.

The new test covers a selected child, a grandchild, and nodes outside the removed branch, which stay selected. Two of its cases fail without the change.

Assisted by Claude Code
