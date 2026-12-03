# Fallen Trees

## Keep or break

A server option decides what a tree does after it settles (see [Config](Config)):

- **KEEP** (default): it stays in the world as a physics object. You can walk on it, float it down a river, or chop it up.
- **BREAK:** 2 seconds after it settles, it breaks into its logs and whatever its leaves drop.

## Chopping it up

Break the blocks of a fallen tree like any others. Logs on a fallen tree break 25% faster than normal.

To move one first, use the [Log Hook](Log-Hook).

## Decay

Felled trees darken and decompose after 12 real hours (you can change this in the [Config](Config)), so physics objects don't pile up in your world.

- **To keep one forever:** right-click it with a honeycomb to wax it.
- **To undo that:** right-click it with an axe to scrape the wax off.
