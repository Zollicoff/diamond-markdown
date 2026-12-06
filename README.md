<p>
  <img src="docs/pictures/mark.svg" alt="Diamond" width="44" height="44">
</p>

# Diamond

A native Markdown knowledge-base app for macOS and Linux. Notes are plain
Markdown files in a folder you choose, linked to each other with
`[[wikilinks]]`, with the tools to write, find and connect them.

Diamond is written from scratch in Rust and drawn on the GPU with
[GPUI](https://www.gpui.rs) — no Electron, no web view, no account, no
server and no telemetry. It makes no network connections of its own and
follows its own settings, conventions and plugin interface. It is MIT
licensed.

Website: [diamondmarkdown.com](https://www.diamondmarkdown.com)

![Diamond with a project note open: the Markdown on the left, the same note rendered on the right, and beside them the notes that link to it, its outline, tags and properties.](docs/pictures/editor-and-preview.png)

**Status:** in development. There are no packaged releases yet, so you build
it from source. `desktop-rewrite` is the default branch for the native
desktop app; `main` and tag `v1.0.0-rc.4` preserve the project's earlier web
app.

## Try it

```sh
git clone https://github.com/Zollicoff/diamond-markdown.git
cd diamond-markdown
cargo run -p diamond-app -- sample-vault
```

That opens the small vault in this repository, which has a note for each
thing worth trying. Press **Cmd-Shift-P** (Ctrl-Shift-P on Linux) for every
command and its shortcut.

Without a folder, Diamond reopens the last vault, or asks for one the first
time.

### What you need

- **Rust**, from [rustup](https://rustup.rs). It reads the version to use
  from `rust-toolchain.toml`.
- **macOS:** Xcode. Its command line tools alone may be enough; that has
  not been tried.
- **Linux:** the libraries GPUI builds against. On Ubuntu 24.04, which is
  what CI uses:

  ```sh
  sudo apt-get install --no-install-recommends \
    build-essential clang cmake pkg-config \
    libasound2-dev libfontconfig-dev libfreetype-dev libssl-dev \
    libvulkan-dev libwayland-dev libx11-dev libx11-xcb-dev \
    libxcb1-dev libxkbcommon-dev libxkbcommon-x11-dev libzstd-dev
  ```

The first build takes several minutes: it compiles the UI framework.

## What it does

- Notes in tabs and side-by-side panes, saved automatically as you type
- `[[Wikilinks]]`, backlinks, nested `#tags` and a live outline that follows
  the editor
- Go to a note by name (fuzzy match), and full-text search with quoted
  phrases, `tag:`, `path:` and `-` exclusions
- A rendered reading view, and a live preview beside the editor
  (**Cmd-Shift-E** / Ctrl-Shift-E)
- Rename or move a note or folder, with every link to it rewritten
- Daily notes, and templates with date placeholders and date arithmetic
- YAML properties shown and edited beside the note
- Tasks from every note in one list, with `due:YYYY-MM-DD` dates
- `query` fenced blocks rendered as tables computed from notes and their
  properties
- A calendar of daily notes, a local and whole-vault link graph, Markdown
  boards (`## Heading` columns) and freeform canvases (`.canvas.toml`)
- Table commands (insert, align columns, add row/column), bookmarks, and
  versions and sync through your installed `git`
- Pictures open in a tab and embed with `![[image.png]]`; other files open
  in their own app
- Changes made by other programs show up live, with atomic writes, conflict
  protection and a `.diamond/trash` folder so edits are not lost
- Light, dark and system appearance
- Built on Diamond's own plugin interface (all features are built-in plugins)

On an Apple M4 Mac mini, Diamond indexes 10,000 notes in about 125 ms and
searches them in under 12 ms (see [Performance](docs/architecture.md#performance)).

Not there yet: Markdown rendered in place as you type (the preview sits
beside the editor for now), a settings screen, external plugins and packaged
releases. The full list is at the end of [the guide](docs/guide.md#not-built-yet).

## Documentation

- **[diamondmarkdown.com](https://www.diamondmarkdown.com)**: project
  overview and screenshot gallery.
- **[docs/guide.md](docs/guide.md)**: how to use Diamond. Every command and
  shortcut, the syntax for links, search, templates, tasks and queries, and
  the settings files.
- **[docs/architecture.md](docs/architecture.md)**: how the code is laid
  out, the plugin interface, performance, testing, and what is planned.
- **[CONTRIBUTING.md](CONTRIBUTING.md)**: the rules for changes.
- **[SECURITY.md](SECURITY.md)**: what the app can touch, and how to report
  a problem.

## Layout

```
crates/
  diamond-vault   file access: safe paths, atomic writes, watching
  diamond-parse   what a note contains: links, tags, headings, properties
  diamond-index   the vault as a whole: link resolution, search, queries
  diamond-app     the desktop app (binary: diamond)
sample-vault/     a vault to try the app on
docs/             the guide and the architecture
scripts/          release-age.py, the dependency cooling-off check
```

## Development

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
```

CI runs the same three on macOS and Linux. The window tests run headless,
so none of this needs a display.

To see how the window looks without opening it, on macOS:

```sh
cargo run -p diamond-app --features screenshots -- --screenshots sample-vault pictures
```

That draws the app's views off screen and saves a picture of each. The
picture at the top of this page is one of them.

## License

MIT. See [LICENSE](LICENSE) and [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md).
