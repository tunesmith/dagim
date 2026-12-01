# dagim

dagim is a terminal editor for small, single-file directed acyclic graphs.

![dagim demo](docs/demo.gif)

Use dagim for dependency-shaped notes, plans, recipes, and todo graphs that do
not fit cleanly into an outline. It is built for fast keyboard entry, parent and
child linking, graph navigation, and working through the currently unblocked
nodes.

An edge `A -> B` means only that `B` stays blocked until `A` is complete.

## Why

People often think in graphs, but most writing tools make trees cheaper than
graphs. It is easy to reach for a bullet list even when the thing being modeled
has multiple dependencies, shared prerequisites, or several valid paths through
it.

One example is recipes. (Check out the [gumbo example](examples/gumbo.dagim).)
Cookbook recipes are a linear tsort projection of a DAG. Recipes in DAG form can
make parallel prep and dependencies more visible, and collaboration more possible.

dagim is intentionally primitive: one readable text file, one DAG, stable node
IDs, durable completion state, and a small TUI for editing and traversal.

## Install

With Homebrew:

```sh
brew install tunesmith/tap/dagim
```

From source with Go 1.26 or newer:

```sh
go install github.com/tunesmith/dagim/cmd/dagim@latest
```

If `dagim` is not found after installing with Go, add Go's bin directory to
your `PATH`:

```sh
export PATH="$HOME/go/bin:$PATH"
```

## Quick Start

Create or open a graph:

```sh
dagim my-plan.dagim
```

Inside the TUI:

1. Press `a` to add a node.
2. Select a node and press `p` or `c` to add or link a parent or child.
3. Press `r` to see ready nodes: incomplete nodes whose parents are complete.
4. Press `Space` to mark a ready node complete and unblock its children.

dagim prevents cycles by rejecting links that would make an upstream node a
child, or a downstream node a parent. Toggling a node undone also toggles its
completed descendants undone, so completion state stays dependency-valid.

The TUI automatically reloads valid changes made to the file by another
process. The Order remaining view keeps your progress and highlighted item
where possible. Picks that are deleted, completed, or blocked in the updated
graph leave the order. A reload clears undo history for graph edits. Invalid
external contents stay on disk and the TUI reports the error. The TUI also
refuses to autosave over a file that changed unexpectedly.

Open an example graph:

```sh
dagim examples/gumbo.dagim
```

Check a graph without opening the TUI:

```sh
dagim check examples/gumbo.dagim
```

`dagim --check FILE` remains available as a compatibility alias.

## Scriptable Commands

Read graph state without opening the TUI:

```sh
# Incomplete nodes whose parents are complete
dagim ready examples/gumbo.dagim

# All blocked nodes and their incomplete parents
dagim list examples/gumbo.dagim --state blocked

# One node with its state, blockers, parents, and children
dagim show examples/gumbo.dagim slice-andouille-sausage
```

Advance completion state without opening the TUI:

```sh
# Work on a copy of the example
cp examples/gumbo.dagim /tmp/gumbo.dagim

# Complete a ready node and report what became ready
dagim complete /tmp/gumbo.dagim prepare-rice-cooker-press-start

# Preview the completion state a reopen would clear
dagim reopen /tmp/gumbo.dagim prepare-rice-cooker-press-start --dry-run

# Reopen a node and cascade through its completed descendants
dagim reopen /tmp/gumbo.dagim prepare-rice-cooker-press-start
```

`complete` rejects nodes with incomplete parents. `reopen` preserves completion
validity by also reopening completed descendants.

Edit graph structure without opening the TUI:

```sh
# Add a node with existing parents and children; flags are repeatable
dagim add /tmp/gumbo.dagim \
  --text "Toast spices" \
  --parent drain-2-cans-total-diced-canned-tomatoes \
  --child set-spice-bowl-next-gumbo-pot

# Edit text without changing the generated node ID or its links
dagim edit /tmp/gumbo.dagim toast-spices --text "Toast the measured spices"

# Link and unlink existing nodes; arguments are always PARENT CHILD
dagim unlink /tmp/gumbo.dagim toast-spices set-spice-bowl-next-gumbo-pot
dagim link /tmp/gumbo.dagim toast-spices set-spice-bowl-next-gumbo-pot

# Preview, then delete a node and all of its incident edges
dagim delete /tmp/gumbo.dagim toast-spices --dry-run
dagim delete /tmp/gumbo.dagim toast-spices
```

`add` validates all requested links before saving. `link` rejects cycles and,
like the TUI, reopens a completed child and its completed descendants when an
incomplete parent is added. To insert a new node between an existing `A -> B`
edge, add `A -> new -> B`, then explicitly unlink `A -> B`. `delete --dry-run`
reports the node, incident edges, and resulting frontier without saving.

