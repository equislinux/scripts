# Legacy Bash generation engine

This directory contains the original Bash implementation of the X generation
framework:

- `xgen.sh` — system generations, snapshots, boot entries, bundles, restore;
- `xgen-home.sh` — home dotfile generations;
- `xgen-system.sh` — declarative `system.toml` plan/apply.

The primary engine is now the Rust `xgen` binary. These files are kept only as
the compatibility path for the `x gen` / `x home` shell wrappers and for older
targets that do not have the Rust package yet.

Rules:

- do not add new generation features here; implement them in `xgen` instead;
- keep the existing interfaces working until every `x gen` command is routed to
  the Rust binary;
- this directory is part of the `x-scripts` payload because the shell wrappers
  still source it.
