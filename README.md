# Nigeria Bank Logos

Logos for Nigerian banks, microfinance banks, mobile money operators and payment service providers, served through the jsDelivr CDN. Each logo is a PNG named by the institution's six-digit NIP (NIBSS Instant Payment) code.

## Files

- `banks.json`: every institution as `{ "code": "<NIP code>", "name": "<name>" }`, sorted by name.
- `logos/<code>.png`: the logo for that code.
- `missing.txt`: codes in `banks.json` that have no logo yet.

## Usage

Request a logo by its NIP code:

```bash
https://cdn.jsdelivr.net/gh/Zfinix/bank-image-cdn@main/logos/<code>.png
```

For example, the GTBank logo (`000013`):

```bash
https://cdn.jsdelivr.net/gh/Zfinix/bank-image-cdn@main/logos/000013.png
```

The bank list itself:

```bash
https://cdn.jsdelivr.net/gh/Zfinix/bank-image-cdn@main/banks.json
```

jsDelivr caches `@main`, so a change can take a while to show up. Pin a commit sha or a release tag instead of `main` so a logo you depend on never changes under you:

```bash
https://cdn.jsdelivr.net/gh/Zfinix/bank-image-cdn@<commit-sha>/logos/000013.png
```

## Contributing

1. Fork the repository and create a branch.
2. Add or replace `logos/<code>.png`, using the six-digit NIP code as the file name, and add the institution to `banks.json` if it is new.
3. Take the logo from the institution's own website or app icon, and say where it came from in the pull request.
4. Remove the code from `missing.txt` if it was listed there.
5. Open a pull request against `main`.

Please consider any licensing or trademark restrictions on the logos you contribute.

## Issues and support

Open an issue on this repository if a logo is wrong, out of date or missing.

## License

This repository is licensed under the [MIT License](LICENSE). By contributing, you agree to distribute your contributions under the same license.
