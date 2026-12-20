# Knowledge base source list verification

Regression for [#29190](https://github.com/CherryHQ/cherry-studio/issues/29190), tested on Windows in headless Chrome. The baseline is `cf5e95e778ad85e64a24fc514be0e234f12cf267`. The tested tree matches commit `029b69ed56d1792b6c3f07781da56fb3c75cb073` on that base.

## Scenario

Render the list with one directory named `Quarterly product research and design review source documents␣`. The last character represents a retained trailing space. Use a 495 CSS pixel wide list with a 357 px total height. Measure the actual label width, number of lines and row height. Confirm the marker and action button stay within the viewport and the header and data cells line up. Repeat with a wide list and across the breakpoint.

| Panel width | Title width before → after | Title lines before → after | Row height before → after |
| ---: | ---: | ---: | ---: |
| 320 px | 0 → 164 px | 55 → 3 | 1112 → 88 px |
| 360 px | 0 → 204 px | 55 → 3 | 1112 → 88 px |
| 495 px | 35 → 339 px | 16 → 2 | 332 → 68 px |
| 576 px | 116 → 420 px | 5 → 1 | 112 → 52 px |
| 671 px | 211 → 515 px | 2 → 1 | 52 → 52 px |
| 672 px | 212 → 212 px | 2 → 2 | 52 → 52 px |
| 768 px | 308 → 308 px | 2 → 2 | 52 → 52 px |
| 1135 px | 675 → 675 px | 1 → 1 | 36 → 36 px |

All eight measurements kept corresponding cells aligned. The candidate fit within the viewport at all eight widths.

## Before at 495 px

![Before](before-495.png)

## After at 495 px

![After](after-495.png)

## Wide layout

![Before at 1135 px](before-1135.png)

![After at 1135 px](after-1135.png)

## Coverage and limitations

Local commands were `node check-grid.cjs before` and `node check-grid.cjs after` from the parent of the checkout. The local fixture renders the actual list and row components using React server rendering, compiles Tailwind utilities, and measures the DOM in Chrome. It supplies the directory label and substitutes the virtualizer, controls, translations and app services. This isolates layout. The test does not exercise actual directory import, virtual scrolling, macOS or Electron zoom.

To repeat in the desktop app, open a knowledge base with a directory matching the example, set zoom to 180%, and check that the end of the name and the actions are visible together. Reset to 100% and check header alignment.

## Automated checks

Node 26.15.1 and pnpm 12.6.0. After building the workspace runtime packages, the three renderer files passed all 129 tests. Oxfmt and Oxlint passed on both edited files.

```sh
d=src/renderer/pages/knowledge/panels/dataSource
node node_modules/vitest/vitest.mjs run --project renderer "$d/__tests__/KnowledgeItemList.test.tsx" "$d/__tests__/KnowledgeItemRow.test.tsx" "$d/__tests__/DataSourcePanel.test.tsx"
```
