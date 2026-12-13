# Aplicativos — softfrog

Apps da softfrog, um por pasta. Cada pasta é um app independente (PWA): tem o próprio `index.html`, `manifest.webmanifest`, `sw.js` e ícones, e funciona sem internet depois da primeira abertura.

| Pasta | App | Endereço |
|---|---|---|
| `financas/` | Finanças (softrog) | https://paulohenriquelage22-shlp.github.io/Aplicativos/financas/ |
| `frogfall/` | FrogFall | https://paulohenriquelage22-shlp.github.io/Aplicativos/frogfall/ |
| `galinhas/` | Galinhas | https://paulohenriquelage22-shlp.github.io/Aplicativos/galinhas/ |

A raiz (`index.html`) é só uma página com links para os apps: https://paulohenriquelage22-shlp.github.io/Aplicativos/

## Regras para um app novo
1. Criar uma pasta nova com o nome do app (minúsculas, sem acento, sem espaço).
2. Usar só caminhos relativos (`./`) dentro da pasta.
3. No `sw.js`, o nome do cache começa com o nome da pasta (ex.: `galinhas-v1-0`) e o app apaga só caches com esse prefixo. Os apps dividem o mesmo domínio; um app que apaga todos os caches quebra o modo offline dos outros.
4. Dados salvos (localStorage/IndexedDB) com chave própria do app, pelo mesmo motivo.
5. Acrescentar o app na tabela acima e no `index.html` da raiz.

## sw.js da raiz
Remove o service worker antigo do app de Finanças, que ficava na raiz antes de ir para `financas/`. Pode ser apagado depois que ninguém mais usar o endereço antigo.
