## Welcome to the Learn Git Branching contributing guide!

We have a pretty relaxed environment in this project so there's no formal template to submit Pull Requests for. Contributions generally fall into two buckets:

### Translations

I welcome all translation improvements or additions! Each translatable string is stored as an object keyed by locale, in `src/js/intl/strings.js`, the level files in `src/levels/` and a few other files.

Read [TRANSLATING.md](TRANSLATING.md) before you start. It lists every file to edit, the helper scripts and a PR checklist. Before opening a translation PR, run:

```bash
node scripts/validate-locale.js <your_locale>
yarn lint:strings
yarn test
```

### Bug Fixes, New Features, etc

These are great too! If you are adding new functionality to the git engine, I would try to add some tests in the `__tests__` folder. It's pretty simple, you can just input a bunch of git commands and show the expected tree state afterwards. Run `yarn test` and `yarn lint` before opening a PR.

For bug fixes or CSS/style layout issues, simply attach screenshots of the before and after. For more obscure browsers, targeted CSS rules by browser is a bit more preferred.

Thanks for stopping by!
