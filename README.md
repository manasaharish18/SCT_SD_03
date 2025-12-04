🎯 Purpose
Solve a 9x9 Sudoku puzzle using backtracking.

🔎 Key functions

find_empty(grid): Finds next empty cell (0) and returns (row, col) or None.
valid_choice(grid, row, col, num): Checks row, column and 3x3 box for conflicts.
solve(grid): Recursive backtracking — place a valid number, recurse, backtrack if needed.
♻️ Algorithm

Find an empty cell.
Try numbers 1–9 that pass valid_choice.
Recurse; if dead end, reset cell to 0 and try next number.
Success when no empty cells remain.
🧩 Input / Output

Input: puzzle list of lists (0 = empty).
Output: Prints solved grid rows or "No solution exists."
✅ Notes / Improvements

Works for standard puzzles; could add printing format, validation, or heuristics (MRV) for speed.
