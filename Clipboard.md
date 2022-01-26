## Window title and header
<p align="center">[[images/clipboard_header.png]]</p>

### Site label in window title
Label configured for the environment is shown in windows title, making  it easier to identify in OS window list

### Environment header
Label and color configured for the environment are shown in the header

### Shortcuts to Work Page and rule page
The most common task in Clipboard is to open primary page of currently opened Work Object. OOTB it requires scrolling the list of pages and hunting for pyWorkPage.

PDT adds a shortcut to pyWorkPage which can save 2-3 seconds on each use. 
<p align="center">[[images/clipboard_workpage_shortcut.png]]</p>
Shortcut is also provided for rule page
<p align="center">[[images/clipboard_rulepage_shortcut.png]]</p>

### Work Object status in header
pyStatusWork status is exposed in the header.
<p align="center">[[images/clipboard_workobject_status.png]]</p>

### Page class in page header
<p align="center">[[images/clipboard_page_class.jpg]]</p>
Only last part of the class is used due to space constraints.

## Filter page properties and values
PDT allows to filter properties and values which in many cases might be more convenient than using browser search. Filter input has focus set on load so you can type searched phrase immediately after page is shown.
<p align="center">[[images/clipboard_page_filter.png]]</p>

## Wider navigation panel
Makes it more convenient to navigate the Clipboard structure. Disabled by default, you can turn it on in the extension options.
Feature proposed and implemented by [Mariusz Woźnica](https://github.com/woznica1970).

# Feature status
| Feature | Status | Notes |
|---|---|---|
| Site label in window title | OK |  |
| Environment header | OK |  |
| Shortcuts to Work Page and rule page in header| OK |  |
| Work Object status in header| OK |  | 
| Page class in page header | MLP | same to be done for Data Pages |
| Filter page properties and values | OK |  |
| Wider navigation panel  | OK | enable in options
| [Show custom properties values in page header](https://github.com/marcin-l/PegaDevTools/issues/18) | IDEA | |