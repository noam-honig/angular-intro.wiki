Steps:
1. Update angular to latest version:
```sh
npm i @angular/cli@latest -g
```
2. Install PWA:
```sh
ng add @angular/pwa
```
3. Make icon font work offline:

Installed https://github.com/marella/material-icons
followed the steps by adding to styles css:
```css
@import 'material-icons/iconfont/material-icons.scss';
```

and removed icon font reference from index.html