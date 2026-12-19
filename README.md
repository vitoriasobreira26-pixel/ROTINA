# ROTINA

App pessoal de rotina: agenda, tarefas, saúde (alimentação, água, treino, medidas), devocional, planejamento, estrelas e a Recepção.

## Como publicar no GitHub Pages

1. Crie um repositório e envie todos estes arquivos (mantenha a pasta `img/`).
2. No repositório: **Settings → Pages → Branch: main → / (root) → Save**.
3. Em alguns minutos o app fica em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

## Arquivos

- `index.html`: o app inteiro.
- `biblia.json`: texto da Bíblia usado no Devocional.
- `img/corpo-1..3.webp`: imagens do manequim.

## Observações

- Os dados ficam salvos no navegador (localStorage). Os dados do app no Claude não vêm junto: em outro endereço o app começa vazio.
- As respostas por IA (Recepção, Nutricionista) só funcionam dentro do Claude. Fora dele o app usa as respostas prontas.
- Abra por um servidor (GitHub Pages ou `python3 -m http.server`), não clicando duas vezes no arquivo, senão o `biblia.json` não carrega.
