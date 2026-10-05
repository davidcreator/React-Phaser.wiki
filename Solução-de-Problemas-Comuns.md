# Solução de Problemas Comuns

## `npm install` falha ou fica muito lento

- Confirme a versão do Node.js: `node -v` (recomendado 18+).
- Limpe o cache: `npm cache clean --force` e tente novamente.
- Apague `node_modules` e `package-lock.json` da pasta do exemplo e rode
  `npm install` de novo.

## Tela branca / jogo não aparece no navegador

- Abra o console do navegador (F12) e veja se há erros.
- Confirme que está rodando `npm run dev` **dentro da pasta do exemplo**
  (não na raiz do repositório).
- Verifique se a porta mostrada no terminal (ex. `5173`) não está sendo
  usada por outro processo.

## Erro `Cannot find module 'phaser'` ou similar

- Rode `npm install` novamente dentro da pasta do exemplo específico —
  cada pasta tem suas próprias dependências.

## Sprites/imagens não carregam

- Verifique se o caminho usado em `this.load.image(...)` corresponde
  exatamente ao arquivo em `src/assets/` ou `public/` (atenção a
  maiúsculas/minúsculas, que importam em sistemas Linux/CI mesmo que
  funcionem no Windows).

## ESLint reclamando de regras desconhecidas

- Confirme que está usando o Node.js recomendado; versões muito antigas
  podem não suportar a configuração do ESLint usada nos exemplos mais
  recentes (flat config, `eslint.config.js`).

## Meu problema não está aqui

Abra uma [issue de bug](https://github.com/davidcreator/React-Phaser/issues/new?template=bug_report.yml)
com os detalhes (sistema operacional, versão do Node, navegador, logs do
console). Assim que resolvido, ajude a atualizar esta página com a solução!
