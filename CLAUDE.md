# Embraza — padrão de design (vale para tudo)

Web app de um arquivo só (`index.html`, sem build) que une **Eu Nunca** e **Verdade ou Consequência**, +18.

## Linguagem visual: iOS, minimalista e sofisticado
- Fonte `-apple-system / SF Pro` (Inter como fallback). Títulos grandes (34px/800) que colapsam para a barra translúcida ao rolar.
- Listas "inset grouped" (cards arredondados 18px, separadores finos), ícones em quadrados com gradiente, controles segmentados com thumb deslizante, bottom sheets com grabber, toasts em pílula de vidro (blur).
- Tema claro/escuro automático (`prefers-color-scheme`) via variáveis CSS. Cor de destaque única: rosa iOS (`--accent`). Nada de cores soltas fora dos tokens, exceto as de tipo/nível (Eu nunca = índigo, Verdade = azul, Consequência = vermelho; Suave = verde, Picante = laranja, +18 = rosa).
- Sem emojis na interface (só em conteúdo de usuário); ícones são SVG de traço.
- Ícone do app (iPhone): `apple-touch-icon.png` (180px), `icon-192.png`, `icon-512.png` + `manifest.webmanifest`. Logo "embra" branco + "za" vermelho sobre preto com desfoques vermelhos.

## Interação e animação
- Roleta (SVG) para sortear jogador e tipo de rodada; flash cards 3D com flip para perguntas/desafios.
- Transições estilo push do iOS, curva spring `cubic-bezier(.32,.72,0,1)`; botões com `:active` em scale; haptics via `navigator.vibrate`.
- Sempre respeitar `prefers-reduced-motion`.

## Regras de jogo (não quebrar)
- Pergunta/desafio com `{A}` só sorteia outro jogador compatível (interesse mútuo).
- Compromissado(a) só recebe contato/flerte com o(a) próprio(a) parceiro(a); se não estiver jogando, essas cartas não aparecem.
- Pular = beber. Mínimo de 2 jogadores. Tela de confirmação de 18+ a cada abertura.
- Prefixos no baralho: `c|` contato físico · `f|` flerte/sensual falado · `a|` qualquer jogador · sem prefixo = solo.

## Tela de configuração e baralho
- Setup: carrossel de cartões de gradiente para o jogo, painel "heat" com abas para a intensidade (Suave, Picante, +18, Escalada, Personalizado) e opções que expandem com animação. Escalada: escolher onde começa (Suave/Picante) e o ritmo (4/8/12 rodadas). Personalizado: marcar quais níveis entram (mínimo 1).
- Baralho: Eu Nunca tem 200+ cartas por nível (Suave, Picante, +18); Verdade e Consequência têm 40+ por nível. Sem textos duplicados. Cartas não se repetem dentro de um nível até esgotar o pool. Novas cartas entram em blocos (`DECK`, `DECK2`, `NEVER3`) mesclados no mesmo `DECK`.
