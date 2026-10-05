# Perguntas Frequentes (FAQ)

### Preciso saber React antes de começar?

O ideal é ter uma base de JavaScript. React é usado principalmente para
organizar a interface (menus, HUD) ao redor do jogo; a lógica do jogo em si
fica no Phaser. Comece por `00-Ebooks` e `01-Ambiente` se estiver começando
do zero.

### Por que cada pasta tem seu próprio `package.json`?

Para que cada exemplo seja independente e você possa copiar só a pasta que
interessa para outro projeto, sem carregar dependências de exemplos que não
usa.

### Posso usar este conteúdo para dar aula ou criar um curso?

Sim — o repositório é licenciado sob MIT (veja `LICENSE`). Dê os créditos
ao projeto original. Alguns materiais em `00-Ebooks/` podem ter licenças
próprias; confira antes de redistribuir separadamente.

### Encontrei um exemplo quebrado. O que eu faço?

Abra uma [issue de bug](https://github.com/davidcreator/React-Phaser/issues/new?template=bug_report.yml)
informando a pasta e os passos para reproduzir. Veja também
[[Solução de Problemas Comuns]] para erros já conhecidos.

### Posso sugerir um exemplo novo (ex. multiplayer, tilemap, save/load)?

Sim! Use o template [novo exemplo](https://github.com/davidcreator/React-Phaser/issues/new?template=novo_exemplo.yml).
Veja também o [[Roadmap do Projeto]] para ver se já não está planejado.

### Qual versão do Phaser o repositório usa?

Os exemplos mais recentes usam Phaser 4.x com Vite + React 19. Verifique o
`package.json` de cada pasta para a versão exata usada naquele exemplo,
já que exemplos mais antigos podem usar versões um pouco diferentes.

### Como faço para rodar todos os exemplos de uma vez?

Não é recomendado nem necessário — são dezenas de mini-projetos
independentes. Entre na pasta do exemplo desejado e rode `npm install &&
npm run dev` nele.
