# React JSX Lab: Creating Components

## Description

This lab focused on building a foundational React application from scratch using Functional Components and JSX. Unlike modern "all-in-one" tools like Vite, this lab required a manual setup using Babel to transpile JSX into browser-readable JavaScript. The project demonstrates:

- Creating reusable components (e.g., the Item component).
- Passing data between components using Props.
- Rendering dynamic lists using the `.map()` method.
- Integrating React into a standard HTML DOM structure.

## Challenges Encountered

1. **The require is not defined Error**
   - **Issue:** Babel's default configuration transpiled ES6 import statements into CommonJS `require()` statements. Browsers do not support `require()`, leading to a crash.
   - **Solution:** I had to modify the `.babelrc` configuration by setting `{"modules": false}` to force Babel to keep the code in ES Modules format.

2. **Bare Specifier Resolution**
   - **Issue:** The browser could not find the `react` or `react-dom` libraries. Unlike a Node.js environment, browsers cannot automatically look inside `node_modules`.
   - **Solution:** I implemented an Import Map in the `index.html` file. This acted as a "phone book" for the browser, mapping library names to direct CDN URLs (esm.sh).

3. **File Extensions in Imports**
   - **Issue:** Standard React tutorials often omit file extensions (e.g., `import App from './App'`). However, when running natively in the browser without a bundler, the browser requires the full file path.
   - **Solution:** I explicitly added the `.js` extension to all local imports (e.g., `import App from './App.js'`).

4. **Pathing and 404 Errors**
   - **Issue:** When `index.html` was located in a subfolder, Live Server restricted its access to the `dist` folder located in the parent directory for security reasons.
   - **Solution:** I moved the `index.html` to the root directory so it could correctly access both the `dist` and `src` folders.

## Conclusion

This exercise was a great lesson in the "behind the scenes" of React. While tools like Vite automate these processes, resolving these manual configuration issues provided a much better understanding of Transpilation, Module Systems, and DOM Rendering.
