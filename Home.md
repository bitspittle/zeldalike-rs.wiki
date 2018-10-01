# Zelda-Like

A Rust implementation of each of the tutorial steps from
[fornclake's Godot YouTube series](https://www.youtube.com/playlist?list=PLv0bAfkzWSiY4d_FJlQTlFOZh34nrlJZY).

## Goal

My aim is that this tutorial serves (at least) two purposes:

1. It allows the reader to compare a pure coding approach to one using game engines.
1. It shows the reader how they can structure a game in Rust.

When deciding to work on a game project, I often find myself waffling between
using tools (e.g. [Unity](https://unity3d.com/) / [Godot](https://godotengine.org/)) or
writing code from scratch. Honestly, using tools is *almost always* the better choice,
especially if you're just prototyping, but occasionally owning the code has its own
advantages as well, even if just for personal satisfaction or for performance
explorations.

## Prerequisites

* Rust (1.29 or newer) - [instructions](https://rustup.rs/)
* SDL - [instructions](https://wiki.libsdl.org/Installation#Installing_SDL)

## Notes

### Repo structure

This repo only has a single (master) branch, where each commit is a tagged
snapshot of the next step in the tutorial. Therefore, if you want to start
working on the 7th tutorial, after syncing, you should run

```bash
$ git checkout tutorial7
```

where `tutorial7` is a tag attached to the appropriate commit.

*The appropriate checkout statement will be included at the top of each step
in the tutorial.*

### Code Editing

I will not advocate any particular code editing solution in these tutorials,
treating that topic as outside the scope of what this is all about.

However, I personally use
[IntelliJ IDEA](https://www.jetbrains.com/idea/) with the
[Rust plugin](https://intellij-rust.github.io/), in case you are new to Rust
coding and are looking for an initial suggestion.

### Technologies

While the goals of each step in this tutorial will be the same as the
corresponding step in fornclake's videos, approaches will often differ. What
would be accomplished with animation tools in Godot, for example, will translate
into hand crafted data files. Godot's hybrid node inheritance / composition
approach will be replaced with a pure
[ECS architectural pattern](https://en.wikipedia.org/wiki/Entity%E2%80%93component%E2%80%93system).

This codebase will be built on top of
* [ggez](https://github.com/ggez/ggez),
* [nalgebra](https://github.com/rustsim/nalgebra),
* [ncollide2d](https://github.com/rustsim/ncollide),
* [specs](https://github.com/slide-rs/specs).

If you don't know what these are at the moment, that's OK. They will be
explained later.

## Questions? Corrections?

If you find any part of any of these tutorials hard to follow, or if you have a
correction or suggestion you'd like to make for any of these blog posts or for
any of my code, consider [filing an issue](https://github.com/bitspittle/zeldalike/issues/new).
