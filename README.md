# TOML

Read and write TOML 1.0, for [Paco](https://github.com/pacolang/paco).

**Read this in:** **English** · [Português](README.pt-BR.md) · [Español](README.es.md)

An official library of the [Paco](https://github.com/pacolang/paco) ecosystem, kept out of `stdlib` by [RFC 0015](https://github.com/pacolang/rfcs/blob/main/text/0015-standard-library-scope.md). It imports `stdlib` and nothing else.

## Installation

List it in your `paco.mod` and run `paco get`:

```toml
[dependencies]
"github.com/pacolang/toml" = "v0.1.0-rc.1"
```

A version that ends in `-rc.N` is a release candidate. The final version comes when no bug is known in it.

## Usage

```paco
use github.com/pacolang/toml;
use stdlib::io;

fn module_name() -> Result<string, string> {
    let text = io::read_file(&"paco.mod").map_err(|error| error.display())?;
    let manifest = toml::parse(&text).map_err(|error| "paco.mod:" + error.display())?;
    match manifest.get(&"module") {
        Some(name) => match name.as_string() {
            Some(name) => Ok(name.clone()),
            None => Err("`module` must be a string"),
        },
        None => Err("`module` is missing"),
    }
}

fn main() {
    match module_name() {
        Ok(name) => print(name),
        Err(message) => print(message),
    }
}
```

## Rules

- `parse(&text)` gives a `Table` of `Value`s: `String`, `Int(i64)`, `Float(f64)`, `Bool`, `Datetime(string)`, `Array` or `Table`. An `Error` has the line, the column and a message.
- It accepts TOML 1.0, the version the compiler reads `paco.mod` with, and passes the 734 cases that [toml-test](https://github.com/toml-lang/toml-test) has for it.
- A `Datetime` is checked and kept as text, because `stdlib` has no calendar type.
- A `Table` keeps the order of its keys. `==` ignores that order.
- A value may be under 64 tables and arrays.
- `Table::to_string` writes a file that reads back as the same table. Comments are not part of a `Table`, so they are lost: to change a file that people edit, use the parser to check it and edit the text.

## Contributing

Run `paco test` before opening a pull request. A change to what the library accepts or writes starts as an issue in [`pacolang/paco`](https://github.com/pacolang/paco/issues).

## License

Apache License, Version 2.0. See [`LICENSE`](LICENSE).
