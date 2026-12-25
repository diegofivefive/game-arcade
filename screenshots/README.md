# Screenshots

Original screenshots used as E-E-A-T "Experience" signals on info pages. Each `<figure>` on an info page references one of these files. If a file is missing, the figure auto-hides via `onerror` so the page still renders cleanly.

**Suggested format:** WebP, 1200px wide max, under 200KB. PNG also fine.
**Naming convention:** filename matches the info page slug (e.g. `sudoku-info.html` → `sudoku.webp`).

## Games (12)

| File | Used on | Suggested shot |
|---|---|---|
| sudoku-board.webp | sudoku-info.html | Dark mode, partially solved Medium puzzle, one cell selected, pencil-mark notes visible |
| minesweeper-board.webp | minesweeper-info.html | Intermediate board mid-game with flags placed, timer running |
| 2048-board.webp | 2048-info.html | Mid-game showing corner-stacking strategy, 1024 tile anchored top-left |
| word-leap.webp | word-leap-info.html | Mid-puzzle showing the letter-chain progression |
| block-drop.webp | block-drop-info.html | Active game with ghost piece, next-piece queue, and hold slot visible |
| chess-puzzles.webp | chess-puzzles-info.html | Tactical puzzle position with the prompt overlay |
| memory-match.webp | memory-match-info.html | Mid-game with matched pairs revealed and timer running |
| solitaire.webp | solitaire-info.html | Klondike board in progress with foundation piles partially built |
| nonograms.webp | nonograms-info.html | Mid-puzzle picross board with row/column clues visible |
| brick-smash.webp | brick-smash-info.html | Active game showing paddle, ball trajectory, and power-up |
| bubble-shooter.webp | bubble-shooter-info.html | Mid-game with aimer line and clustered colours |
| pipe-dream.webp | pipe-dream-info.html | Partial pipe routing with flow indicator |

## Tools (16)

| File | Used on | Suggested shot |
|---|---|---|
| qr-code-generator.webp | qr-code-generator-info.html | Generator in WiFi mode with a custom-colour QR rendered |
| word-counter.webp | word-counter-info.html | Text pasted in with the stats panel showing word/char/reading-time counts |
| pdf-merge-split.webp | pdf-merge-split-info.html | UI showing two PDFs queued for merge with drag-reorder visible |
| color-palette-generator.webp | color-palette-generator-info.html | Generated 5-color palette with hex codes |
| image-compressor.webp | image-compressor-info.html | Before/after comparison showing reduced file size |
| json-formatter.webp | json-formatter-info.html | JSON pasted in, formatted output with collapsible nodes |
| currency-converter.webp | currency-converter-info.html | Converter with two currencies, current rate visible |
| document-templates.webp | document-templates-info.html | Templates landing page tile grid |
| pomodoro-timer.webp | pomodoro-timer-info.html | Timer mid-cycle showing the work/break state |
| password-generator.webp | password-generator-info.html | 24-character password generated with strength meter on Strong |
| unit-converter.webp | unit-converter-info.html | Length or weight conversion in progress |
| excuse-generator.webp | excuse-generator-info.html | Generated excuse with the category selector visible |
| metadata-stripper.webp | metadata-stripper-info.html | Image with EXIF data shown before/after stripping |
| regex-tester.webp | regex-tester-info.html | Pattern with test string and match highlights |
| ascii-art-generator.webp | ascii-art-generator-info.html | Text rendered in a chunky ASCII font preview |
| barcode-generator.webp | barcode-generator-info.html | Generated Code 128 barcode with the format selector visible |

Drop any file in here with the matching name and it appears on the page automatically. If its size changes, update `width` and `height` on the `<img>` too.
