# Levi1Queda

I build Wayland tools for Linux and a Wayland SDK for the [Blood](https://blood-lang.org/) language.

## Projects

- **[blood-wayland](https://levi1queda.github.io/blood-wayland/)** — Wayland SDK for Blood with an XML protocol scanner, typed client and server bindings and direct libwayland FFI. Zero C sources. [Source](https://github.com/Levi1Queda/blood-wayland) · [Release 0.1.3](https://github.com/Levi1Queda/blood-wayland/releases/tag/v0.1.3)
- **[Wpet](https://levi1queda.github.io/Wpet/)** — a tiny pixel cat that walks, naps and purrs on your Wayland desktop. Built in Blood with blood-wayland. [Source](https://github.com/Levi1Queda/Wpet) · [Download](https://github.com/Levi1Queda/Wpet/releases/latest)
- **[Maré](https://github.com/Levi1Queda/mare)** — a scrolling Wayland compositor for Linux and FreeBSD with a column layout, workspaces and an optional status bar.
- **[marebar](https://github.com/Levi1Queda/marebar)** — configurable Wayland status bar for Maré, written in C11.
- **[neuswc](https://github.com/Levi1Queda/neuswc)** — the Wayland compositor library fork maintained for Maré.

## Try it

```sh
git clone https://github.com/Levi1Queda/blood-wayland.git
cd blood-wayland
./examples/window.sh --blood
```
