# iris-lp-preview

Prévia da LP Iris (Expanzio). Gerado automaticamente; não editar manualmente.

- Prévia: https://expanzio882.github.io/iris-lp-preview/ (noindex)
- Fonte editável: artifact "LP Iris - fonte" no claude.ai
- Destino: HubSpot, portal 47508312, projeto de importação `lp-iris-apresentacao`, sempre como rascunho

## Estrutura

- `index.html`: a página, sem mídia embutida
- `assets/`: imagens, vídeos e fontes, com hash no nome do arquivo
- `assets/manifest.json`: tamanho e sha256 de cada arquivo

## Fluxo de atualização

1. Editar o artifact "LP Iris - fonte" (nunca colar mídia em Base64; mídia nova vai para `assets/`).
2. Pedir ao Claude: "atualizar a LP Iris".
3. O Claude copia os arquivos do artifact, confere os hashes, grava aqui com um commit e espera o GitHub Pages publicar.
4. O Claude valida desktop e celular e reimporta no HubSpot como rascunho.

O histórico de commits guarda todas as versões anteriores.
