# Module Bundlers

generate a single js file from the application code to run in browser

### How it works
1. Resolve Dependecies
2. Transform modules (css into js by removing whitespaces(style.dist.css) then link the text in js)
3. Bundling the modules

<sub><sup>Most module bunders have loaders/transform</sup></sub>

`Webpack` maps the module name as key and contents as value in a object
`rollup` copies the code the dependency module to single file
`vite` serve it as module to the browser, vite transforms the pure css to `application/javascript`


## Rollup

export the object or array with options in rollup.config.js

input  
output  
plugins
watch  
