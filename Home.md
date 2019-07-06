# Documentation for `hyper-x`

Here is the documentation for `hyper-x`.

## TOC

- [Usage](#usage)
    - [npm](#npm)
    - [CDN](#cdn)
- [Environment Requirements](#environment-requirements)
- [Getting Start](#getting-start)

## Usage

### npm

1. Use npm to install it as a dependency:

    ```bash
    npm install hyper-x
    ```

2. Import the exports of this lib:

    ```js
    import { /* ... */ } from "hyper-x";
    // or
    const { /* ... */ } = require("hyper-x");
    ```

3. Use them in your code.

### CDN

1. Include one of the following script tags in your HTML file:

    via jsdelivr:

    ```html
    <script type="text/javascript" crossorigin="anonymous" src="https://cdn.jsdelivr.net/npm/hyper-x@latest/dist/hyper-x.umd.min.js"></script>
    ```

    or via unpkg:

    ```html
    <script type="text/javascript" crossorigin="anonymous" src="https://unpkg.com/hyper-x@latest/dist/hyper-x.umd.min.js"></script>
    ```

2. Access the APIs via the `X` global.

    ```js
    const { /* ... */ } = X;
    ```

If you want a specified version, just replace `latest` with that in the url. By the way, it is recommended to use a specified version in production.

For more information about these two CDN sites, visit [www.jsdelivr.com](https://www.jsdelivr.com) and [unpkg.com](https://unpkg.com).

## Environment Requirements

`hyper-x` depends on some features like `Map` and `Promise`. So, if you want to use `hyper-x` in some older environments that don't support them, remember to include a polyfill lib to fix them.

For instance, include [`hpolyfill`](https://github.com/huang2002/hpolyfill) by putting one of the following script tags in your HTML: (It should be loaded before other scripts.)

```html
<!-- via jsdelivr: -->
<script type="text/javascript" crossorigin="anonymous" src="https://cdn.jsdelivr.net/npm/hpolyfill@latest/dist/index.js"></script>
<!-- or via unpkg: -->
<script type="text/javascript" crossorigin="anonymous" src="https://unpkg.com/hpolyfill@latest/dist/index.js"></script>
```

## Getting Start

- [API Reference](API)
