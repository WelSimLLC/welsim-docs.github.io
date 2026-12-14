# Named selection

A **named selection** is a named group of nodes or elements that boundary conditions and loads can be scoped to. A named selection carries deck-side node or element numbers, so a condition scoped to it follows those nodes or elements through the analysis instead of geometry faces.

This page describes where named selections come from and how to work with them. For the scoping property on a condition, see [Setting up boundary conditions](bcs.md#scoping-method).

## Where named selections come from

* **Solver deck import.** Importing a solver deck carries over every `NSET` / `ELSET` as one named selection each, collected under the **Named Selections** group in the tree. Deck import is currently available through scripting and automation only — see [Scripting and automation](../scripting.md).
* **Add NameSelection.** Right-click the **Named Selections** group, or any of its items, and choose **Add NameSelection** to create a named selection with no members. The first one is named `Selection`, the next `Selection01`, and so on.

## The Named Selections group

Named selections live under a **Named Selections** group in the tree, between the Connections group and the Study object. The group is created automatically — by a deck import or by the first **Add NameSelection** — and it can only be deleted once it is empty: delete all of its named selections first, then delete the group.

Each named selection carries the set name and its deck-side ids, shown in the **Import** property group of the Properties View:

| Property | Meaning |
| -------- | ------- |
| Source Set | The set name as written in the source deck |
| Kind | **0** for a node selection, **1** for an element selection |
| Part Index | The body the set refers to (**-1** for the whole deck) |
| Ids | The deck-side node or element numbers |

## Scoping a condition to a named selection

On a boundary condition or load, set the **Scoping Method** property to **Named Selection**. The **Geometry Selection** property hides and a **Named Selection** property appears in its place, listing the named selections that exist in the model at that moment. Pick one to scope the condition to it.

Picking a named selection in the tree highlights its members as point markers in the 3D view. Only one named selection is highlighted at a time: picking another one clears the previous highlight.

## Deleting a named selection

Deleting a named selection removes it from the group. Any condition that was scoped to it resets to **No Selection** — the condition itself is kept, and you can scope it to another named selection or switch the scoping method back to **Geometry Selection**.

## Saving and reloading

The scoping choice — the scoping method and the named selection a condition points at — is saved with the project and restored when the project reopens.

## Limitations

* Deck import is not yet exposed as a menu command; named selections arrive from a deck only through scripting or automation.
* The ids a named selection carries are deck-side numbers. WELSIM resolves them against the current mesh first, and against the source deck file when the mesh numbering does not match.
* **Add NameSelection** creates a named selection without members; members come from a deck import.