# tictactoe3d

Jogo da Velha com IA baseada em Minimax com poda Alpha-Beta — no modo Impossível, a IA joga de forma perfeita e nunca perde.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

> Projeto pessoal, feito por diversão ("tava entediado e resolvi fazer isso"). **Atenção:** no estado atual do repositório, só a lógica da IA e o núcleo do jogo estão presentes — não há interface, tabuleiro 3D nem ponto de entrada para rodar o jogo. Veja a seção [Estado atual do repositório](#estado-atual-do-repositório).

## O que o projeto faz

O que existe de fato no repositório é o motor do jogo, em JavaScript puro (ES Modules):

- **IA com Minimax completo** (`src/ai/AIEngine.js`) — avalia os estados futuros do jogo e escolhe sempre a melhor jogada, com poda Alpha-Beta.
- **Três modos de dificuldade** (confirmados no código):
  - **Impossível** (padrão) — jogo perfeito, nunca perde.
  - **Difícil** — 5% de chance de jogada aleatória.
  - **Médio** — 25% de chance de jogada aleatória.
- **Ordem estratégica de jogadas** — centro → cantos → bordas, para melhorar a poda.
- **Detecção de fork** — identifica armadilhas com duas ameaças ao mesmo tempo (`detectFork`) e análise da posição (`analyzePosition`).
- **Núcleo do jogo** (`src/core/`) — constantes do jogo (`constants.js`: jogadores, posições estratégicas, linhas de vitória, dificuldades) e um sistema de eventos desacoplado (`EventEmitter.js`).

## Estado atual do repositório

O README original descreve um jogo completo — tabuleiro 3D com Three.js, menus, HUD, partículas, câmera, suporte a mobile e scripts `npm run dev` / `npm run build` / `npm run preview` em `http://localhost:3000`. **Nada disso foi confirmado nos arquivos lidos:**

- Não há `package.json` na raiz — portanto não há scripts `npm run dev`, `build` ou `preview`, nem dependência do Three.js declarada.
- Não há `index.html`, `main.js` nem as pastas `game/`, `ui/`, `graphics/`, `mobile/` e `utils/` citadas no README original. A pasta `src/` contém apenas `ai/` e `core/`.
- Não há arquivo de licença.

Ou seja: o motor da IA está pronto e pode ser reaproveitado, mas o jogo jogável (interface e renderização 3D) não está neste repositório — ou foi removido, ou nunca foi commitado. Não siga as instruções de instalação do README original sem antes conferir o conteúdo do repositório.

## Tecnologias

- **Linguagem:** JavaScript (ES Modules — `import`/`export`)

> ⚠️ **Não confirmado nos arquivos lidos:** Three.js, Vite (ou outro bundler) e qualquer outra dependência — não há `package.json` para confirmar.

## Como usar o motor da IA

Como não há ponto de entrada nem dependências declaradas, não há um comando de "como rodar" confirmado. O uso direto do motor, a partir do código lido, é:

```js
import { AIEngine } from './src/ai/AIEngine.js'
import { DIFFICULTY } from './src/core/constants.js'

const ia = new AIEngine()
ia.setDifficulty(DIFFICULTY.MEDIUM) // IMPOSSIBLE (padrão), HARD ou MEDIUM
const melhorJogada = ia.getBestMove(tabuleiro) // tabuleiro: array com 9 posições
```

> ⚠️ **Não confirmado nos arquivos lidos:** os valores exatos das constantes de dificuldade e o formato do tabuleiro — confira `src/core/constants.js` antes de usar. Para transformar isto em um jogo jogável, falta uma interface (HTML/3D) e um ponto de entrada que importem este motor.

## Estrutura

```text
tictactoe3d/
├── src/
│   ├── ai/
│   │   └── AIEngine.js      # Minimax + Alpha-Beta + detecção de fork
│   └── core/
│       ├── constants.js     # Constantes globais (jogadores, posições, dificuldades)
│       └── EventEmitter.js  # Sistema de eventos desacoplado
├── .gitignore
└── README.md
```

## Como contribuir

1. Faça um fork do repositório.
2. Crie uma branch para a sua mudança (`git checkout -b minha-mudanca`).
3. Faça commit das alterações (`git commit -m "Descreva a mudança"`).
4. Envie para o seu fork (`git push origin minha-mudanca`) e abra um Pull Request.

Sugestões bem-vindas: adicionar a interface do jogo (ou remover do README a descrição do 3D, caso o escopo seja só o motor), criar um `package.json` com os scripts de execução, e adicionar um arquivo de licença.

## Autor

- [Benevanio Santos](https://github.com/Benevanio) — [LinkedIn](https://www.linkedin.com/in/bene-tesla/) · [Portfólio](https://bene-teslav1.vercel.app/) · [Instagram](https://www.instagram.com/bene_tesla/)