Add `--json` to any scriptable command for structured output. Mutation results
include changed, newly ready, and newly blocked nodes. Flags may appear before or
after positional arguments:

```sh
dagim ready examples/gumbo.dagim --json
dagim list --state ready --json examples/gumbo.dagim
```

The versioned output and compatibility policy are documented in
[CLI JSON Output](docs/cli-json.md).

During development, run these commands directly from a checkout without
installing the binary:

```sh
go run ./cmd/dagim ready examples/gumbo.dagim
```

Print the authoring and agent operating guidelines directly from the CLI:

```sh
dagim guidance
dagim guidance --json
```

The guidance covers concise, self-contained node text, investigations and
completion conditions, blocking prerequisites, and optional use of the `cludia`
CLI for supporting reasoning. Agent operating guidelines cover stable-ID
preservation, inspecting existing nodes to avoid accidental duplicates, and
marking work complete when its condition is satisfied, including when the user
reports completion. The command opens no file and is also listed in `--help`.

## Collections

A collection provides one freely ordered ready view across independent graph
files. Completing a task saves only its source graph, then refreshes the view.
Dependencies never cross files, and each graph's own ordering stays independent.

```sh
# Use any filename or extension; the collection header identifies its type
dagim collection create daily
dagim collection add daily house.dagim --as house
dagim collection add daily work.dagim --as work
dagim daily
```

In the combined TUI, `Space` completes the selected task, `J`/`K` saves its
combined position, `v` includes completed tasks (which `Space` can reopen),
and `/` filters tasks. `Enter` focuses a task, where you can select and follow
its parents or children, including blocked tasks. `Space` completes or reopens
the focused task, `Esc` retraces navigation, and `r` returns to the combined
ready list. Changes from other windows or CLI sessions reload automatically.
Use an individual graph's TUI for graph edits.

Collections also support CLI and agent access:

```sh
dagim ready daily --json
dagim complete daily house:inspect-roof --json
dagim collection move daily house:inspect-roof --before work:review-parser --json
dagim collection list daily --json
dagim collection remove daily work --json
```

Removing a member leaves its graph untouched. Member names qualify stable node
IDs, so IDs and user-written labels such as `D17:` can repeat across files.
Single-graph commands and JSON output remain unchanged. For an unnamed read-only
selection, `ready` and `list` also accept multiple graph paths.

See [Collections](docs/collections.md) for format, ordering, and CLI details.

## File Format

dagim files are source-readable UTF-8 text with stable IDs and useful diffs:

```text
# dagim v1

node prep-rice: Prep rice
  complete

node cook-gumbo: Cook gumbo
  parent prep-rice  # Prep rice
```

Node IDs are generated from node text when you create nodes in the TUI. The text
can be edited later without changing identity.

## Common Keys

- `a`: add node to top
- `Enter`: focus selected node
- `p`: add/link parent to current node
- `c`: add/link child to current node
- `e`: edit current node text
- `x`: unlink selected parent or child
- `d`: delete current node
- `/`: search nodes
- `r`: ready/top view; nodes with no uncompleted parents
- `l`: view leaves; nodes with no children
- `g`: open the read-only left-to-right graph map
- `Space`: toggle done/undone
- `u`: undo the last graph edit in the current session
- `o`: order remaining nodes for an ephemeral sequential list
- `J` / `K`: reorder the selected visible item
- `v`: view completed nodes
- `R`: reset all completion state
- `C`: check diagnostics
- `W`: rewrite IDs/canonical format
- `?`: show help
- `q`: quit

In every text view with a highlighted item, the viewport remains still while
the selection is visible and moves only when the selection crosses an edge.
`PgUp`/`PgDn` advances the logical selection by approximately one rendered page
with a one-line overlap; search and link matches support the same paging.
Textual command footers are separated from the last body row by a blank line and
collapse to essential controls on short terminals. The graph map keeps its
tightly fitted canvas and footer.

In the graph map, `h/l` follows displayed parent/child edges, `j/k` moves
within a rank, and `t` reveals transitive edges that are hidden by default.
Opposite horizontal movement retraces the exact edges just traversed. Inbound
and outbound edges incident to the selected node are highlighted;
mixed-direction junctions remain neutral while shared collinear continuations
stay highlighted. A full-width box beneath the status line shows the selected
node's description while `j/k` keeps its card visible in tall graphs. The
horizontal viewport retains short inbound and outbound edge hints around the
selected card when there is more graph in either direction.

## Etymology

A play on vim: "dag improved", as in a small text tool for DAGs.

## Status

Actively maintained and dogfooded. The `.dagim` file format is versioned
(`# dagim v1`); compatibility should be preserved for v1 files unless a future
format version is introduced.

## License

dagim is licensed under the GNU General Public License v3.0 or later. See [LICENSE](LICENSE).
