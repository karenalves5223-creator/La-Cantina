# Guia do projeto — Fermento

(Salve como `CLAUDE.md` na raiz do projeto se você usa o Claude Code, ou como `AGENTS.md` se usa o Codex, o Cursor ou outro agente. O conteúdo é o mesmo.)

Landing page da Fermento, pizzaria napolitana com forno a lenha. Vite sem framework, GSAP (ScrollTrigger, CustomEase) + Lenis. O impacto vem de uma ideia só: **a mesma pizza atravessa o site inteiro**, num palco preso ao scroll. Ela sobe, se parte em oito, vira o disco de um cardápio giratório, entra no forno, sai, cai na caixa, a tampa fecha e a caixa vira o card de pedido; o rodapé sobe por cima como papel rasgado. A régua é site de premiação: se uma passagem parece "ok", ainda não está pronta.

## Design system
- Tokens em `src/styles/tokens.css`; nada de cor solta no CSS das seções.
  - `--farinha #f0e8db`, `--farinha-2 #e5dbca`, `--vermelho #f01810`, `--tinta #15110e`, `--tinta-2 #5d5247`, `--brasa #120b08`, `--creme #f6efe3`, `--creme-2 #bcae9c`, `--kraft #ca9f76`.
  - Vermelho puro em bloco, nunca coral ou salmão. Arco de cor: farinha → preto-brasa (forno e massa) → farinha. O fundo muda pelo scroll e "assa": farinha → casca dourada → brasa → preto (`BAKE` em `src/motion/film.js`), nunca passa por cinza.
- Tipos: **Clash Display** 700 (a palavra gigante, "48 h"), 600 (títulos, 2 linhas no máximo, `nowrap` com `<br>`); **Gambetta** 600 itálico (os nomes dos sabores), 400 itálico (detalhes); **Cabinet Grotesk** 500/700 (nav, textos, botões). Arquivos em `src/fonts/` (baixados do Fontshare, licença FFL: uso comercial e hospedagem própria liberados, o arquivo não se repassa).
- Palavras gigantes: medidas pelo contorno das letras (canvas), não pela caixa da fonte; a tinta encosta nas bordas. Cada letra é um bloco (`.ch`) para crescer como massa; o kerning do par volta como margem.
- Grade: `--gutter: clamp(18px, 3.6vw, 56px)`. Os textos laterais seguem a hero: à esquerda no gutter, à direita em 77,4% da largura, logo abaixo da linha de base da palavra (`--wb`). Celular é outro desenho (`layout.js`, `mobile`), não o desktop encolhido.
- Sem enfeite de interface: nada de HUD, rótulo com traço, "role para...", linhas decorativas.

## Regras de motion
- **Scroll dirige imagem; tempo dirige texto.** Seguem o scroll (suavizados): a pizza subindo ao centro, a inclinação e a entrada no forno, a saída pela frente, a janela (arco → card → caixa), as fotos que sobem dentro dela, a cor do fundo, o rodapé subindo. Disparam por marco e têm duração fixa: textos, fatias, giro do prato, descida ao cardápio, queda na caixa, tampa, card.
- Uma propriedade, uma fonte: a pose da pizza é montada num lugar só (`pose()` em `film.js`) a partir do progresso suavizado e das variáveis de estado (`st`), nunca animada direto por dois tweens.
- **Texto**: títulos por máscara de linha (`texts.js`: folga de 0,12em em cima e 0,3em embaixo), saem no lugar sem atravessar a máscara. Os do cardápio seguem o prato (o sabor que está chegando), não o scroll. Cada tween de texto é guardado e morto à mão.
- **Rolagem rápida**: acima de ~2,5 telas/s (`pace.rush`), nenhuma entrada começa e as saídas duram 0,12 s; ao parar, a cena entra. O cardápio pulado não mostra nome nem gira o prato; a sequência da caixa encurta e emenda. Toda cena termina no estado final.
- Curvas só de `src/motion/ease.js` (CustomEase) e das variáveis `--fm-*`. Nada de `ease` padrão nem fade genérico.
- Nada de clarão, flash ou zoom artificial nas passagens; objetos se movem, a câmera não.
- Pin antes do Lenis; `ScrollTrigger.refresh()` + `lenis.resize()` depois das fontes.
- `prefers-reduced-motion`: sem Lenis nem suavização, letras de pé, marcos trocam sem animação.

