# Using wivej

This usage guide shows how to run wivej on HTML pages, from a one-off form stats check to a step in a CI job.

```sh
npx wivej sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N pages |
| `--stop` | halt after the first failing check |
