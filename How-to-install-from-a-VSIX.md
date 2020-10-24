1. [Create a VSIX](How-to-create-a-VSIX)
2. Switch to the extension pane and click the ellipsis (three dots) to drop the menu.

![menu](https://user-images.githubusercontent.com/5498936/97067517-54e4ef00-1601-11eb-83ef-7cd5eb61fcb6.png)

3. Choose the bottom item _Install from VSIX..._ which opens a file dialog.
4. Find your VSIX, select it and click the _Install_ button.

![file dialog](https://user-images.githubusercontent.com/5498936/97067571-e48a9d80-1601-11eb-91ff-1e9e71888c0a.png)

## IMPORTANT
If you change the code you must bump the version in `package.json` before packaging a new VSIX otherwise VS Code will install from its cache and won't pick up your changes.