## Interações
Todo clicável (link, botão, linha, seta, controle, campo) tem quatro estados, na linguagem da Fermento e nunca com efeito pronto de biblioteca. Estão em `src/styles/interacoes.css`, `src/motion/toque.js`, `src/motion/prato.js`, `src/motion/rolando.js` e `src/motion/teclado.js`.
- **Hover:** o vermelho sobe como a massa: uma tira vermelha nasce da linha de base e cresce por trás da peça, com a beira de papel rasgado (`public/img/rasgo-tira.webp`) passando na subida. Sobe com `fm-out` (`--t-in`, 0,6 s), desce com `fm-in` (`--t-out`, 0,32 s). Fica em `@media (hover: hover)`.
- **Foco pelo teclado:** o mesmo do hover, mais um anel vermelho; nos botões, o anel vai em cada peça, com folga de farinha.
- **Clique:** afunda para 0,97 com a tinta escura (`--vermelho-press`) e volta passando um tico (`--fm-back`).
- **Toque:** `.is-touch` dá o visual do hover no celular (70 ms de dedo parado, ou na hora num toque rápido, e 380 ms depois de soltar); rolar em cima de um link não acende nada. Quem anima por JS (o prato) ouve o evento `toque` em vez da classe.
- **Rolando, o hover descansa** (`rolando.js`): enquanto a página rola, o `<html>` tem `.is-scrolling` e o hover não acende no que passa por baixo do cursor parado; volta no primeiro movimento de mouse (medido pela posição do ponteiro, porque o Safari deixa `movementX` em zero). Os seletores de hover usam `:where(html:not(.is-scrolling), .nav)`: não somam especificidade (o `:active` continua ganhando) e a nav, que é fixa, fica fora.
- **Teclado** (`teclado.js`): o Tab segue as cenas. Quando o próximo clicável cairia no rodapé, a página anda até a próxima cena com clicáveis (cardápio, pedido, rodapé) e o foco entra nela quando ela monta (`focusWhenShown`); Shift+Tab saindo do rodapé volta ao card de pedido. Os links da nav ativados pelo teclado (`data-focus`, clique com `detail` 0) levam o foco para dentro da cena; pelo mouse, não. A nav volta quando recebe o foco no rodapé.
- Por elemento: links de texto (`.lnk`: nav, e-mails, Instagram, WhatsApp, "Voltar ao topo") com a tira atrás, `inline-block` com `vertical-align: top` (com o `overflow: hidden` que recorta a tira, a linha de base desceria para a borda da caixa); botões (`.btn`) com o vermelho subindo na pílula e no círculo, a seta virando −45° e um fio de tinta por dentro da borda; linhas do card de pedido como carimbo vermelho no kraft; o prato giratório (`.plate-hit`): a pizza sobe e o prato cede no hover, afunda no clique, e clique, toque, Enter, espaço e as setas trocam o sabor rolando até o marco dele (a rolagem dispara e para a 60% da janela do sabor, então o giro começa uns 0,3 s depois do clique).
- `cursor: pointer` só no que é clicável. Movimento reduzido: estados sem animação; o prato sobe e afunda na hora, sem ceder.
- Links de exemplo (`data-demo`) não saem da página na demo; no site da marca, cada um recebe o link de verdade.
- Troca de foto, sabor ou área sempre por gesto (scroll, clique, toque), nunca só por hover.
- Formulário novo (se a pessoa pedir): foco, preenchido, erro e enviado na mesma linguagem (fio de tinta que vira vermelho no foco, erro em vermelho com a mensagem embaixo, enviado com o carimbo da marca).

