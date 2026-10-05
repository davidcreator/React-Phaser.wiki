# Guia de Instalação e Primeiros Passos

## Pré-requisitos

| Ferramenta | Versão recomendada | Como checar |
|---|---|---|
| Node.js | 18 LTS ou superior | `node -v` |
| npm | Instalado junto com o Node.js | `npm -v` |
| Git | Qualquer versão recente | `git --version` |
| Editor | VS Code (recomendado) | — |

## Clonando o repositório

```bash
git clone https://github.com/davidcreator/React-Phaser.git
cd React-Phaser
```

> O repositório é um **monorepo didático**: cada pasta de exemplo é um
> projeto Vite independente, com seu próprio `package.json`. Não existe um
> único `npm install` para o repositório inteiro — você instala dentro de
> cada exemplo que for abrir.

## Rodando o seu primeiro exemplo

```bash
cd base            # ou qualquer outra pasta de exemplo, ex. pong-v2
npm install
npm run dev
```

Isso abre um servidor local (geralmente `http://localhost:5173`). Abra esse
endereço no navegador para ver o jogo rodando.

### Scripts disponíveis em cada projeto

- `npm run dev` — inicia o servidor de desenvolvimento com hot-reload
- `npm run build` — gera a versão de produção em `dist/`
- `npm run preview` — serve a build de produção localmente
- `npm run lint` — roda o ESLint no projeto

## Estrutura básica de um exemplo

```
nome-do-exemplo/
├── index.html
├── package.json
├── vite.config.js
├── src/
│   ├── main.jsx        # ponto de entrada React
│   ├── App.jsx          # componente raiz
│   ├── PhaserGame.jsx   # ponte entre React e o jogo Phaser
│   └── scenes/          # cenas do Phaser (lógica do jogo)
└── public/ (quando existir)
```

Em resumo: o **React** monta a página/HUD e inicializa o Phaser dentro de
um componente (`PhaserGame.jsx`); o **Phaser** cuida do loop do jogo em si
dentro de `scenes/`.

## Próximos passos

- Veja a [[Estrutura do Repositório]] para entender a trilha completa.
- Teve algum erro na instalação? Veja [[Solução de Problemas Comuns]].
