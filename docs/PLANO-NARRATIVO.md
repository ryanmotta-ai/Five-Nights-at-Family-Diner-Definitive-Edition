# Plano Narrativo — Five Nights at Family Diner: Definitive Edition

> Documento de design. Filtra as ideias da sessão de brainstorm de lore/narrativa,
> define o que entra no jogo, o que entra ajustado e o que fica pra depois.
> O roadmap de execução está em [`ROADMAP.md`](./ROADMAP.md).

---

## ⚠️ Estado real do repositório

> **Atualização:** o código v3.5 (arquivo único) agora está no repo como
> `index.html`, revisado em [`CODE-REVIEW.md`](./CODE-REVIEW.md). Ele **não** tem o
> motor de áudio, a caixinha nem os `loreDocs`; o resto desta seção continua valendo
> para essas partes.

Este repositório hoje contém **apenas o README**. O motor de áudio procedural, o
`game.js` com IA de movimento, o barramento de ambience, o sistema de telefone,
a caixinha de música e os `loreDocs` citados no brainstorm **não estão neste repo**
(nem na `main`, nem em nenhuma branch). Duas possibilidades:

1. O código vive em outro lugar e precisa ser trazido pra cá; ou
2. A "Definitive Edition" é uma reescrita do zero.

O roadmap assume o pior caso e inclui uma **Fase 0 (Fundação)** que constrói a base.
Se o código existente for pushado, a Fase 0 vira só um checklist de conferência e
todo o resto do plano se aplica igual.

---

## 1. A régua de corte

Critérios usados pra filtrar as ideias:

- **Ambiguidade > exposição.** Nenhum documento diz "Afton matou". O jogador monta
  o quadro; o jogo nunca confirma. Ideia que exige revelação explícita foi ajustada.
- **Texto e áudio procedural antes de arte.** Priorizamos o que se faz com
  `loreDocs`, Web Audio e CSS — sem depender de sprites novos.
- **Lore que muda a jogabilidade vale mais que lore que só se lê.**
- **Escopo interativo novo (UI inédita) fica por último.**

### Veredito por frente

| # | Frente | Veredito | Motivo |
|---|--------|----------|--------|
| 1 | Rosto pro canon (Henry, Afton, Ramiro) | ✅ **Entra** | Só escrita + CSS de anotação à margem. Núcleo emocional do jogo. |
| 2a | Secretária eletrônica (mãe do Tomás) | ✅ **Entra** | Reusa o canal de telefone. Um evento único e roteirizado — o melhor susto/tristeza por linha de código do plano. |
| 2b | Caderno frio do Afton | ✅ **Entra** | Só texto. Horror por omissão ("Sangue corrói as travas. Secar o forro."). |
| 2c | Degradação do jingle | ✅ **Entra** | O motor procedural já parametriza tempo/detune por definição. Custo baixo, presença enorme — é a primeira coisa que o jogador percebe entre noites. |
| 3 | Framing do arquivista (UI moderna) | ✅ **Entra (versão leve)** | Uma tela de boot "Arquivo Fazbear Entertainment" + rótulos de "fita digitalizada" resolvem 90% do efeito. Não reescrever toda a UI. |
| 4a | Cenário reativo (mancha, cabeças) | ✅ **Entra** | Estados visuais por noite via CSS/asset swap. Lore que o jogador *nota* em vez de ler. |
| 4b | As cinco almas na IA | ✅ **Entra (ajustada)** | Em vez de criança aleatória, **cada noite tem uma criança "no controle"** — determinístico, balanceável, e o jogador consegue aprender os padrões. |
| 5 | Contracheque W.A. / propósito do Motta | ✅ **Entra (nas entrelinhas)** | O cheque da Noite 5 assinado por W.A. e datado *depois* de 31/10 é um detalhe que só o jogador atento cruza com o obituário. Motta-filho-de-Ramiro fica como **sugestão**, nunca dito. |
| 6 | Mesa de investigação (quadro de cortiça) | ⚠️ **Entra reduzida, por último** | Quadro livre com barbantes arrastáveis é um mini-jogo inteiro. v1: **conexões desbloqueáveis** entre documentos (o jogador escolhe 2 docs; se a conexão é real, o barbante aparece e um insight destrava). v2 (pós-lançamento): quadro livre. |

**Nada foi cortado de vez** — as ideias são coerentes entre si. O que mudou foi
formato (6), determinismo (4b) e grau de explicitação (1 e 5).

---

## 2. Bíblia de lore (fonte única de verdade)