## Desempenho
- 60 fps no desktop e no celular com a CPU 4× mais lenta (medido em todas as cenas). Só `transform` e `opacity` mudam por quadro, mais o `clip-path` da janela e do card; o render só escreve no DOM quando o valor muda.
- As 8 fatias têm o tamanho da própria cunha (não do quadrado inteiro) e só existem durante o corte; o prato mostra no máximo duas pizzas.
- Fotos em WebP no tamanho usado: pizzas 1400 px com alfa (borda alinhada: o círculo ocupa 92% do quadrado), forno e massa 1600 px, caixa 1200 px, kraft 1520 px, gravura 2000 px.

## Como checar
1. `npm run dev`; olhar a 1456 × 840 e a 390 × 844, no Chrome e no Safari.
2. Recarregar: as letras de "Fermento" crescem desiguais como massa enquanto o contador vai a 48 h; no fim assentam com o elástico e a pizza entra pelo pé girando.
3. Rolar devagar até o corte: a carretilha passa quatro vezes e as oito fatias se afastam; pelos vãos aparece o vermelho.
4. Cardápio: cada gesto gira o prato, a pizza seguinte entra pela borda direita, o nome antigo murcha e o novo cresce. Nome, ingredientes, preço e pizza sempre do mesmo sabor.
5. Forno: o fundo escurece por marrom quente (sem cinza), a boca acende, a pizza deita antes de andar e entra; o 90 conta.
6. Massa: a boca se abre num card de largura inteira e a macro sobe dentro dele; "48 h" cresce, o vidro fosco entra.
7. Caixa: o card encolhe até a caixa; a pizza cai (na frente da tampa aberta); a tampa fecha com perspectiva e o carimbo aparece; a caixa vira o card de pedido.
8. Rodapé: sobe por cima do card com a borda rasgada; "Fermento" cresce atrás dos morros da gravura.
9. Rolar a página inteira rápido (roda de 1200 px a cada 80 ms) e voltar: nenhum texto sobra na cena errada, cada cena para no estado final.
10. Interações, uma por uma, com mouse, com o teclado (Tab, Enter, setas no prato) e com o toque no celular: nav, e-mail da hero, botões, prato, card de pedido, rodapé. Cada uma sobe o vermelho no hover, mostra o anel no foco, afunda no clique e responde ao toque; nenhuma fica sem estado. Do começo da página, o Tab passa cena a cena (hero → prato → botão do sabor → pedido → rodapé) sem pular para o fim. Rolando com o cursor parado no meio da tela, nada acende (nem o prato nem a linha do pedido); mexeu o mouse, o hover volta. No celular, arrastar começando num botão ou na pizza não acende nem mexe nada.
11. Repetir com movimento reduzido. Console sem erros; `npm run build` passa.

## Personalizar

O site chega como a demo da Fermento, uma marca inventada. Esta seção vale sempre que a pessoa pedir uma mudança, hoje ou daqui a meses: trocar a marca, um texto, uma foto, um sabor, ou levar uma peça para outro site.

### Antes de mexer
- Se ainda não sabe o objetivo, pergunte qual destes é (uma pergunta por vez, em linguagem simples):
  1. **Ver a demo funcionando** como está, para trocar depois.
  2. **O site da minha pizzaria**, com esta estrutura e estas animações.
  3. **Só algumas peças** (o corte em fatias, o cardápio giratório, a caixa que fecha, o rodapé rasgado) num site que já existe.
- Para o caminho 2, pergunte o que ainda não sabe: nome, sabores com ingredientes e preços, horário, endereço, contatos e links de pedido, cores e logo (se tiver), e **que fotos a pessoa já tem**. Não peça tudo de uma vez.
- Para o caminho 3, pergunte quais peças e onde fica o site de destino. Leia o código do destino antes: se for React, Next ou outro framework, adapte o módulo de `src/motion/` ao framework em vez de colar o HTML desta página.
- Diga com clareza o que muda só com texto e o que depende de foto nova (tabela abaixo). As fotos mostram as pizzas, o forno e a caixa da demo: nenhuma IA de código troca a pizza dentro de uma foto; a pizza da pessoa só aparece numa foto nova.

