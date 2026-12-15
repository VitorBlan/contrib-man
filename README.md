# Contrib-Man

Jogo no estilo Pac-Man em que o mapa é o meu calendário de contribuições do GitHub.
Cada dia com contribuições vira uma bolinha, e os dias mais intensos são power-ups que deixam os fantasmas vulneráveis.

**Jogar:** https://vitorblan.github.io/contrib-man/

![Prévia do Contrib-Man](previa.png)

## Como funciona
- O workflow `.github/workflows/dados.yml` consulta a API GraphQL do GitHub uma vez por dia e salva as contribuições em `contribuicoes.json`.
- O `index.html` lê esse arquivo e monta o labirinto com HTML, CSS e JavaScript puros (canvas).

## Controles
- Setas ou W A S D para mover
- P para pausar · Enter para começar
- No celular: deslize o dedo ou use os botões na tela

## Tecnologias
HTML · CSS · JavaScript · GitHub Actions · GitHub Pages · API GraphQL do GitHub
