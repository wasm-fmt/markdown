[![Test](https://github.com/wasm-fmt/markdown/actions/workflows/test.yml/badge.svg)](https://github.com/wasm-fmt/markdown/actions/workflows/test.yml)

# Markdown formatter for WebAssembly

Format Markdown with dprint. A host callback can format code fences and YAML front matter.
Use the JavaScript API or [load the component](#component-hosts) in a host such as Wasmtime.

## Install

[![npm](https://img.shields.io/npm/v/@wasm-fmt/markdown)](https://www.npmjs.com/package/@wasm-fmt/markdown)

```bash
npm install @wasm-fmt/markdown
```

[![jsr.io](https://jsr.io/badges/@fmt/markdown)](https://jsr.io/@fmt/markdown)

```bash
npx jsr add @fmt/markdown
```

## Usage

### Node.js, Deno and Bun

```javascript
import { format } from "@wasm-fmt/markdown";

const input = `#  Hello wasm-fmt

1. markdown
2. clang-format
2. gofmt
2. ruff_fmt
`;

const formatted = format(input, { lineWidth: 80 });
console.log(formatted);
```

### Web

Call `init()` once before formatting. It fetches `markdown_bg.wasm` relative to the web module.

```javascript
import init, { format } from "@wasm-fmt/markdown/web";

await init();

const input = `#  Hello wasm-fmt

1. markdown
2. clang-format
2. gofmt
2. ruff_fmt
`;

const formatted = format(input);
console.log(formatted);
```

### Vite

```javascript
import init, { format } from "@wasm-fmt/markdown/vite";

await init();
console.log(format("#   Hello\n"));
```

## Embedded languages

Pass `{ onFormatEmbedded }` as the third argument to `format` to format code fences and YAML front matter.
The synchronous callback receives `{ source, filename, lineWidth? }`. Return replacement text or `undefined` to skip.
An empty string removes the embedded text. Throwing aborts the current call and leaves the formatter reusable.

Virtual filenames such as `embedded.py` and `embedded.go` reflect the language tag and any custom `tags` mappings.
To dispatch by filename across initialized formatters, use `createFormatterContext()` from `@wasm-fmt/runtime`.

## npm entry points

- `.` selects `./node` for Node.js and Bun, `./bundler` for Deno and Webpack, and `./esm` by default.
- `./node` loads the core from disk on import.
- `./esm` and `./bundler` require support for Wasm source phase imports (`import source`).
- `./web` and `./vite` expose `init()` and `initSync(bytesOrModule)`.
- `./factory` exports `createFormatter(bytesOrModule)` to create an independent instance from the core Wasm.
- `./wasm` resolves to `markdown_bg.wasm`, the core used by the JavaScript bindings.
- `./component` resolves to `markdown.component.wasm` for Component Model hosts.

JSR exposes `@fmt/markdown` and its `/node`, `/esm`, `/bundler`, `/web` and `/factory` subpaths.

## Component hosts

Choose a [GitHub release](https://github.com/wasm-fmt/markdown/releases) that includes `markdown.component.wasm`
or extract `package/markdown.component.wasm` from the npm tarball.
Load this file directly in Wasmtime. It embeds `markdown_bg.wasm` and runs without Node.js.

Use the [Bridge `plugin-with-host` world](https://github.com/wasm-fmt/bridge/blob/v0.2.1/wit/bridge.wit)
from `wasm-fmt:bridge@0.2.0`. Provide the synchronous `host.format-embedded` import.
Return `ok(none)` to leave embedded code unchanged or `ok(some(text))` to replace it.

Call `formatter.format` with `ranges` set to `none` for a whole file. Set `config` to `none` for defaults
or encode a JSON object such as `{"lineWidth":80}` as UTF-8 bytes for the `inline` variant.

## Build from source

Install Rust with rustup, Node.js (see `.node-version`) and [just](https://just.systems/).
Run these commands from the repository root to build both Wasm files and the JS bindings in `pkg/`.

```sh
npm install --ignore-scripts --no-package-lock
version=$(node -p 'require("./package.json").devDependencies["@wasm-fmt/bindgen"]')
cargo install wasm-fmt-component --locked --version "$version"
just build
just test-node
```

## Credits

This package uses [dprint-plugin-markdown](https://github.com/dprint/dprint-plugin-markdown).