### O que muda e onde
| o quê | onde | precisa de material novo? |
|---|---|---|
| Nome, textos, horário, endereço, contatos, links (os de exemplo têm `data-demo`: tire o atributo ao pôr o link real) | `index.html` | não |
| Palavra gigante ("Fermento", hero e rodapé) | `index.html` (`.word__in`, `.rodape__in`) e o carimbo (`.stamp`, duas vezes); 6 a 10 letras ficam melhor, o tamanho se ajusta sozinho | não |
| Sabores: nome, ingredientes, preço | `index.html` (`.names` e `.menu__list`, na mesma ordem) | foto nova para cada sabor que não for da demo |
| Quantidade de sabores | `index.html` + `steps` em `src/motion/marks.js` + `STEP` (360 ÷ número de sabores) em `src/motion/platter.js` | não |
| Ritmo das cenas (quanto cada uma dura no scroll) | `src/motion/marks.js` | não |
| Cores | `src/styles/tokens.css` e o caminho do fundo (`BAKE`) em `src/motion/film.js` | não |
| Fontes | `src/styles/fonts.css` + `tokens.css`; a palavra gigante pede uma fonte pesada | não |
| Fotos das pizzas | `public/img/pizza-*.webp` (quadradas, 1400 px, fundo transparente, a borda ocupando 92% do lado) | sim: as cinco na mesma câmera e luz |
| Forno, massa, caixa | `public/img/forno.webp`, `massa.webp`, `caixa-base.webp` (+ `kraft.webp` tirado da caixa) | sim |
| Gravura do rodapé | `public/img/gravura.webp` (céu transparente) e o topo dos morros (`HILL` em `src/motion/rodape.js`, fração da altura da imagem) | sim, se quiser outra paisagem |
| Tirar uma cena | os marcos dela em `marks.js`, o HTML e a chamada em `film.js`; as passagens vizinhas precisam continuar emendando (a janela forno → massa → caixa é uma peça só) | não |

### Material da pessoa
Para cada peça visual, ofereça estes caminhos, do mais simples para o mais trabalhoso, e deixe a pessoa escolher:
1. **Manter as fotos da demo por enquanto** e trocar o resto. O site fica pronto hoje.
2. **Usar fotos que ela já tem.** Pizzas: de cima, câmera perpendicular, a pizza inteira no quadro, fundo liso claro, todas no mesmo enquadramento e luz. Recorte com `arquivos/fonte/pizzas.sh` (macOS: Vision; em outro sistema, um removedor de fundo mantendo o tamanho) e alinhe com `alinha.py` (põe a borda no mesmo círculo). Forno e massa: horizontais, 1600 px, escuros. Foto que não serve (de lado, cortada, luz diferente entre os sabores) estraga o prato giratório: diga isso e proponha o caminho 3.
3. **Gerar com IA** seguindo `arquivos/receitas/LEIA.md`: os prompts que fizeram cada imagem da demo, em ordem (margherita primeiro, os outros sabores a partir dela).
4. **Sem fotos novas de sabor**: dá para ter um cardápio de um sabor só (tire o prato giratório e deixe a margherita) ou repetir a mesma foto com os nomes trocados, avisando que a foto não corresponde ao sabor.

### Regras ao trocar
- As regras de motion acima continuam valendo: título em 2 linhas no máximo, texto nunca preso ao scroll, nenhuma passagem vira corte seco, nenhum texto sobra na cena errada com rolagem rápida.
- As cinco pizzas têm de estar alinhadas (mesmo círculo, mesma luz): é isso que faz o prato e as fatias parecerem uma peça só.
- Nada de preço, depoimento ou endereço inventado como se fosse da pizzaria: o que a pessoa não informou fica `[preencher]` e entra na lista do fim.
- Todo clicável novo (link, botão, card, aba, seta, campo) entra no sistema de "Interações" acima, com os quatro estados; nunca um link ou botão solto sem hover, foco, clique e toque. Os links de exemplo (`data-demo`) recebem o link real da marca (WhatsApp, app de delivery, reservas, perfis).
- Depois de cada troca, rode o "Como checar" nos trechos que mudaram e, no fim, liste para a pessoa o que ainda é da demo (fotos, textos) e o que falta ela mandar.
