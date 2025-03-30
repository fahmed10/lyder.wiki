# Creating a New Project With Lyder

Lyder works with both JavaScript and TypeScript. Choose the language you want to use for your project:
- [JavaScript](#using-javascript)
- [TypeScript](#using-typescript)

## Using JavaScript

## Using TypeScript

Create a new Vite TypeScript project:
```
npm create vite@latest -- --template vanilla-ts
```

Lyder uses babel for preprocessing, so you will need to install the following packages:
```
npm i @babel/core @rollup/plugin-babel @babel/preset-typescript --save-dev
```

Next, install Lyder itself:
```
npm i lyder
```

Now create a `vite.config.js` file and paste the following code into it:
```js
import { defineConfig } from 'vite';
import babel from '@rollup/plugin-babel';

export default defineConfig({
    plugins: [
        babel({
            babelrc: false,
            configFile: false,
            ignore: ["node_modules"],
            extensions: [".js", ".jsx", ".ts", ".tsx"],
            babelHelpers: "bundled",
            presets: ["@babel/preset-typescript"],
            plugins: ["lyder/preprocessor"]
        }),
    ],
})
```

Add these options into your `tsconfig.json` file under `"compilerOptions"`:
```json
"jsx": "react",
"jsxFactory": "Lyder.createElement",
"jsxFragmentFactory": "Lyder.Fragment"
```

Finally, rename your `main.ts` file under the `src` directory to `main.tsx`, and update your `index.html` file accordingly:
```diff
  <body>
    <div id="app"></div>
-     <script type="module" src="/src/main.ts"></script>
+     <script type="module" src="/src/main"></script>
  </body>
```

Now you're ready to get started with Lyder! Check out the [example programs]() to learn more.