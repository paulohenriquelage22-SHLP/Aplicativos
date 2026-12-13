# FrogFall — by softfrog

Jogo de blocos por gestos. Arquivos estáticos, sem servidor, sem dependências externas (fontes incluídas), funciona offline como PWA.

## Publicar no GitHub Pages
1. Crie um repositório (ex.: `frogfall`) e envie todo o conteúdo desta pasta para a raiz (`index.html`, `sw.js`, `manifest.webmanifest`, `fonts.css`, `fonts/`, `icons/`).
2. Settings → Pages → Source: `Deploy from a branch` → Branch `main` / `(root)` → Save.
3. Acesse `https://SEU-USUARIO.github.io/frogfall/`.

## Instalar no celular
- iPhone (Safari): Compartilhar → Adicionar à Tela de Início.
- Android (Chrome): menu ⋮ → Instalar app / Adicionar à tela inicial.

## Atualizar
Altere os arquivos e incremente `V` em `sw.js` (ex.: `frogfall-v2-2`) para que os aparelhos recarreguem o cache.

## Teste local
`python3 -m http.server 8000` nesta pasta e abra `http://localhost:8000`.
