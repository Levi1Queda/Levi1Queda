# Levi1Queda

I build Wayland tools for Linux and a Wayland SDK for the [Blood](https://blood-lang.org/) language.

## Projects

- **[blood-wayland](https://levi1queda.github.io/blood-wayland/)** — Wayland SDK for Blood. Generate typed bindings, diagnose blank windows and present GPU frames with Vulkan or OpenGL ES. [Source](https://github.com/Levi1Queda/blood-wayland) · [Latest release](https://github.com/Levi1Queda/blood-wayland/releases/latest)
- **[Wpet](https://levi1queda.github.io/Wpet/)** — a tiny pixel cat that walks, naps and purrs on your Wayland desktop. Built in Blood with blood-wayland. [Source](https://github.com/Levi1Queda/Wpet) · [Download](https://github.com/Levi1Queda/Wpet/releases/latest)
- **[Maré](https://github.com/Levi1Queda/mare)** — a scrolling Wayland compositor for Linux and FreeBSD with a column layout, workspaces and an optional status bar.
- **[marebar](https://github.com/Levi1Queda/marebar)** — configurable Wayland status bar for Maré, written in C11.
- **[neuswc](https://github.com/Levi1Queda/neuswc)** — the Wayland compositor library fork maintained for Maré.

## Try blood-wayland

```sh
git clone --depth 1 https://github.com/Levi1Queda/blood-wayland.git
cd blood-wayland
./examples/window.sh --blood
```