Toda data, nome e fato citado em qualquer documento, fita ou tela **tem que bater
com esta tabela**. Inconsistência de timeline mata o mistério.

### Linha do tempo

| Data | Evento | Onde aparece no jogo |
|------|--------|----------------------|
| 1975 | Esposa de Afton o deixa; ele passa a dormir no restaurante. Sugere-se (nunca se afirma) uma perda anterior — uma criança dele | Entrelinhas de UM único doc (memorando de RH sobre "situação de moradia do sócio") |
| 1976–77 | Afton desenvolve os trajes híbridos springlock, "feitos pra guardar uma pessoa dentro" | Caderno técnico de W.A. |
| 1978 | Cecília (7) desaparece. DOC-019 registra "odor" vindo de um traje | DOC-019 + memorando de Henry abafando |
| 1979–82 | Tomás (9), Bia, Caio e Duda desaparecem, espaçados | Recortes de jornal, ligação da mãe do Tomás |
| 1978→ | Ramiro (turno do dia) começa a anotar por conta própria; é jogado pro turno da noite | Margens manuscritas nos memorandos |
| meados out/1983 | Ramiro desaparece. Deixa a carta não enviada "Cuide da Charlotte" | Carta encontrável |
| 31/10/1983 | William Afton morre | Nota de obituário, discreta |
| 01–06/11/1983 | **As noites do jogo.** Motta, contratado às pressas pra "segurança de inventário na semana final" | OSD das câmeras crava as datas |
| Noite 5 | Contracheque de Motta assinado por "W.A." — datado depois da morte | Tela de contracheque |
| Noite 7 | Sem contrato, sem cheque. O prédio exige | Ausência deliberada da tela de contrato |
| Presente | Um arquivista digitaliza as fitas de R. e os documentos apreendidos | Framing da UI (menu, Arquivo de Lore) |

### Personagens

| Nome | Papel | Regra de escrita |
|------|-------|------------------|
| **Henry** | Sócio. Só assina. Comunicações calorosas que envelhecem mal | Nunca escreve nada incriminador. O horror é a **cumplicidade passiva** — ele escolheu não saber |
| **William Afton / "W.A."** | Sócio, showman, vestia o Spring Bonnie nas festas | Nos docs, só frieza técnica. Fala do prédio como corpo. Ele não "mata": **"preserva"** |
| **Ramiro / "R."** | Guarda do dia → noite. Some em out/1983 | Voz das margens manuscritas e das fitas. Letra míuda, tremida. A culpa (mandou Cecília "ir brincar com o coelho dourado") é sugerida em UMA fita, tarde |
| **Sr. Motta** | O guarda das noites 1–6 (e 7). Possível filho afastado de Ramiro | O jogo NUNCA confirma o parentesco. Pistas: sobrenome ausente nos docs de Ramiro, uma linha na carta "Cuide da Charlotte" |
| **Charlotte** | Filha de Henry | Só citada. Nunca aparece |
| **As cinco crianças** | Cecília (7), Tomás (9), Bia, Caio, Duda | Cada uma tem UMA cena de humanidade (jornal, ligação, desenho) e UM padrão de IA (ver §4) |

---

## 3. Especificação das mecânicas aprovadas

### 3.1 Documentos com margem manuscrita
- `loreDocs` ganham campo opcional `marginNotes: [{ anchor, text, author }]`.
- Render: texto datilografado (fonte serifada/monoespaçada) + camada absoluta com
  fonte manuscrita, rotação leve aleatória por nota, cor grafite.
- Peça-âncora: memorando burocrático de Henry sobre o "incidente de 1978" com a
  margem de R.: **"mentira. ele sabe."**

### 3.2 Secretária eletrônica (evento único)
- Noite 4, entre 02:00 e 03:00 do relógio do jogo, com o jogador olhando câmera:
  o telefone do escritório toca sozinho e cai na secretária.
- Voz processada pelo mesmo efeito de fita/telefone existente (abafada, com hiss):
  *"Alô? Vocês têm câmera, né? Meu Tomás não voltou pra casa..."* — corta no bip.
- Acontece UMA vez por save. Não repete. Destrava o recorte de jornal do Tomás no Arquivo.

### 3.3 Caderno frio de W.A.
- Série de 4–5 `loreDocs` curtos, assinados "W.A.", puramente técnicos:
  manutenção de molas, umidade, forro, travas. Um deles contém a linha
  *"Sangue corrói as travas. Secar o forro."* sem nenhum comentário.
