The simplest and most direct way of using [[Nemo|Nemo documentation]] is its command-line client, which is called ```nmo```.

## Installation

Archives with pre-compiled binaries for various platforms are available from the
[Nemo releases page](https://github.com/knowsys/nemo/releases).
To build your own version from source, you need to have an up-to-date installation of Rust.
Download the source code (from a release or this repository) and run

 `cargo build -r`
 
This will create the command-line client `nmo` in the directory `./target/release/`.

## Usage

Run the following command for an overview of current options:

`nmo --help`

The most basic way of running `nmo` is to pass it a single file that contains a logic program in the [[Nemo rule language|Rule language]].
You can either write your own test files along the documentation in that page, or use some existing [[example or benchmark|Examples and benchmarks]].
