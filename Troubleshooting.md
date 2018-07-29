# Troubleshooting common issues

- [jest.mock hoisting](#jestmock-hoisting)
- [CommonJS compatibility](#commonjs-compatibility)
- [Incomplete `transform` in **Jest** options](#incomplete-transform-in-jest-options)
- [Missing dependencies](#missing-dependencies)
- [React : wrong line numbers](#react--wrong-line-numbers)

---

## jest.mock hoisting

> `cannot call mockImplementation() of ...`

> Modules are not mocked when I use `jest.mock()` in my tests

**Babel Jest** hoist `jest.mock()` calls to the top of the file, and that is done using **Babel**. So if you have `skipBabel: true` in your **TS Jest** options, you must move the `jest.mock` calls to the top of your test file, before the imports.


## CommonJS compatibility

> `cannot call foo() of undefined`

> `...has no property 'default'`

Most likely you're missing `esModuleInterop: true` in the `compilerOptions` of your **TypeScript** config file


## Incomplete `transform` in **Jest** options

> `SyntaxError: import...`

> `SyntaxError: export...`

By default the `transform` option of **Jest** config is pre-defined to use **Babel** for **JavaScript** files. When you set it for **TS Jest** (with `'\\.tsx?$': 'ts-jest'` for example), don't forget to also add one for your **JS** files if you have some which need to be transformed (usually `'\\.jsx?$': 'babel-jest'`).


## Missing dependencies

> I've just installed `ts-jest` and it complains about not finding `babel-jest`

We use **Babel Jest** to hoist `jest.mock` calls and for coverage, so you'll most likely want to either disable it (`skipBabel: true` in **TS Jest** options) or install it (`npm i --save-dev babel-jest` or `yarn add --dev babel-jest`)


## React : wrong line numbers

When using **React** 16 with **Node** version 8, you might see wrong line numbers for errors originating from `tsx` files. There's [an issue with more details on this](https://github.com/kulshekhar/ts-jest/issues/334).
