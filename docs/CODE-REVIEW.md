# Code Review — v3.5 (`index.html`)

> Revisão do código original de arquivo único. O commit anterior a este traz o
> arquivo **exatamente como estava**, então `git diff HEAD~1 -- index.html` mostra
> só as correções.

## Resumo

A base é boa: o jogo é inteiro em HTML/CSS/JS puro, sem dependências, com um
escritório 2.5D bem resolvido em CSS, IA simples e legível e um bom clima (CRT,
poeira, telefone). Os problemas estavam concentrados em **save/progresso**, em
**inconsistências entre mouse e teclado** e em **efeitos visuais que nunca
apareciam** por conflito de CSS.

Tudo foi verificado num navegador real (Chromium/Playwright): cada bug abaixo
foi **reproduzido antes** da correção, e uma bateria de 38 checagens (fluxo de
menus, vitória, blackout, jumpscare, portas, luzes, câmeras, Custom Night, save
corrompido, `localStorage` bloqueado) passou depois.

---

## Bugs corrigidos

### 🔴 Críticos: progresso e menus

| # | Problema | Causa | Correção |
|---|----------|-------|----------|
| 1 | **Select Night ignorava a noite escolhida**: sempre jogava a maior noite liberada | `selectNight()` setava `currentNight` e chamava `startGame(false)`, que relia o save e sobrescrevia | `startNight(n)` recebe a noite explicitamente |
| 2 | **Rejogar uma noite antiga apagava o progresso** (save na 4, vence a 1 → save vira 2). O mesmo com *New Game* | `setItem(currentNight + 1)` sem comparar com o save atual | `saveUnlockedNight()` só avança, nunca regride |
| 3 | **Vitória salva só 6 s depois**: fechar a aba na tela das 6 AM perdia a noite | `setItem` dentro do `setTimeout` final | Salva no instante da vitória |

### 🟠 Gameplay

| # | Problema | Causa | Correção |
|---|----------|-------|----------|
| 4 | **Animatrônicos invisíveis nos corredores (2A/2B/4A/4B) e na sala de jantar** | A camada da câmera usa `filter: contrast(1.5)`, que transforma em preto puro tudo abaixo de ~`#2b2b2b`: corredor `#111`/`#222` e silhueta `#0a0a0a` sumiam juntos. Além disso a animação `static-twitch` anima `transform` e **sobrescrevia** o `transform` das classes `.pos-*`: a escala perto/longe nunca era aplicada e a posição "perto" ficava abaixo da borda da tela | Fundo do fim do corredor e da sala iluminados (silhueta preta recortada contra a luz); `.pos-*` usam as propriedades `scale`/`translate`, que não conflitam com `transform`; Fredbear do palco saiu de trás do mapa |
| 5 | **Nível 0 não desligava o animatrônico**: na Custom Night 0/0, o Spring andava (bônus +2) e o Fred andava com o monitor aberto (+8) | O bônus era somado antes de checar o nível | Nível 0 = desligado, como no FNAF. ⚠️ **Muda a Noite 1**: a tabela dava `fredbear: 0`, então agora ele fica no palco a noite toda |
| 6 | **O teclado burlava o monitor**: A/D/Q/E funcionavam com as câmeras levantadas, coisa impossível com o mouse (o monitor cobre o escritório) | Sem checagem de `state.monitor` | Portas e luzes bloqueadas com o monitor aberto; abrir o monitor apaga as luzes |
| 7 | **Segurar A/D/S** abria e fechava porta/monitor em loop | Auto-repeat do `keydown` | `if (e.repeat) return` |
| 8 | **Câmera congelada**: o animatrônico podia andar com você olhando e a imagem não mudava | A cena só era redesenhada ao trocar de câmera | A cada passo da IA, se a cena da câmera atual mudou, redesenha com glitch (`describeCam()` compara o antes e o depois) |
| 9 | **Luz acesa não mostrava quem chegava**: era preciso soltar e apertar de novo | O inimigo só era avaliado no clique | `refreshDoorView()` roda também a cada passo da IA |
| 10 | **Aba em segundo plano** desequilibrava a noite: o relógio andava 5x mais devagar enquanto a IA seguia normal | O navegador espaça o `setInterval` de 200 ms para ≥1 s; cada tick somava um valor fixo | Relógio e energia usam o tempo real decorrido (`performance.now()`, com teto de 1 s por tick). Duração da noite e consumo continuam **idênticos** à v3.5 |

### 🟡 Robustez e polimento

