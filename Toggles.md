[[Home]] | Toggles | [[Install]] | [[Extras]]

Sections: [Code Wrap Toggle](#code-wrap-toggle) | [Monospace Font Toggle](#monospace-font-toggle) | [Diff File View Toggle](#diff-file-view-toggle)

GitHub-Dark Script currently includes three toggles:

# Code Wrap Toggle

All code blocks will have an attached icon in the upper right corner (![2015-12-17 22_37_17-ideas issue 1 stylishthemes_github-dark-script](https://cloud.githubusercontent.com/assets/136959/11889424/c92876ac-a50e-11e5-915f-39fec5885442.png))

Clicking this icon will override the global [code wrap](https://github.com/StylishThemes/GitHub-Dark-Script/wiki#code-wrap) setting to either wrap or unwrap the contained code.

While hovering the icon, its color will change:

* Green: Code wrapping is enabled.
* Red: Code wrapping is disabled.

Clicking on the icon will toggle code wrapping for only that block of code.

![code-wrap](https://cloud.githubusercontent.com/assets/136959/13207634/20a15020-d8d6-11e5-9b5d-f41ee651e4bf.gif)

Install this toggle separate from the GitHub-Dark script from [GreasyFork](https://greasyfork.org/en/scripts/18789-github-toggle-code-wrap).

# Monospace Font Toggle

Every comment block will have a monospace font toggle button added to the toolbar.

![monospace-font-toggle](https://cloud.githubusercontent.com/assets/136959/13207492/e105a1b0-d8d4-11e5-8b84-9e35212c8c35.png)

Clicking the toggle button will change the textarea font from the default font to a monospaced font.

When the monospace font toggle is active, the following css is applied:

```css
font-family: Menlo, Inconsolata, "Droid Mono", monospace !important; font-size: 1em !important;
```

Install this toggle separate from the GitHub-Dark script from [GreasyFork](https://greasyfork.org/en/scripts/18787-github-monospace-font-toggle).

# Diff File View Toggle

When viewing a commit diff, a file toggle button is added to each file header.

![diff-collapse-toggle](https://cloud.githubusercontent.com/assets/136959/13208009/4f8550c2-d8da-11e5-8c3d-7ca12b071d06.png)

Click on the toggle button to either collapse or expand that file block:

In "enabled" mode, using <kbd>Shift</kbd> + Click will collapse or expand *all file blocks* to match the last clicked on toggle button.

![diff-collapse](https://cloud.githubusercontent.com/assets/136959/13207980/14076238-d8da-11e5-8ad9-95b0ede74aa3.gif)

An "accordion" mode was added which makes the toggles behave like an accordion.

* When the page is initially open, the top-most file block will stay open while all other blocks will collapse.
* When a collapsed block toggle is clicked, the file will expand and all other blocks will collapse.
* All blocks can still be collapsed, but using <kbd>Shift</kbd> + click won't do anything.

![accordion-mode](https://cloud.githubusercontent.com/assets/136959/15919001/a8d09b58-2dd2-11e6-9564-9489930d3e53.gif)

Try it on [this page](https://github.com/StylishThemes/GitHub-Dark/commit/d410303d93340429c83502bbe5a936ad3b1f3b0d)!

Install this toggle separate from the GitHub-Dark script from [GreasyFork](https://greasyfork.org/en/scripts/18788-github-diff-file-toggle).
