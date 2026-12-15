# Podcastr

Aplicação web para ouvir episódios de podcast, com player que acompanha a navegação entre as páginas. Feita com Next.js e TypeScript na 5ª Next Level Week da Rocketseat.

![Demonstração do Podcastr](public/podcastr.gif)

## Funcionalidades

- Página inicial com os 2 últimos lançamentos em destaque e a lista dos demais episódios
- Página de cada episódio, com descrição completa (`/episodes/[slug]`)
- Player fixo com tocar/pausar, anterior/próximo e barra de progresso arrastável
- Repetir episódio e ordem aleatória
- Ao terminar um episódio, o próximo da lista começa sozinho
- Datas em português com `date-fns` e duração formatada por uma função própria

## Tecnologias

- Next.js 10 (geração estática com `getStaticProps`, `getStaticPaths` e revalidação)
- React 17 + TypeScript
- Context API para o estado global do player
- Sass com CSS Modules
- Axios
- json-server como API fake (`server.json`)
- rc-slider para a barra de progresso

## Como rodar

Pré-requisitos: Node.js e Yarn. Use dois terminais:

```bash
git clone https://github.com/supp3rdan/Podcastrr.git
cd Podcastrr
yarn

# terminal 1: API fake em http://localhost:3333
yarn server

# terminal 2: aplicação em http://localhost:3000
yarn dev
```

## Estrutura

```
src/
├── components/   # Header e Player
├── contexts/     # PlayerContexts (fila, play/pause, loop, aleatório)
├── pages/        # página inicial e episodes/[slug]
├── services/     # cliente Axios da API
├── styles/       # estilos globais
└── utils/        # formatação de duração
```

## O que eu aprendi

- Gerar páginas estáticas com revalidação no Next.js (SSG + ISR)
- Compartilhar estado entre páginas com Context API
- Controlar um elemento `<audio>` pelo React com `useRef`
- Organizar estilos com CSS Modules e Sass
