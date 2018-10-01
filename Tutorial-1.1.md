# Zelda-Like Tutorial #1 (Part 1)

[Source tutorial](https://www.youtube.com/watch?v=4CLvL05Av6g&list=PLv0bAfkzWSiY4d_FJlQTlFOZh34nrlJZY)

The above links to a YouTube tutorial for making a Zelda-like game in Godot,
which inspired this tutorial (but otherwise takes a different approach). You are
welcome to compare / contrast both tutorials, but ultimately watching the above
video is not a requirement for following along here.

## Goal

By the end of this first tutorial, we will present a 160x144 game area
containing a centered pink square, controllable by the keyboard and surrounded
by a green wall. Collision won't be supported yet.

![Tutorial 1.1 Goal](/readme-resources/goal.gif)

The work to get this up and running will be significantly more involved than if
we just used Godot, as we will have to do a bit of architecture setup that you
otherwise would have been provided out of the box.

Still, what we put together here will serve as a useful foundation for all
followup tutorials, at which point it will be easier to keep up. Therefore,
don't be intimated that it will take us three initial Rust tutorials to
accomplish the same result as the first Godot tutorial.

In this first part of the first tutorial, you will be exposed to:

* ggez (a 2D game engine)
* nalgebra (a linear algebra library)

## Notes

### Creating the project

#### cargo new

To setup the project from scratch, navigate into a `src` folder on your
machine and type:

```bash
$ cargo new --bin zeldalike
$ cd zeldalike
$ mkdir resources
```

**Note:** Make sure you type `resources` exactly right, as the game engine we
will use will expect it.

Your project should now be laid out as follows:

```
zeldalike/
  .git/
  .gitignore
  Cargo.toml
  resources/
  src/
    main.rs
```

#### Cargo.toml

Next, let's set up our project configuration. Edit your `Cargo.toml` and replace
it with:

```toml
[package]
name = "zeldalike"
version = "0.1.0"
# authors = [... your name / email here ...]

[dependencies]
nalgebra = "0.16.0"

[dependencies.ggez]
version = "0.4.4"
features = ["cargo-resource-root"]
```

**Note:** In these tutorials, I will keep incrementing the version to match the
current tutorial index. This isn't really strict
[Semantic Versioning](https://semver.org/), so don't follow my lead here for
software in production!

There is nothing special about the version numbers I chose for my dependencies.
They just happened to be the most recent versions of the libraries available at
the time of writing this. I may consider silently upgrading to newer versions as
the series continues.

* `nalgebra` is a linear algebra library, which sounds daunting, but we will only
use the tiniest, easiest part of it.

* `ggez` is a 2D game engine (providing an opinionated structure for graphics,
audio, and input). We separate it out into its own dependencies section, in
order to enable the `cargo-resource-root` feature. This tells the `ggez`
filesystem to search more aggressively for our `resources` folder, which will
make our life a little easier when debugging. 

#### cargo run

To verify that everything compiles and starts up, run:

```bash
$ cargo run
``` 

This should compile everything without any errors, before running and printing out
"Hello, World".

### nalgebra

### ggez

#### A ggez skeleton

#### SDL2

TODO: Note about installing SDL2

### Code

#### main.rs

#### game.rs

##### GameConfig

##### GameState

##### InputState

##### Entity

## Conclusion

TODO: Where we are
TODO: Compare with Godot (pros and cons)