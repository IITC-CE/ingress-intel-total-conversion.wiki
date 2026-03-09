Please follow the these guidelines. Some are just preference, others are good practice.

Typically, code editors support `.editorconfig`, `eslint.config.js`, and `.prettierrc.json` files which are located in the repository and therefore automatically format your code to match the project style code.

- Use modern JS (ECMAScript 2024 standard).

- [eqeqeq]: use identity operators: `===` and `!==`. [Why do I want this?](http://stackoverflow.com/a/359509/1684530)

- You can use jQuery, but you should favor vanilla JS whenever possible.

- Indentation: 2 spaces.

- enforce [semi]colon.

- _'one true [brace-style]'_ (see also [curly]):
  - opening brace on the same line: `if (blub) {`
  - else clauses: `} else if (blub) {` or `} else {`

- [keyword-spacing]: there should be a space after `if`, `for`, etc.

   E.g. `if (true) { doStuff(); } else { dontDoStuff(); }`

- [spaced-comment]: `// this is a comment`

- [quotes]: Use single-quotes for JavaScript and double-quotes for HTML content.

  Example: `$('body').append('<div id="soup">Soup!</div>');`

- Line length: Soft limit of 160 characters (set in .prettierrc.json with "printWidth": 160), but try to keep them shorter where suitable.

- [no-trailing-spaces]: ensure you remove *all* trailing whitespace before submitting your patch.

  If you editor doesn’t detect those for you, try `grep -nE "[[:space:]]+$" «filename»`

## Editor setup

To enable linting and auto-formatting, first install the project dependencies:

```bash
npm install
```

### Zed

Create `.zed/settings.json` in the project root with the following content:

```json
{
  "languages": {
    "JavaScript": {
      "formatter": {
        "code_actions": {
          "source.fixAll.eslint": true
        }
      }
    }
  }
}
```

This configures Zed to format JavaScript files using ESLint (which respects `// eslint-disable` comments), matching the behavior of CI checks.


[indent]: https://eslint.org/docs/rules/indent
[quotes]: https://eslint.org/docs/rules/quotes#single
[semi]: https://eslint.org/docs/rules/semi
[curly]: https://eslint.org/docs/rules/curly#multi-line
[brace-style]: https://eslint.org/docs/rules/brace-style#1tbs
[keyword-spacing]: https://eslint.org/docs/rules/keyword-spacing
[no-trailing-spaces]: https://eslint.org/docs/rules/no-trailing-spaces
[spaced-comment]: https://eslint.org/docs/rules/spaced-comment
[eqeqeq]: https://eslint.org/docs/rules/eqeqeq
[ES5]: https://www.ecma-international.org/ecma-262/5.1/
