1. If you don't already have the repo then clone it to your machine.
1. Load the extension project into VS Code.
1. If you haven't already then `npm install --global vsce`
1. If you haven't already then `npm install --global gulp`
1. Get your dependencies using `npm i` in the extension workspace folder.
1. You *must* bump the build version in `package.json` each time you package or VS Code will install from cache instead of using your fresh bits.
1. Save your files. Packaging is done from the command line so this won't happen automatically.
1. `gulp package` or `vsce package`

`vsce package` This is faster because it does less. In particular it doesn't process the localisation. Whether that matters depends on what you changed, code or localisation strings.