- Destravam em noites alternadas pra ritmar a descoberta.

### 3.4 Jingle degradado
- O tema do menu é a versão festiva da Marcha do Toreador (mesma sequência de
  notas da caixinha do blackout, andamento alegre).
- Parâmetros por noite mais alta alcançada: `tempo ×(1 − 0.06·n)`,
  `detune +(n·7) cents` acumulando em vozes alternadas, mix de ruído de fita `+n·4%`.
- Na véspera da Noite 6 (06/11), o jingle entra meio tom abaixo e desiste no meio.

### 3.5 Cenário reativo
- **Noite 3+:** mancha escura no chão do palco (CAM do palco), crescendo por noite
  (3 estágios; CSS radial-gradient/asset por estágio).
- **Noite 5:** as cabeças de endoesqueleto da estante (CAM 1C) viram pra câmera.
  Sem som, sem jumpscare. Só estão viradas.
- Regra: o jogo **nunca chama atenção** pra essas mudanças. Nada de stinger sonoro.

### 3.6 As cinco almas no controle (IA por noite)
Cada noite, uma criança "dirige" o Springbonnie. Determinístico:

| Noite | Criança | Padrão de IA | Tell pro jogador |
|-------|---------|--------------|------------------|
| 1 | Cecília (7) | Lenta, hesitante, recua fácil | Passos leves, para longe das portas |
| 2 | Duda | Curiosa: fica parada olhando câmeras | Estática nas câmeras dura mais |
| 3 | Tomás (9) | Metódico, rota fixa | Sempre o mesmo caminho — dá pra aprender |
| 4 | Bia | Medrosa: **recua se o jogador pisca a luz** | Luz da porta tem uso ofensivo só nesta noite |
| 5 | Caio | Agressivo: **bate na porta mais rápido**, avança em rushes | Batidas duplas, intervalo curto |
| 6 | Todos | Alternância imprevisível dos 5 padrões dentro da noite | O caos é o tell |
| 7 | — | (ver §3.8) | — |

- Implementação: a IA de movimento lê um perfil `{ speed, retreatChance, lightFear, knockRate, camStareBias }` por noite, em vez de só um nível numérico.
- O jogador percebe que não enfrenta um robô — enfrenta crianças diferentes.
  **Nunca dizemos isso em texto.** Os nomes só se cruzam via jornais + datas.

### 3.7 Framing do arquivista (versão leve)
- Boot do jogo: 2s de tela "ARQUIVO FAZBEAR ENTERTAINMENT — ACERVO DIGITALIZADO
  — ACESSO RESTRITO" com estética de terminal moderno, antes do menu oitentista.
- O "Arquivo de Lore" é a interface do arquivista: docs com carimbo "DIGITALIZADO",
  fitas de loading com rótulo "FITA R-04 — TRANSFERÊNCIA DE MÍDIA".
- Isso **explica diegeticamente** por que o jogador lê docs confidenciais e ouve
  as fitas: você não é o Motta — você está ouvindo o que sobrou dele.

### 3.8 Contracheque W.A. e a Noite 7
- Contracheques entre noites (já no estilo FNAF). O da Noite 5 é assinado "W.A."
  com data de novembro — cruza com o obituário de 31/10 pra quem prestar atenção.
- Noite 7: **não há tela de contrato nem cheque**. Só um card do arquivista:
  *"Não há registro de contrato para esta data."*

### 3.9 Mesa de investigação v1 (conexões desbloqueáveis)
- No Arquivo, o jogador seleciona 2 itens (doc, fita, jornal). Se a conexão é
  real (tabela de pares válidos, ex.: DOC-019 ✕ fita corrompida da Noite 4),
  um barbante liga os dois no quadro e um **insight** curto destrava.
- ~10 conexões válidas. Completar todas destrava o doc final do arquivista.
- Sem drag-and-drop livre na v1. Quadro de cortiça é só o layout visual.

---

## 4. Regras de escrita (pra qualquer doc novo)

1. Nenhum documento nomeia crime ou culpado. Burocracia, técnica ou afeto — nunca confissão.
2. Datas sempre conferidas contra a bíblia (§2).
3. Henry: caloroso e evasivo. W.A.: frio e possessivo. R.: culpado e urgente. Três vozes inconfundíveis.
4. Cada criança tem no máximo 2 aparições em texto. Escassez = peso.
5. Documentos em PT-BR; carimbos e cabeçalhos corporativos podem misturar EN (Fazbear Entertainment).
