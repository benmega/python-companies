# Python_Companies
Used for locating and gathering of company information.

Companies can be gathered from two sources: by scraping Yellow Pages search results, or by loading a CSV file. Both produce `Company` objects (defined in `cCompany.py`). There is no command-line entry point or `main`; the code is a set of functions to import and call.

## Requirements

- Python 3.5 or later (the code merges dicts with `{**a, **b}`). The CSV file picker uses `tkinter`.
- For the Yellow Pages scraper, a module named `fSoupIt` that provides `soupit(url)`. `fCompanies_from_YP.py` imports it, but it is not in this repository, so the scraper fails with an `ImportError` until you supply it. The scraper calls `findAll` and `find` on the result and reads `.string`, as BeautifulSoup objects allow, so `soupit` is expected to fetch the URL and return a parsed page.

## Usage

Start Python in the repository directory. The modules import each other by plain module name (`from cCompany import Company`), so the directory has to be the working directory or be on `sys.path`.

The `test...` functions below are not automated tests. They read a fixed file name from the current directory, print how many companies were created, and return the result. The CSV files are not part of the repository; supply your own.

### Load companies from a CSV file

Each row is one company, with these columns in this order and no header row:

```
Category,Subcategory,City,Name,Address,Phone,Email
```

```python
from fCompanies_from_CSV import testmakecompanies, usermakecompanies, makecompanies

companies = testmakecompanies()   # reads CompanyList.csv from the current directory
companies = usermakecompanies()   # opens a file dialog to choose the CSV

with open('mylist.csv', 'rt') as f:
    companies = makecompanies(f)  # any open CSV file
```

Each call returns a `set` of `Company` objects. The loader does not skip a header row (it would become a company), does not validate rows, and fails with an `IndexError` on a row with fewer than seven columns. Companies are not de-duplicated.

### Search Yellow Pages

`SearchList.csv` has one search per row: search term, city, state. For example:

```
Computer,Seattle,WA
```

```python
from fCompanies_from_YP import testmakeypscompanies, makeypscompanies, makeypcompanies

companies = testmakeypscompanies()                        # runs every row of SearchList.csv
companies = makeypcompanies('Computer', 'Seattle', 'WA')  # one search
```

`makeypscompanies(f)` does the same as `testmakeypscompanies()` for any open search CSV. All three return a `dict` mapping company name to `Company`, so two listings with the same name collapse into one (across several searches, the first one found is kept).

Each search passes `soupit` a URL on `http://www.yellowpages.com/search`, with the search term and location put into it as given (they are not URL-encoded), and reads the `div` elements with class `info`. From each it takes the business name, street address and, when present, the telephone number. Listings without a street address are skipped. If fetching the page raises any exception, that search quietly returns an empty dict.

The page selectors (`business-name`, `streetAddress`, `telephone`) match Yellow Pages markup from when the code was written; the repository's commits are from 2016. They have not been checked against the current site, so the scraper may return nothing.

## The Company class

`Company(name)` in `cCompany.py` has these attributes, which keep placeholder defaults unless a loader overwrites them:

| Attribute | Default | Set by |
| --- | --- | --- |
| `address` | `123 Example Ave.` | both loaders |
| `phone` | `unknown` | both loaders |
| `email` | `example@example.com` | CSV loader |
| `category` | `unknown` | CSV loader |
| `subcategory` | `unknown` | CSV loader; Yellow Pages loader (the search term) |
| `site` | `http://www.example.com` | neither |
| `createddate` | the date `cCompany` was imported | neither |

Both loaders also add `city`; the Yellow Pages loader adds `state` and `details` (the raw `info` element from the page). Fields a source does not provide, such as `email` and `category` for Yellow Pages results, keep the placeholder values, so do not treat them as real data.

## Files

- `cCompany.py`: the `Company` class.
- `fCompanies_from_CSV.py`: `makecompanies`, `testmakecompanies`, `usermakecompanies`.
- `fCompanies_from_YP.py`: `makeypcompanies`, `makeypscompanies`, `testmakeypscompanies`.
