# FAB

**The f*cking awesome builder for programmatic CAD.**

Computer-assisted 3D design for humans.

Design three-dimensional objects in Rust and export them as STEP
files. FAB handles the Cargo setup, compilation, and export so you
can focus on geometry.

Change a dimension, compile again, and open the updated part in
your favorite CAD viewer.

FAB is developed by [GPD Network](https://gpd.network).

## Installation

Install [Rust and Cargo](https://rustup.rs/) with a toolchain that
supports Rust 2024. Then install FAB directly from GitHub.

```sh
cargo install --git https://github.com/GPD-Network/fab.git
```

Verify your installation.

```sh
fab --help
```

## Getting started

Start by creating a directory for your designs.

```sh
mkdir workshop
cd workshop
```

Create your first design.

```sh
fab new spacer --description "A rectangular spacer"
```

FAB creates a Rust design file at `designs/spacer.rs` and
configures your project's `Cargo.toml`.

Open `designs/spacer.rs` in your favorite text editor and replace
its contents with the following.

```rust
use anyhow::Result as AResult;

use fab::design::Design;
use fab::shapes::{cuboid, Cuboid};

fn main() -> AResult<()> {
    design().compile()
}

pub fn design() -> Design<Cuboid> {
    Design::new(
        "spacer",
        "A rectangular spacer",
        specification,
    )
}

pub fn specification() -> Cuboid {

    // Dimensions in millimeters
    let length = 30.0;
    let width = 15.0;
    let thickness = 3.0;

    cuboid(length, width, thickness).unwrap()
}
```

Compile your design.

```sh
fab compile spacer
```

Open the resulting STEP file, `build/spacer.step`, in your favorite CAD viewer
or 3D slicer/printer program.

I use `orca-slicer` on Arch Linux, which I installed using
[paru](https://github.com/Morganamilo/paru) like so

```sh
paru orca-slicer-bin
```
Try changing the thickness to 5 mm, or other dimensions to other values,
and recompiling.

Congratulations! You're doing programmatic CAD.

## How it works

Every FAB design is a Rust program.

When you run `fab new`, FAB creates a Rust source file and
registers it as a binary in your project's Cargo manifest.

When you run `fab compile`, FAB uses Cargo to compile and execute
your design program, which generates a STEP file representing
your three-dimensional object.

A project containing several designs might look like this.

```text
workshop/
├── Cargo.toml
├── Cargo.lock
├── designs/
│   ├── spacer.rs
│   ├── bracket.rs
│   └── star_base.rs
└── build/
    ├── spacer.step
    ├── bracket.step
    └── star_base.step
```

### Design

The `Design` struct associates a specification with a name,
description, and creation date.

```rust
pub fn design() -> Design<Cuboid> {
    Design::new(
        "spacer",
        "A rectangular spacer",
        specification,
    )
}
```

`Design<T>` is generic over types implementing the `Shape3D`
trait.

### Specification

The specification is a function that returns a three-dimensional
shape.

```rust
pub fn specification() -> Cuboid {
    cuboid(30.0, 15.0, 3.0).unwrap()
}
```

Since specifications are ordinary Rust functions, you have access
to the full expressive power of Rust when designing an object.

You can define parameters, write functions, introduce conditional
logic, iterate over collections, and incorporate other Rust
libraries into your design process.

For example, you might define the dimensions of an object in
terms of the dimensions of another object.

```rust
pub fn specification() -> Cuboid {

    let component_width = 20.0;
    let component_length = 40.0;

    let margin = 5.0;
    let thickness = 3.0;

    cuboid(
        component_width + 2.0 * margin,
        component_length + 2.0 * margin,
        thickness,
    ).unwrap()
}
```

## Shapes

FAB provides constructors for common geometric primitives.

| Constructor | Return type | Description |
| --- | --- | --- |
| `cube()` | `anyhow::Result<Cube>` | Cube |
| `cuboid()` | `anyhow::Result<Cuboid>` | Rectangular cuboid |
| `ball()` | `anyhow::Result<Ball>` | Solid sphere |
| `cylinder()` | `anyhow::Result<Cylinder>` | Circular cylinder |

See [src/shapes.rs](src/shapes.rs) for the current implementation.


### Geometric operations

Import the `Shape3D` trait to access common geometric operations.

```rust
use fab::shapes::Shape3D;
```

| Method | Operation |
| --- | --- |
| `translate()` | Translate a shape in three dimensions |
| `rotate_xyz()` | Rotate a shape |
| `set_concentric()` | Align the centers of two shapes |
| `add()` | Boolean union |
| `subtract()` | Boolean difference |

Boolean operations return a `CompositeShape3D` that can itself
be used in subsequent geometric operations.


### Volume

Shapes implementing the `HasVolume` trait provide a method for
calculating their volume.

```rust
use fab::shapes::{cube, HasVolume};

let block = cube(10.0);

assert_eq!(block.volume(), 1000.0);
```


## Extending FAB

FAB is built on top of
[Monstertruck](https://docs.rs/monstertruck/), a geometry
and CAD kernel written in Rust.

FAB users retain direct access to Monstertruck's underlying
geometric modeling capabilities.

If FAB doesn't provide a constructor for a particular shape,
you can implement one directly in your design file.

The `CompositeShape3D` struct provides a convenient way to
incorporate custom geometry into FAB's design workflow.

```rust
use fab::shapes::CompositeShape3D;
use monstertruck::modeling::Solid;

pub fn from_solid(model: Solid) -> CompositeShape3D {
    CompositeShape3D { model }
}
```

Once wrapped in a `CompositeShape3D`, your custom geometry
supports FAB's standard geometric operations and STEP export.

This also provides a straightforward workflow for developing
new geometric primitives. Prototype them in individual designs
and incorporate them into the library as their general utility
becomes apparent.

## Command-line interface

```sh
fab --help
```

### Create a design

```sh
fab new <NAME>
```

| Option | Description |
| --- | --- |
| `-d, --description <TEXT>` | Set the design description |
| `-D, --designs-dir <DIR>` | Specify the design source directory |
| `-c, --compile` | Compile immediately after creation |
| `-o, --overwrite` | Overwrite an existing design file |
| `-h, --help` | Print help |

The default design source directory is `designs/`.

For example, create and immediately compile a new design.

```sh
fab new bracket -d "Mounting bracket" --compile
```

### Compile a design

```sh
fab compile <NAME>
```

For example,

```sh
fab compile bracket
```

The resulting STEP file is written to `build/bracket.step`.


## A personal note from Matt

FAB is a labor of love and the first free and open-source software project
presented by the Generation of Participation in Democracy (GPD). I founded the
GPD to accelerate capacity building, focusing our efforts to first give the
most historically marginalized a _head start_ developing new tools and
technologies that work for them.

For exapmle, our [Instituo Dourados](https://institutodourados.org) is engages
with the Brazilian government and Indigenous partners in Dourados,
in the Brazilian state of Mato Grosso do Sul.

Building capacity at GPD means ratcheting capacity ever up, harnessing the
latest social science to engineer mutual assistance programs that require
little investment from participants beyond their time and attention. Useful
software like FAB is a cornerstone of our strategy.

Below is a bit more about this first v0.1 release of FAB, including a pointer
to the first useful thing I made with FAB: a base for my Christmas tree's star
that went missing this year.


### A present from GPD

I finished the initial release of FAB on December 27, 2026,
two days after Christmas.

I wanted to give something useful away to mark the end of
GPD's formation year and celebrate the beginning of our first
full year of operations in 2027.

We are designing the Generation of Participation in Democracy to
accelerate capacity building, helping people to design and build the
things they need, to understand the technologies they depend on, and to
teach others to do the same.

FAB is a small contribution toward that end.

Useful, efficient technology built to last.

Happy Holidays!

— Matthew A. Turner
December 28, 2026
[GPD Network](https://gpd.network)


### A belated Christmas present

On Christmas Eve 2026, I found myself with a Christmas tree,
a star, and no way to attach one to the other.

Somewhere along the way I had lost the little plastic piece
that holds the star on top of the tree.

Fortunately, I had a 3D printer and a nearly finished software
project for designing things to print with it.

I had been meaning to finish FAB for some time. Apparently,
what I needed was a sufficiently compelling engineering problem.

The missing piece could be replaced with a hollow conical
frustum. For those of you who, like me, don't regularly use
the word *frustum*, imagine a cone with the tip cut off.

A relatively simple geometric object, but one that FAB didn't
yet support directly.

#### FAB: a software tool for real world tool making

FAB does, however, provide a constructor to use the [`Monstertruck` 3D modeling
library](https://docs.rs/monstertruck/latest/monstertruck/)
geometric modeling tools.

To illustrate the usefulness of FAB, I created a [new FAB design](https://github.com/mt-digital/christmas-tree-star-base-3dprint) in a
directory (and Rust project) called `christmas`.

The Rust-based design code in
[designs/star-stand.rs](https://github.com/mt-digital/christmas-tree-star-base-3dprint/blob/main/designs/star-stand.rs)
works by first defining a two-dimensional profile, revolved it around an axis,
and return the resulting solid as a `CompositeShape3D`.

From there, I used FAB's existing geometric operations to subtract a second,
narrower frustum from the first, leaving a hollow mounting base for the star.

This is a feature of FAB that embodies the GPD's mission to ratchet up
capacity. Anyone using the software can extend its capabilities in the course
of solving their own problems. If a solution proves useful enough to others, we
can incorporate it into the library.


## Development

Clone the repository.

```sh
git clone https://github.com/GPD-Network/fab.git
cd fab
```

Build the project.

```sh
cargo build
```

Run the tests.

```sh
cargo test
```

Install your local version of FAB.

```sh
cargo install --path . --force
```


## Contributing

FAB is in early development.

Bug reports, feature requests, example designs, improvements
to the documentation, and contributions to the source code
are welcome.

Please use the [GitHub issue
tracker](https://github.com/GPD-Network/fab/issues) to report problems or
propose improvements.

Thanks!


## Acknowledgments

FAB builds on the work of the Rust community and the developers of several
libraries, particularly

- [Monstertruck](https://docs.rs/monstertruck/) for geometric
  modeling and STEP export.
- [cgmath](https://docs.rs/cgmath/) for vector and matrix
  mathematics.
- [Clap](https://docs.rs/clap/) for command-line argument parsing.
- [Cargo](https://doc.rust-lang.org/cargo/) for package management
  and compilation.


## License

FAB is distributed under the [Apache License 2.0](LICENSE).

You are welcome to use FAB for personal, educational, research, and commercial
purposes.

We encourage you to build on FAB, share what you learn, and develop products
and services of your own.

Onwards!

Copyright 2027 Matthew A. Turner, PhD
               & The Generation Of Participation In Democracy
