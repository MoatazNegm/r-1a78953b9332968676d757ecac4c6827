# Task: a small library that keeps the supplier of every unit of stock

Write `shared/supplierStock.js` (an ES module, pure functions, no imports). CONTRACT.md is fixed; only its parts "Stored
data" and "Library" matter here, the requests are done elsewhere. Another part of the work is written against the exact
names, arguments and results below: do not change them.

## Functions
1. `lotsOf`, `receiveLot`, `takeLots`, `returnLots`, `syncLots` as in CONTRACT.md, and:
   - every function that changes a record keeps the rules of the contract: the lots add up to the stock figure, one lot
     per supplier, reserved units add up to min(quantityReserved, stock), reserved <= quantity, 3 decimals;
   - an old record may hold its figure in `quantity` and have no `quantityInStock`: read it, and when the record is
     changed write `quantityInStock` and delete `quantity`;
   - `receiveLot` with a quantity of 0 or less changes nothing. `takeLots` with 0 or less returns `[]`;
   - `takeLots` without a supplier and with more than is in stock takes what there is. The Error it throws for a lot that
     is too small carries the English text in `message` and an Arabic text in `errorAr`. The result has one entry per lot, in the
     order of the record's lots, also when reserved units of a later lot left first;
   - a quantity that is missing counts as 0;
   - `returnLots` returns how many units came back. `taken` that is not a list gives 0 and changes nothing. Entries that
     are used up are removed from `taken`; it never gives back more than `taken` holds;
   - `syncLots` accepts null or a record without lots (does nothing).
2. `lotQuantity(item, supplierId)`: how many units that supplier's lot holds (`null` = the unrecorded lot), 0 if none.
3. `supplierRef(suppliers, id)`: `{id, name}` as the list `suppliers` has it, or `null` when the id is empty or not on
   the list; a missing `suppliers` list counts as empty. Ids are compared as text.
4. `supplierRefusal(suppliers, id)`: `null` when the supplier is on the list, else `{error, errorAr}` (English and Arabic
   text): one text for a missing id, another for an id that is not on the list.

## A stock figure below zero (the most important rule)
A record can already hold a figure below zero. Adding starts from the stored figure, never from zero:

| in stock | action | in stock after | lots after |
|---|---|---|---|
| -3 | receive 4 from A | 1 | A 1 |
| -3 | receive 8 from A | 5 | A 5 |
| -3 | receive 3 from A | 0 | none |
| -3 | receive 2 from A | -1 | none |
| -3 | `returnLots` with 5 taken from A | 2 | A 2 |

- The new units first fill the shortage; the supplier's lot gets only what is above zero. "None" = an empty list or no field.
- `lotsOf` of a record at or below zero is `[]`. `syncLots`, and `takeLots` without a supplier, leave a figure below zero
  exactly as it is (never raise it to 0). `takeLots` with a supplier throws as for any lot that is too small.

## Success
`test/` holds at least 6 scenarios, all passing with `node test/<file>.mjs`: normal; two suppliers of one part; take and
return; refusal (missing supplier, lot too small, nothing changed); old stock without lots; the table above.
