# Valenced Custom Fonts

Plugin para o [Valenced](https://github.com/Valenced/valenced) que permite importar fontes `.ttf` (por URL ou caminho) e usar a fonte do sistema.

As fontes aparecem em Configurações > Temas, no grupo "Fontes Custom".

## Build

Cada push na `main` roda o workflow, que gera `david.customfonts@<versão>.zip` e publica numa Release.

Local:

```sh
bun install
bun run build
```
