# TOML

Lê e escreve TOML 1.0, para [Paco](https://github.com/pacolang/paco).

**Leia em:** [English](README.md) · **Português** · [Español](README.es.md)

Uma biblioteca oficial do ecossistema da [Paco](https://github.com/pacolang/paco), fora da `stdlib` pela [RFC 0015](https://github.com/pacolang/rfcs/blob/main/text/0015-standard-library-scope.md). Importa a `stdlib` e mais nada.

## Instalação

Liste no seu `paco.mod` e rode `paco get`:

```toml
[dependencies]
"github.com/pacolang/toml" = "v0.1.0-rc.1"
```

Uma versão que termina em `-rc.N` é uma release candidate. A versão final sai quando não houver bug conhecido nela.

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

## Regras

- `parse(&text)` devolve uma `Table` de `Value`s: `String`, `Int(i64)`, `Float(f64)`, `Bool`, `Datetime(string)`, `Array` ou `Table`. Um `Error` tem a linha, a coluna e uma mensagem.
- Aceita TOML 1.0, a versão com que o compilador lê o `paco.mod`, e passa os 734 casos que o [toml-test](https://github.com/toml-lang/toml-test) tem para ela.
- Um `Datetime` é conferido e guardado como texto, porque a `stdlib` não tem um tipo de calendário.
- Uma `Table` mantém a ordem das chaves. `==` ignora essa ordem.
- Um valor pode estar dentro de até 64 tabelas e arrays.
- `Table::to_string` escreve um arquivo que, lido de novo, dá a mesma tabela. Comentários não fazem parte de uma `Table` e se perdem: para mudar um arquivo que pessoas editam, use o parser para conferir e edite o texto.

## Contribuindo

Rode `paco test` antes de abrir um pull request. Uma mudança no que a biblioteca aceita ou escreve começa como uma issue em [`pacolang/paco`](https://github.com/pacolang/paco/issues).

## Licença

Apache License, versão 2.0. Veja [`LICENSE`](LICENSE).
