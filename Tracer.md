## Running session indicator
Every once in a while we forget we started a tracer session and it is left running while we work on other things. Tracing operation is resource intensive and will cause a slowdown. To remind us that Tracer session is running the window title is animated. 

## Errors and warnings navigation
Similarly to Chrome browser extension created by Piotr Olejniczak PDT can jump to first Error or Message captured. Additionally PDT allows to jump to next or previous error or message by using arrow buttons.

Number of errors is shown when any button is used.

## Hide columns
PDT allows to close less needed columns (_THREAD, INT, RULE#, ELAPSED_) to give a more focused view.

## Row bookmarks
You can highlight a row by right-clicking on a step number.

## Embedded page navigation
Adds sidebar on the left with links to first-level embedded pages

## Page properties sorting
Sort first-level properties alphabetically. Available for Step Page and Parameter Page.

## Tracer options

# Feature status
| Feature | Status | Notes |
|---|---|---|
| Custom environment header | OK | |
| Running session indicator | OK | |
| Hide columns | MLP | DOM elements to be destroyed instead of altering CSS |
| Jump to first error/message | OK | |
| Jump to next/previous error/message | OK | to be enhanced in [Issue 17](https://github.com/marcin-l/PegaDevTools/issues/17) |
| Row bookmarks | MLP | to be enhanced in [Issue 4](https://github.com/marcin-l/PegaDevTools/issues/4) |
| Event page properties - first-level page navigation | OK |  |
| Event page properties - sorting | OK |  |
| [Event page properties - search](https://github.com/marcin-l/PegaDevTools/issues/20) | IDEA | |
| [Event page properties - highlight](https://github.com/marcin-l/PegaDevTools/issues/21) | IDEA | |
| [Open Tracer in tab instead of new windows]((https://github.com/marcin-l/PegaDevTools/issues/15)) | ALPHA | |
| [Find end or start of a call](https://github.com/marcin-l/PegaDevTools/issues/6) | IDEA | |
| [Event count](https://github.com/marcin-l/PegaDevTools/issues/3) | IDEA | low priority |
| [Floating headers](https://github.com/marcin-l/PegaDevTools/issues/1) | IDEA | low priority |
| Configuration profiles | MLP | |
| Additive/subtractive configuration sets | IDEA | |