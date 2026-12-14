## Welcome to the Learn Git Branching contributing guide!

We have a pretty relaxed environment in this project so there's no formal template to submit Pull Requests for. Contributions generally fall into two buckets:

### Translations

I welcome all translation improvements or additions! The strings are still stored in big blobs keyed by locale, so you'll be editing them by hand, but it's a lot less awkward than it used to be. Check out [TRANSLATING.md](TRANSLATING.md) for a walkthrough of which files to touch, plus a couple of scripts that tell you what's still missing. Running `node scripts/validate-locale.js <your_locale>` and `yarn lint:strings` before opening a PR is a nice way to catch anything you skipped.

### Bug Fixes, New Features, etc

These are great too! If you are adding new functionality to the git engine, I would try to add some tests in the `__tests__` folder. It's pretty simple, you can just input a bunch of git commands and show the expected tree state afterwards. Run `yarn test` and `yarn lint` before opening a PR.

For bug fixes or CSS/style layout issues, simply attach screenshots of the before and after. For more obscure browsers, targeted CSS rules by browser is a bit more preferred.

Thanks for stopping by!
