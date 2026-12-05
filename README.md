# Sauce Demo

Playwright tests for the public [Sauce Demo](https://www.saucedemo.com/) shop. Page objects, a couple of JSON fixtures, and tests for login and the cart.

```bash
npm install
npx playwright install
npm test
```

`npm run test:headed` opens the browser. `npm run test:login`, `npm run test:login-failure`, and `npm run test:cart` each run one file.

The shop is a public demo. This is a practice suite, not a client project.

The release-gate example is [quarantine-dont-rerun](https://github.com/farhankamalkhan/quarantine-dont-rerun). The writing is at [farhankamalkhan.web.app/blog](https://farhankamalkhan.web.app/blog/).
