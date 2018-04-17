# Style lint install guide
This guide assumes you're using SCSS and webpack to bundle your CSS

## Add stylelint packages to project dev dependencies
`yarn add --dev stylelint stylelint-config-standard stylelint-webpack-plugin`

## Add stylelint config file to your project
Copy the file from [here](https://github.com/reservamos/css/blob/master/.stylelint.json) and modify it to fit your needs

## Add scripts to `package.json` to run with a yarn/npm command
```javascript
{
  "dependencies": {
    ···
    // the path should match to where the scss files are in your project
    "stylelint": "stylelint 'src/styles/**/*.s+(a|c)ss'",
    ···
  }
}
```

## Add stylelint plugin to webpack config file to run the linter on build
```javascript
const StyleLintPlugin = require('stylelint-webpack-plugin');

···

{
  plugins: [
    ...
    new StyleLintPlugin({
      // the path should match to where the style lint config file is in your project
      configFile: path.resolve(__dirname, '.stylelintrc.json'),
      // the path should match to where the scss files are in your project
      context: path.resolve(__dirname, 'src/styles')
    }),
    ...
  ]
}
```
