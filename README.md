
# blood-dsa

![Blood Test](https://github.com)
![License: MIT](https://shields.io)

Verified, property-tested data structures and algorithms library for the [Blood](https://blood-lang.org "Blood programming language official website") programming language (`v0.0.30`).

## Features
- **Property-Tested & Bounds-Safe:** Built with unit tests and `std.Tape` property-based tests to prevent out-of-bounds panics and edge-case bugs.
- **Zero External Dependencies:** Pure Blood implementation designed for fast incremental compilation and AI-agent legibility.

## Installation
Add `dsa` to your `package.blood` manifest:
```blood
Package {
    name: "my_app",
    deps: [
        Dep { name: "dsa", git: "https://github.com" },
    ],
}
