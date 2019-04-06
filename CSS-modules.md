Remove reliance on CSS stylesheet from `dist` & use CSS modules to prevent style conflict when combining modules from other team members.

## Setup
1) Move css stylesheet from 'dist' directory to 'src' directory (I put mine in components)
2) Update index.html file to remove stylesheet reference
3) Update stylesheet to only use classes
4) Add extra config to webpack & npm install css-loader
5) Add import statement for styles in App.jsx

## Helpful resources
- https://github.com/css-modules/css-modules
- https://css-tricks.com/css-modules-part-3-react/