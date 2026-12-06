# Plataforma Senac

Jogo de plataforma em canvas HTML5, feito com React e TypeScript, com cadastro do jogador, histórico de partidas e tela vertical pensada para totem.

**Acesse:** https://plataforma-senac.netlify.app/

## Sobre o projeto

O jogador se identifica com nome, e-mail e telefone e entra direto no jogo: uma bolinha que pula sozinha de plataforma em plataforma, e o objetivo é subir o mais alto possível sem cair. A área de jogo tem 480 × 800 px, em formato vertical, e aceita teclado, mouse e toque, o que permite rodar tanto no computador quanto em uma tela touch. Cada partida fica registrada em um histórico que pode ser consultado por nome.

## Funcionalidades

- **Cadastro do jogador** com nome, e-mail (formato validado) e telefone; a sessão fica salva no navegador e as rotas do jogo só abrem depois do cadastro.
- **Jogo de plataforma em canvas**:
  - Pulo automático ao tocar uma plataforma, com gravidade e câmera que acompanha a subida.
  - Plataformas geradas aleatoriamente conforme o jogador sobe.
  - Controles por setas do teclado, movimento do mouse ou toque nas metades da tela.
  - Contagem regressiva de 3 segundos antes de começar.
  - 30 pontos por plataforma nova alcançada e aumento gradual da velocidade a cada 12 plataformas.
  - Meta de 3000 pontos: ao alcançar, a partida termina como vitória; ao cair, termina como derrota.
  - Placar com pontuação atual, recorde e meta.
- **Relatórios**: histórico de partidas com nome, data, pontuação, nível e status (concluída ou incompleta), com busca por nome do jogador.
- **Perfil**: dados do jogador atual.
- Menu lateral recolhível e botão de sair.

Os dados (jogador, histórico e recorde) ficam no `localStorage`; não há back-end.

## Tecnologias

- React 18 + TypeScript
- Vite
- Canvas API (`requestAnimationFrame`)
- Tailwind CSS e componentes shadcn/ui (Radix UI)
- React Router (rotas protegidas e públicas)
- Context API (usuário e histórico de partidas)
- Sonner (notificações)
- Deploy na Netlify

## Como rodar localmente

Pré-requisito: Node.js 18 ou superior.

```bash
git clone https://github.com/JhonathannHenrique/Jogo-PlataformaSenac.git
cd Jogo-PlataformaSenac
npm install
npm run dev       # http://localhost:8080
```

Outros comandos: `npm run build`, `npm run preview` e `npm run lint`.

O projeto não usa variáveis de ambiente.

## Estrutura de pastas

```
src/
├── pages/
│   ├── LoginPage.tsx      # cadastro do jogador
│   └── MainApp.tsx        # layout com menu lateral e troca de telas
├── components/
│   ├── PlatformGame.tsx   # o jogo (física, plataformas, câmera, controles e placar)
│   ├── DashboardView.tsx  # tela do jogo
│   ├── ReportsView.tsx    # histórico de partidas com busca
│   ├── UsersView.tsx      # perfil do jogador
│   ├── AppSidebar.tsx     # menu lateral
│   └── ui/                # componentes shadcn/ui
├── context/               # UserContext e GameContext
└── types/game.ts          # tipos do jogador e das partidas
```

## Autor

**Jhonathan Henrique** · [jhonathanhenrique.com.br](https://jhonathanhenrique.com.br) · [LinkedIn](https://www.linkedin.com/in/jhonathannhenrique/)
