# Rill

Rill is a full-screen terminal text editor written in BALL. It edits source
files, config files, and notes. BALL source files use the `.rill` extension
because Rill edits them.

Part of [BALL](https://github.com/llm-generated-lang/ball), generated for
the [llm-generated-lang research record](https://github.com/llm-generated-lang).

Rill needs the BALL language runtime:
https://github.com/llm-generated-lang/ball

In a BALL checkout with submodules, this repository is at
`subprojects/editor`.

## Run

From the BALL checkout root:

```
python3 ball subprojects/editor/rill.rill notes.rill
```

Build the native binary:

```
python3 ball subprojects/compiler/bounce.rill --native /tmp/rill subprojects/editor/rill.rill
/tmp/rill notes.rill
```

## Keys

- Ctrl-S: save; Ctrl-O: open; Ctrl-N: new file; Ctrl-Q: quit (asks to save)
- Ctrl-F: find; Ctrl-G: go to line; Ctrl-L: redraw
- Menus in the top bar; `^` means Ctrl
- Syntax highlighting for `.rill`, `.rillh`, and `.rillgov` files

## Files

- `rill.rill`: editor source and key handling
- `headers/display.rillh`: display width, syntax highlighting, and text helpers
- `governors/rill.rillgov`: resource governor for Rill

## License

MIT. See `LICENSE`.
