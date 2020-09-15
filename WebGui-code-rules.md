### Import order
1. React+Redux(React, redux, store and e.t.c); 
2. Components and SASS files;
3. Misc.
### CodeStyle
1. When importing *objects/components/modules* or use text inside component's html tag, enclosed in curly brackets `{}`, make sure that you did offset from it.
* Example `import { useStore } from ...`
* Exmaple `<div> { lang.foo.bar } </div>`
2. Always use *JSDoc* to describe what a particular module does at the beginning of the file.
3. Describe each method / config/props via *JSDoc*.
4. Variable names must contain at least 3 characters.
5. Always use function defined components instead of class defined components.
6. Place the opening curly bracket on a new line. (**Only for functions/components!**)
7. Make vertical offset to `return` into component.
