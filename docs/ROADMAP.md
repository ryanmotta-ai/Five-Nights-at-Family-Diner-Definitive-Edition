# Roadmap de Implementação — Five Nights at Family Diner: Definitive Edition

> Ordem de execução das frentes aprovadas no [`PLANO-NARRATIVO.md`](./PLANO-NARRATIVO.md).
> Cada fase termina jogável. Nenhuma fase depende de uma posterior.

---

## Fase 0 — Fundação

O código v3.5 (arquivo único) foi trazido como `index.html` e revisado; veja
[`CODE-REVIEW.md`](./CODE-REVIEW.md). Ele já tem escritório, 2 portas, luzes,
câmeras, energia, telefone em texto e save da noite máxima. O que o brainstorm
descreve além disso (motor Web Audio, caixinha, `loreDocs`) **não** está nele.

- [x] **Decisão:** trazer o código existente de onde estiver **ou** confirmar reescrita do zero → trazido (v3.5)
- [ ] `index.html` + `style.css` + `game.js` — escritório, 2 portas, luzes, painel de câmeras
- [ ] Loop de noites 1–6 (+7 oculta), relógio 00:00→06:00, energia
- [ ] OSD das câmeras com data real por noite (01/11/1983 → 06/11/1983)
- [ ] Motor Web Audio: `AudioContext` único, bus de ambience, bus de SFX, master gain
- [ ] Sistema de telefone: agendamento por noite, efeito de fita/voz abafada
- [ ] Caixinha de música: Marcha do Toreador procedural no blackout
- [ ] Sistema `loreDocs`: dados (`id`, `title`, `body`, `unlock`), tela "Arquivo de Lore", persistência em `localStorage`
- [ ] Save/unlock em `localStorage` (noite máxima, docs vistos, eventos únicos disparados)

**Pronto quando:** dá pra jogar as noites 1–5 com um Springbonnie de IA por nível
numérico e ler documentos destravados. Sem lore nova ainda.

---

## Fase 1 — A voz dos documentos *(só escrita + CSS; maior retorno por esforço)*

- [ ] Bíblia de lore congelada (tabela do PLANO §2 revisada e fechada)
- [ ] Mecânica de **margem manuscrita** nos `loreDocs` (`marginNotes`, camada CSS com fonte manuscrita) — PLANO §3.1
- [ ] Memorandos de Henry (2–3): calorosos, evasivos — um deles com a margem **"mentira. ele sabe."**
- [ ] Caderno frio de W.A. (4–5 docs técnicos) — PLANO §3.3
- [ ] Carta não enviada de R.: "Cuide da Charlotte"
- [ ] DOC-019 (o odor, 1978) + recortes de jornal das 5 crianças
- [ ] Contracheques entre noites; o da Noite 5 assinado "W.A." datado pós-31/10 — PLANO §3.8
- [ ] Obituário discreto de W.A. (31/10/1983)
- [ ] Curva de unlock: que doc abre em que noite (ritmo de descoberta)

**Pronto quando:** um jogador que só lê os docs já consegue montar (errado e
depois certo) a história de 1978–1983.

---

## Fase 2 — As vozes do além *(áudio; reusa o motor da Fase 0)*

- [ ] **Jingle degradado no menu** — PLANO §3.4: versão festiva do Toreador; tempo/detune/hiss em função da noite máxima do save. *Começar por aqui: é a vitória mais visível.*
- [ ] **Secretária eletrônica — mãe do Tomás** — PLANO §3.2: evento único na Noite 4, mesma cadeia de efeito do telefone, destrava o jornal do Tomás
- [ ] Fitas de R. nas telas de loading (rótulos "FITA R-0x — DIGITALIZADA"), incluindo a fita corrompida da Noite 4
- [ ] Fita tardia de R. com a culpa da Cecília ("mandei ela ir brincar com o coelho dourado") — uma só, perto do fim

**Pronto quando:** menu, loading e madrugada carregam a história sem nenhum texto novo na tela.

---

## Fase 3 — O prédio que lembra *(gameplay; mexe em balanceamento)*

- [ ] **Perfis de IA por criança** — PLANO §3.6: refatorar a IA de nível numérico para perfil `{ speed, retreatChance, lightFear, knockRate, camStareBias }`; tabela Noite 1→Cecília … Noite 5→Caio; Noite 6 alterna
- [ ] Tells audíveis/visuais por perfil (batida dupla do Caio, recuo da Bia à luz, rota fixa do Tomás)
- [ ] **Cenário reativo** — PLANO §3.5: mancha no palco (Noite 3+, 3 estágios), cabeças da CAM 1C viradas (Noite 5). Sem stinger, sem destaque
- [ ] Passe de balanceamento: cada noite vencível por jogador mediano; Caio (5) é o pico
- [ ] Playtest das noites 1–6 completas

**Pronto quando:** dois jogadores descrevem "o bicho da Noite 4" e "o da Noite 5"
como criaturas diferentes — sem o jogo nunca ter dito os nomes.

---

## Fase 4 — O arquivista *(meta-camada; fecha o pacote)*

- [ ] Boot "ARQUIVO FAZBEAR ENTERTAINMENT" (2s) + carimbos "DIGITALIZADO" nos docs — PLANO §3.7
- [ ] Noite 7 sem contrato: card *"Não há registro de contrato para esta data."* — PLANO §3.8
- [ ] **Mesa de investigação v1** — PLANO §3.9: quadro de cortiça, seleção de pares, ~10 conexões válidas, insights, doc final do arquivista
- [ ] Doc final: relatório do arquivista no presente, que **não conclui** — devolve a ambiguidade pro jogador

**Pronto quando:** zerar a Noite 6 + fechar as 10 conexões destrava o relatório
final, e a pergunta "o Motta era filho do Ramiro?" continua sem resposta oficial.

---

## Pós-lançamento (ideias mantidas, fora do escopo v1)

- Mesa de investigação v2: quadro livre com barbantes arrastáveis
- Variação aleatória de criança-no-controle em modo custom (estilo Custom Night)
- Mais mensagens de secretária (outras famílias) em replays

---

## Ordem resumida

```
Fase 0 (fundação) ──► Fase 1 (docs) ──► Fase 2 (áudio) ──► Fase 3 (IA/cenário) ──► Fase 4 (meta)
                       └─ jingle degradado pode ser antecipado pra logo após a Fase 0
```

Primeira tarefa de código com lore: **jingle degradado** (§3.4) — exatamente como
votado no brainstorm — seguida do **caderno do Afton** (§3.3), que é só escrita.
