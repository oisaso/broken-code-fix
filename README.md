# Broken code, fixed

![tests](https://github.com/oisaso/broken-code-fix/actions/workflows/tests.yml/badge.svg)

**Six bugs in a small task tracker, each caught by a failing test, then fixed and explained.** They were put there on purpose, and they are the kind that looks fine in review.

![The same seven tests before and after the fixes](docs/preview.png)

## See it for yourself

```bash
cd before && python -m unittest -v      # six of seven tests fail
cd ../after && python -m unittest -v    # all seven pass
```

Both folders have the same tests. Only `tasktracker.py` is different.

## The bugs

| What you'd notice | Why it happened |
|---|---|
| One list grows when another is changed | A default argument shared by every call |
| `café` turns into `cafÃ©` | The file was read with the wrong encoding |
| Page 1 is empty | Pages counted from 1, lists from 0 |
| A new task gets the id of an old one | Ids were made from the length of the list |
| A quote mark in a title ruins the whole file | JSON was put together by hand |
| The app starts empty after a crash | An error was caught and hidden |

[FIXES.md](FIXES.md) has the full story of each: symptom, cause and fix.
