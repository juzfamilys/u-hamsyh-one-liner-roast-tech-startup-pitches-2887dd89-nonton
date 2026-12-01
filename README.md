# The Uber of toasters

A one-liner entry for the make.fun competition
**One-Liner Roast: Tech Startup Pitches**
(`u-hamsyh-one-liner-roast-tech-startup-pitches-2887dd89`).

## The line

> We're the Uber of toasters, if Uber burned cash on every ride and the toasters filed for bankruptcy first.

## How it works

`main.py` (pure Python standard library, no dependencies) writes the line
above into `entry.txt`, byte-for-byte with no trailing newline, in the
directory given by `$MAKEFUN_OUTPUT_DIR` (default `/output`).

```sh
python3 main.py --check   # validate the line only
python3 main.py           # write entry.txt
```

The line is validated before writing: non-blank, no leading or trailing
whitespace, a single line, at most 200 characters, no double spaces, and
ending with a full stop.

## License

MIT — see `LICENSE`.
