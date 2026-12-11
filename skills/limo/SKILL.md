---
name: limo
description: Run JavaScript with full browser Web APIs (DOM, events, fetch, Workers, IndexedDB, OPFS, WebAssembly, Service Workers) from the terminal with limo. Use when executing browser-style JS snippets, scripts, or files, or when DOM, fetch, storage, or other Web API behavior is needed—even when limo is not named.
---

# Run JavaScript in a Browser Environment with limo

limo runs JavaScript in a real browser page (powered by moli) with globals
such as `document` and `fetch`. Entry files, snippets, and stdin all load
through a local HTTP server, so relative URLs, module imports, and CORS
behave as they would in a browser.

## Choose the input

```sh
limo app.js                          # entry file
limo -e 'console.log(1 + 2)'         # code snippet
limo -e 'console.log(await Promise.resolve(3))'
echo 'console.log(1 + 2)' | limo -   # stdin; `-` may be omitted when piped
```

A file and `--eval` cannot be combined. limo reads complete input before
running it; there is no interactive REPL.

## Scripts vs modules

Default execution mode is inferred:

| Input | Mode |
| --- | --- |
| `.mjs` file | ES module |
| `.cjs` file | Rejected; CommonJS unsupported |
| Other files, `--eval`, stdin | Detected from syntax: static `import`/`export` or top-level `await` select module |

`--input-type script|module` takes priority over extension and detection:

```sh
limo --input-type module app.js
limo --input-type module -e 'console.log(import.meta.url)'
```

These are browser ES modules: `require`, `module.exports`, and `node:` built-ins
are unavailable.

## Relative file roots

Local files are served from a root determined by the input:

| Input | Local root |
| --- | --- |
| JavaScript file | The entry file's directory |
| `--eval` or stdin | The current working directory |

Relative URLs passed to `fetch()` or `new Worker()` resolve from this root;
ES module imports resolve relative to the importing module. Keep local
resources inside it. Requests to external sites follow browser CORS rules;
add `--disable-web-security` only when they must bypass CORS.

## Output, completion, and exit codes

- Console messages from the page and its Workers (including `console.warn`
  and `console.error`) are forwarded to stdout.
- limo waits for browser work to become idle before exiting. Clear repeating
  timers and terminate Workers when their work is done. A pending top-level
  `await` alone does not keep the process running.
- Uncaught exceptions print to stderr and exit with code `1`, though some
  exceptions currently do not produce a nonzero exit code.
- Default execution timeout is 10 minutes; bound runs with `--timeout-ms`:

  ```sh
  limo --timeout-ms 5000 app.js
  ```

## Reuse browser state

`--profile-dir` keeps browser data (IndexedDB, OPFS, cookies) on disk; without
it, a temporary profile is used. Browser storage is scoped to an origin, so
keep the same `--port` to access it again:

```sh
limo --port 3000 --profile-dir .limo-profile app.js
```