| # | Problema | Correção |
|---|----------|----------|
| 11 | O efeito "sem sinal" ao trocar de câmera **nunca aparecia**: `feed.className = 'camera-feed'` o apagava no mesmo frame | `classList.toggle('cam-dark', …)` |
| 12 | O texto da câmera ficava **preso em 50% de opacidade** depois de cair numa câmera escura | Opacidade resetada a cada render |
| 13 | O nome da câmera mudava ao reabrir o monitor ("PALCO PRINCIPAL" → "PALCO"), porque era lido do `innerText` do botão | Tabela `CAMERAS` como fonte única |
| 14 | Trocar de janela segurando Q/E deixava a **luz acesa para sempre** (o `keyup` nunca chega) | Handler de `blur` apaga as luzes |
| 15 | Botões LUZ **não funcionavam no touch** (só `mousedown`/`mouseup`) | Pointer events + `touch-action: none` |
| 16 | Save corrompido virava "Noite NaN" com dificuldade 20/20; `localStorage` bloqueado (aba anônima, iframe) lançava exceção | `readSavedNight()` valida, limita a 1–5 e usa `try/catch` |
| 17 | `updateCnValue(undefined)` gerava `NaN`, que passava pelos limites (`NaN < 0` é `false`) e o animatrônico nunca se mexia | `clampLevel()` |
| 18 | Os timers do telefone não eram cancelados na morte nem na vitória | `stopPhoneCall()` |
| 19 | Botões bloqueados da seleção de noite tinham `opacity` inline que nunca era resetada, e a classe `locked` não tinha CSS | `.ns-btn:disabled` |
| 20 | "ABRIR/FECHAR MONITOR" eram `<div onclick>`, inalcançáveis pelo teclado | Viraram `<button>` |
| 21 | Sala de jantar vazia não mostrava "(Limpo)" se alguém ainda estava no palco | Rótulo baseado em "tem alguém no quadro?" |
| 22 | CAM 3 "Dispensa" (ato de dispensar) | "Despensa" |

### 🔒 Segurança: botão "✨ DESAFIO IA"

O botão chamava a API do Gemini **direto do navegador** com `const apiKey = ""`.
Esse é o padrão do Gemini Canvas, que injeta a chave em tempo de execução; fora
dele (GitHub Pages, arquivo local) a chamada **sempre** falhava com "Connection
failed.". Colocar uma chave real ali a deixaria **pública** no código-fonte. O
modelo também era um *preview* datado, e a resposta do modelo ia direto para
`innerHTML` (injeção de HTML).

➡️ Substituído por **"✨ DESAFIO SURPRESA"**: 8 desafios temáticos gerados
localmente (funciona offline), texto via `textContent` e valores validados. Se
quiser IA de verdade no futuro, ela precisa de um backend pequeno (ex.: uma
função serverless) que guarde a chave.

---

## Limpeza de código

- Tabelas no topo: `STORY_DIFFICULTY`, `ANIMATRONICS` (lado, cor do jumpscare,
  bônus, recuo, limite de ataque) e `CAMERAS`. Acabou o `if (name === 'fredbear')`
  espalhado.
- `describeCam()` (o que a câmera mostra, sem aleatoriedade) separado de
  `updateCamVisuals()` (o render, com o efeito de câmera escura).
- `startGame(newGame)` → `startNight(n)` → `beginNight()`, um caminho só para
  história e Custom Night.
- Removidos dezenas de `if (els.x)` defensivos; `initDOM()` agora avisa no
  console se faltar algum elemento.
- Miudezas: `hour + (hour === 12 ? " AM" : " AM")`, vários `if` na mesma linha
  e `document.getElementById('office')` repetido em vez de `els.office`.
- A chave do save (`fnaf_origins_night`) foi mantida, então saves antigos continuam
  valendo.

---

## Mudanças de comportamento para você confirmar

1. **Noite 1 sem Fredbear.** Consequência direta do item 5. Se a ideia era ele
   já andar quando você abre as câmeras, basta mudar `STORY_DIFFICULTY[1].fredbear`
   para 1.
2. **Teclado bloqueado com o monitor aberto** (item 6). Deixa teclado e mouse com
   as mesmas regras.
3. **New Game não apaga o progresso.** Começa da Noite 1, mas o save só avança.
   No FNAF original o New Game zera; aqui preferi não destruir progresso sem
   confirmação.
4. **Desafio IA → Desafio Surpresa** (offline).

---

## Sugestões não aplicadas (fora do escopo de "corrigir")

- **Dividir em `index.html` + `style.css` + `game.js`**, como prevê a Fase 0 do
  [`ROADMAP.md`](./ROADMAP.md). Ficou num arquivo só para este diff mostrar só as
  correções.
- **Idioma misturado**: "New Game / Continue / Night Complete / CASSETTE PLAYING"
  ao lado de "ENERGIA / PORTA / Noite 1". E o subtítulo diz "REMASTERED" enquanto
  a versão diz "Definitive Edition".
- **`location.reload()` como reset**: funciona, mas "Tentar Novamente" volta ao
  menu e perde os níveis da Custom Night.
- **O blackout sempre mata**: o relógio para. No FNAF, chegar às 6 AM no escuro
  salva o jogador.
- **Depois de vencer a Noite 5 não acontece nada**: o Continue repete a 5. A
  tabela antiga tinha um `default: 20/20` inalcançável, que parece um rascunho da
  Noite 6.
- Câmeras 1C, 3, 5 e 6 são só texto; 2B/4B mostram o mesmo que 2A/4A.
- Layout fixo: o mapa de 420 px cobre parte da câmera em telas pequenas, e no
  celular em retrato o jogo não fica jogável.
- A energia não mostra a porcentagem em número.
- Sem áudio. O roadmap já prevê o motor Web Audio.
