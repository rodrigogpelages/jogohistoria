# Viajante do Tempo – Formas de Trabalho na Colonização

Jogo educacional interativo em 2D sobre a **Colonização da América Latina** e as mudanças nas formas de trabalho:

- **Encomienda** (América Espanhola)
- **Mita** (Minas de Potosí)
- **Escravidão** (Engenhos de Açúcar / Brasil)

## Stack

- Phaser 4
- TypeScript
- Vite

## Como rodar localmente

```bash
npm install
npm run dev
```

Abra o endereço que aparecer no terminal (geralmente http://localhost:3000).

## Build para produção (GitHub Pages)

```bash
npm install
npm run build
```

A pasta `dist/` será gerada. Publique o conteúdo de `dist/` no GitHub Pages (Settings → Pages → Deploy from branch, pasta `/docs` ou use a action padrão apontando para `dist`).

O `vite.config.ts` já está configurado com `base: './'` para funcionar em subdiretórios do GitHub Pages.

## Controles

- **Desktop**: WASD ou setas para mover; tecla **E** para interagir com NPCs.
- **Mobile**: D-pad virtual no canto inferior esquerdo; toque próximo ao NPC para interagir.

## Objetivo pedagógico

O jogador controla um Viajante do Tempo que conversa com NPCs (encomenderos, mitayos, escravizados, senhores de engenho etc.) e responde a quizzes para documentar as diferenças entre os sistemas de exploração do trabalho colonial.
