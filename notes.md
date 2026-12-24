# Lab 9 notes

## Task 1: arrays
1. What does unset() leave behind in the keys of an indexed array?
   `unset()` removes the element without renumbering the remaining elements, leaving a gap in the numeric keys (e.g., removing index `1` from `[0, 1, 2]` leaves keys `0` and `2`).
2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list?
   `array_filter()` preserves the original keys of the matching elements (the records at positions `2`, `3`, and `4`). Wrap the result in `array_values()` to reindex it to `0, 1, 2`.
3. What is the PHP equivalent of JavaScript's map, filter and reduce?
   `array_map()`, `array_filter()`, and `array_reduce()` (standalone functions rather than methods on the array).
4. What does usort need as its second argument, and what does <=> return?
   `usort()` takes a comparison callback function `($a, $b)` as its second argument. The spaceship operator (`<=>`) returns `-1` (left < right), `0` (equal), or `1` (left > right).
5. Why is an array of records the same shape as JSON?
   An indexed array of associative arrays in PHP has the exact same structure as a JSON array of objects (`[{...}, {...}]`), which is also what `json_decode(..., true)` returns.
