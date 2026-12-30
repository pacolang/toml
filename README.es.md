# TOML

Lee y escribe TOML 1.0, para [Paco](https://github.com/pacolang/paco).

**Léelo en:** [English](README.md) · [Português](README.pt-BR.md) · **Español**

Una biblioteca oficial del ecosistema de [Paco](https://github.com/pacolang/paco), fuera de `stdlib` por la [RFC 0015](https://github.com/pacolang/rfcs/blob/main/text/0015-standard-library-scope.md). Importa `stdlib` y nada más.

## Instalación

Añádela a tu `paco.mod` y ejecuta `paco get`:

```toml
[dependencies]
"github.com/pacolang/toml" = "v0.1.0-rc.1"
```

Una versión que termina en `-rc.N` es una release candidate. La versión final sale cuando no haya errores conocidos en ella.

## Uso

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

## Reglas

- `parse(&text)` devuelve una `Table` de `Value`s: `String`, `Int(i64)`, `Float(f64)`, `Bool`, `Datetime(string)`, `Array` o `Table`. Un `Error` tiene la línea, la columna y un mensaje.
- Acepta TOML 1.0, la versión con la que el compilador lee `paco.mod`, y pasa los 734 casos que [toml-test](https://github.com/toml-lang/toml-test) tiene para ella.
- Un `Datetime` se comprueba y se guarda como texto, porque `stdlib` no tiene un tipo de calendario.
- Una `Table` conserva el orden de sus claves. `==` ignora ese orden.
- Un valor puede estar dentro de hasta 64 tablas y arrays.
- `Table::to_string` escribe un archivo que, leído de nuevo, da la misma tabla. Los comentarios no forman parte de una `Table` y se pierden: para cambiar un archivo que la gente edita, usa el parser para comprobarlo y edita el texto.

## Contribuir

Ejecuta `paco test` antes de abrir un pull request. Un cambio en lo que la biblioteca acepta o escribe empieza como una issue en [`pacolang/paco`](https://github.com/pacolang/paco/issues).

## Licencia

Apache License, versión 2.0. Consulta [`LICENSE`](LICENSE).
