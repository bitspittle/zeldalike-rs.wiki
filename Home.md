# Zelda-Like

A Rust implementation of each of the tutorial steps from
[fornclake's Godot YouTube series](https://www.youtube.com/playlist?list=PLv0bAfkzWSiY4d_FJlQTlFOZh34nrlJZY).

**Note:** The above video link is provided both as attribution and also so
anyone can compare / contrast our approaches, but ultimately watching
fornclake's series is not a requirement for following along here. All tutorials
in my own series are written as standalone pieces.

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

## Technologies

While the goals of each step in this tutorial will be the same as the
corresponding step in fornclake's videos, approaches will often differ. What
would be accomplished with animation tools in Godot, for example, will translate
into hand crafted data files. Godot's hybrid node inheritance / composition
approach will be replaced with a pure
[ECS architectural pattern](https://en.wikipedia.org/wiki/Entity%E2%80%93component%E2%80%93system).

This codebase will be built on top of
* [ggez](https://github.com/ggez/ggez)
* [nalgebra](https://github.com/rustsim/nalgebra)
* [ncollide2d](https://github.com/rustsim/ncollide)
* [specs](https://github.com/slide-rs/specs)

If you don't know what these are at the moment, that's OK. They will be
explained later.

## Notes

### Getting started

If you want to jump right into it, you can skip the rest of this overview and
click through to [Tutorial 1.1](https://github.com/bitspittle/zeldalike/wiki/Tutorial-1.1).

### Why Rust?

For the last decade or so, as C++11 and beyond evolved and added really interesting
concepts to the language (e.g. smart pointers, move semantics), I found myself wishing
that it could introduce a strict mode that would refuse to compile obsolete concepts.

But the more I thought about it, the more I realized it could never be drastic
enough for my tastes - backwards compatibility concerns prevented the new features
from really spreading their wings and caused some of the new features to adopt
awkward syntax. Really, I was hungering for a bold new fork of C++, but at
the same time, I understood that such a decision probably wasn't practical.
(Python attempted a fork in 2008 and some codebases are still holding back
on migrating to this day.)

Then I learned about Rust. It embraced everything I thought was innovative about
modern C++, but with a cleaner syntax and an uncompromising compiler, built from
the ground up.

To be honest, I didn't like Rust much at first - I kept writing code that the
borrow checker didn't like, and getting anything more than a toy example to
compile induced teeth gnashing.

But then, when I finally had a working library, I realized that its structure,
which Rust not-so-gently guided me toward, was superior to what I would have
written unaided. Rust made me a better C++ programmer. I was sold.

### Why ggez?

At the time of writing this, I briefly reviewed three game engines available
in the Rust community.

* [Amethyst](https://www.amethyst.rs/)
* [ggez](https://github.com/ggez/ggez)
* [Piston](https://github.com/PistonDevelopers/piston)

All three engines are capable, and certainly any will work fine for something
as simple as a 2D gameboy zelda clone.

**Amethyst** is high level and the most opinionated - a game engine with
batteries included. In addition to basic engine features, it also
enforces a particular way to structure your game entities and game
states. I think their decisions are great, and I ultimately will be
reinventing those wheels here, but the extra cruft can make it a bit
more difficult to start for someone new to coding a game in Rust.

**Piston** is a modular game engine. Everything is broken into tiny pieces
that you can reassemble when you decide your dependencies. This amount of
control is probably great in a professional game, but can be an overwhelming
amount of detail to consider for someone who doesn't really care if they
should be using Glutin, GLFW or SDL2.

**ggez**'s API is the simplest of the bunch. It aims just to abstract a
couple of lower level concepts (graphics, inputs, audio, files, event loops)
and leaves any additional decisions to the developer. The code avoids
using lifetimes, which makes it easier to work with and understand.
These decisions made the library a great foundation for my own tutorials.

### Repo structure

This repo only has a single (master) branch, where each commit is a tagged
snapshot of a step in the tutorial. In this way, **master** will be
up-to-date with the latest tutorial available, while previous tutorials
can be jumped to by checking out the relevant tag.

For example, if you want to start working on the 2nd tutorial, you should
run

```bash
$ git checkout tutorial2
```

*Note: The appropriate checkout statement will be included at the top of each step
in the tutorial.*

### Code Editing

I will not advocate any particular code editing solution in these tutorials,
treating that topic as outside the scope of what this is all about.

However, I personally use
[IntelliJ IDEA](https://www.jetbrains.com/idea/) with the
[Rust plugin](https://intellij-rust.github.io/), in case you are new to Rust
coding and are looking for an initial suggestion.