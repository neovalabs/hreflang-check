<h1 align="center">hreflang-check</h1>

<p align="center">
  <strong>Check hreflang return tags, self-references and codes, starting from one URL.</strong>
</p>

<p align="center">
  <img alt="Python 3.8+" src="https://img.shields.io/badge/python-3.8%2B-blue">
  <img alt="Zero dependencies" src="https://img.shields.io/badge/dependencies-0-brightgreen">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-black">
</p>

---

Give it one URL. It fetches that page and the alternates it lists, and checks that they reference each other. Google ignores hreflang annotations that aren't returned: if page A points to B, B has to point back to A.

No API keys. Python only.

## Install

```bash
git clone https://github.com/neovalabs/hreflang-check.git
cd hreflang-check
python3 hreflang_check.py https://example.com/
```

Python 3.8+, standard library only. Nothing to `pip install`.

## What it checks

| Check | Detail |
|---|---|
| **Return tags** | Every page in the set must list every other one, with the language that page gives itself. An `x-default` pointing at the right URL doesn't count as the `en` return tag. |
| **Self-reference** | Each page must list itself. |
| **x-default** | Warns if the set has none. |
| **Code format** | Flags malformed values, and warns on common mistakes like `en-UK` (should be `en-GB`). |
| **Absolute URLs** | Google asks for fully qualified URLs. Relative ones get a warning. |

## Example

```
hreflang reciprocity audit  https://example.com/en
================================================================
  cluster: 3 URL(s), 3 reachable
    · https://example.com/de
    · https://example.com/en
    · https://example.com/fr
----------------------------------------------------------------
  https://example.com/fr
    ✗ missing return tag to https://example.com/en (expected hreflang="en")
----------------------------------------------------------------
  FAIL  ·  1 error(s), 0 warning(s)
```

## Usage

```bash
python3 hreflang_check.py https://example.com/fr/     # start from any locale
python3 hreflang_check.py https://example.com/ --json # JSON output
python3 hreflang_check.py https://example.com/ --max 40  # raise the page limit
```

`--max` defaults to 25 pages. `--version` prints the version. The exit code is 1 when there are errors and 2 if the start URL can't be fetched, so it can fail a build. `--json` gives the URL set, the findings and the counts.

## Limits

- It reads `<link>` tags in the HTML only. Hreflang in HTTP headers or XML sitemaps isn't checked.
- Trailing slashes are ignored when URLs are compared, so a slash mismatch isn't caught.
- The code check is about format, not the ISO lists.
- It doesn't check canonicals, noindex, redirects or status codes of the alternates beyond whether they can be fetched.

## License

MIT license. Made by [Neova Labs](https://neovalabs.net), first published by [SEO ProCheck](https://seoprocheck.com).
