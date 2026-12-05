# vobek

vobek is a small Python tool for auth guard on HTTP exchanges: it reads input, reports what it finds, and exits with a clear status code.

vobek: compact http utility for auth guard (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about auth guard
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/vobek/releases) and [wiki](https://github.com/fehoz/vobek/wiki)

## Usage

```sh
python -m vobek input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, a 304 response carries no body, so validators matter. Second, header names are case-insensitive but some proxies still mangle them.

## Install

```sh
pip install git+https://github.com/fehoz/vobek
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Vary: Origin is needed when the allowed origin depends on the request.
- A CORS preflight is only sent for non-simple methods or headers.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N requests |

## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

A 304 response carries no body, so validators matter. Header names are case-insensitive but some proxies still mangle them. Access-Control-Allow-Origin cannot be '*' when credentials are included. Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code.

## Example report

```
vobek: request 1: ok - a 304 response carries no body, so validators matter
vobek: request 2: warn - header names are case-insensitive but some proxies still man
vobek: request 3: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
vobek: request 4: warn - Vary: Origin is needed when the allowed origin depends on th
vobek: request 5: ok - a CORS preflight is only sent for non-simple methods or head
vobek: request 6: ok - redirects drop or keep the method depending on the status co
vobek: request 7: fix - a 304 response carries no body, so validators matter
vobek: request 8: ok - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
