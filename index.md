# Índice

Catálogo de tudo que existe no cofre. Atualizado a cada ingest. Primeira parada de toda query.

**Estado:** 7 fontes · 33 páginas · 6 funcionários · atualizado em 2026-12-22
**Domínio:** Agência de Viagem Particular — viabilizar a viagem de família dos Lemos
**🎯 A viagem:** Itália · Suíça · Disneyland Paris — **set/2028** · **16 dias** (revisado 13/09) — ~R$ 59.400

---

## Entrada

- [[wiki/overview|Visão Geral do Cofre]] — porta de entrada: o que é este cofre e onde está cada coisa.
- [[wiki/a-agencia|A Agência]] — os 6 funcionários, o que cada um evita, e a ordem de trabalho que não se inverte.

## A missão

- [[wiki/sintese/o-sonho|O Sonho]] — **a página central.** Quem viaja, para onde, quando e por quanto. A tese v1: a viagem é setembro de 2028. `confianca: media`
- [[wiki/roteiros/rota-mestra|A Rota Mestra]] — a descoberta que define a viagem: os três sonhos formam uma linha reta, Milão → Suíça → Paris. **Destinos fechados** em 13/09: Zermatt e Piemonte cortados. `alta`
- [[wiki/consultas/onde-exatamente|Onde Exatamente — o veredito de destinos]] — **decisão fechada**: Arranjo A, 14 dias, corta Zermatt e Piemonte. Detalhe dia a dia, trens cênicos, e a tensão nova de Paris (Disney+Versalhes+Louvre em só 2 dias). `alta`
- [[wiki/consultas/melhor-epoca|A Melhor Época]] — por que fim de setembro, critério por critério. Inclui o que a flexibilidade do homeschooling compra em dinheiro. `media`

## Financeiro

- [[wiki/financeiro/estrategia-livelo|Estratégia Livelo]] — saldo real confirmado: **79.479 pontos, sem expiração** ([[wiki/fontes/extrato-livelo|extrato 13/09]]). Cobre um trecho (~R$ 2.200–4.000) sem aporte; com aporte, ~R$ 5.500. `media`
- [[wiki/financeiro/plano-de-viabilidade|Plano de Viabilidade]] — **a data: setembro de 2028, 16 dias** (revisado 13/09). Custo-alvo em 3 cenários (~R$ 46k / 59,4k / 79k), as 7 alavancas que fecham a diferença, e a linha do tempo do dinheiro. `media`

## Ofertas

- [[wiki/ofertas/historico-de-precos|Histórico de Preços]] — âncoras de baixa confiança das rotas GIG–Milão/Roma/Veneza/Paris (**107 rodadas**: 09-18 a 01-02, cento e oito dias corridos, todas com `WebFetch`/`curl` bloqueados para sites de viagem por política de rede do ambiente — bloqueio confirmado como negação de política (403/`connect_rejected`/`ENOTFOUND`), mesmo bloqueio estrutural de sempre; só `WebSearch` funciona). Nenhuma linha de base real de ago–set/2027 estabelecida ainda. O achado de **12-22** (primeiro par de datas com ano+janela certos simultaneamente: GIG-FCO 15/set–1/out/2027, R$ 6.005–6.832/pax; CDG-GIG 1–30/set/2027, R$ 5.153–5.543/pax — ambos 13–24% **acima** do teto de referência de R$ 4.457/pax) foi **reconfirmado em 12 rodadas seguidas** (até 01-02) para GIG-FCO, ainda 1 pax/sem `WebFetch`, não promovido a oferta; CDG-GIG não reapareceu na busca de 01-02 (lacuna, não retratação). Ver notas datadas e o bloco "Histórico consolidado de tentativas" na própria página para o detalhe rodada a rodada. Testes periódicos de GIG-MXP em set/2028 não encontram disponibilidade (venda ainda não abriu, projeção ~out/2027). Decisão do Fabio pendente desde 09-20 (mais de 3 meses); causa raiz diagnosticada em 12-13 (ambiente roda com rede `limited`, zero hosts liberados; correção exige o Fabio rodar manualmente e aprovar liberação de rede, ou liberar hosts no menu do ambiente) — ainda sem resposta em 01-02. Gatilho nº 1 criado, janela ampliada, **pausado até out/2027** (cias vendem ~330 dias à frente).

## Logística

- [[wiki/logistica/regras-de-compra|Regras de Compra]] — **leia esta.** O que eu posso e não posso executar; por que eu não compro; e o dossiê de execução que resolve o problema de outro jeito.
- [[wiki/logistica/checklist-prazos|Checklist de Prazos]] — linha do tempo regressiva a partir de set/2028. Passaportes ✅; extrato Livelo ✅ (13/09); **ETIAS** é o item a vigiar.

## Destinos

- [[wiki/destinos/cinque-terre|Cinque Terre]] — pedido fundamental. **Entra.** `media`
- [[wiki/destinos/verona|Verona]] — pedido fundamental, com desvio ao Valpolicella (colheita de uva). **Entra.** `media`
- [[wiki/destinos/jungfrau-interlaken|Jungfrau / Interlaken]] — o coração alpino, com o trenó na neve confirmado (Snow Fun Park). **Entra — é o coração.** `media`
- [[wiki/destinos/engadina-st-moritz|Engadina / St. Moritz]] — conector via linha do Bernina (Tirano→Chur). **Entra como conector.** `media`
- [[wiki/destinos/zermatt|Zermatt]] — o Matterhorn. **Cortado** em 13/09/2026 (decisão do Fabio). `media`
- [[wiki/destinos/piemonte-langhe|Piemonte / Langhe]] — colheita de uva e trufa. **Cortado** em 13/09/2026 — a colheita muda para o Valpolicella. `media`
- [[wiki/destinos/paris|Paris — Eurodisney, Versalhes, Louvre]] — destino final. Pedido de 13/09: os três programas mínimos. **Tensão em aberto:** só 2 dias reservados no Arranjo A. `media`

## Roteiros

- [[wiki/roteiros/rota-mestra|A Rota Mestra]] — o corredor Milão → Suíça → Paris e por que a ordem é essa. Destinos fechados em 13/09.
- [[wiki/consultas/onde-exatamente|Onde Exatamente]] — o Arranjo A completo, dia a dia (14 dias), com os trens cênicos e o veredito de cada destino.
- *Grade dia a dia formal com traslados: pendente, trabalho do `arquiteto-roteiro`.*

## Conceitos — metodologia

- [[wiki/conceitos/wiki-compilada-vs-rag|Wiki Compilada vs. RAG]] — compilar o conhecimento uma vez em vez de re-derivá-lo a cada pergunta. `alta`
- [[wiki/conceitos/ciclo-ingest-query-lint|Ciclo Ingest / Query / Lint]] — as três operações que mantêm o cofre vivo. `alta`
- [[wiki/conceitos/arquitetura-tres-camadas|Arquitetura de Três Camadas]] — raw / wiki / schema como compilador. `alta`

## Entidades

- [[wiki/entidades/obsidian|Obsidian]] — a interface de leitura do cofre; inclui o que falta configurar. `ferramenta`
- [[wiki/entidades/memex|Memex (1945)]] — o ancestral da ideia. `historico` · `media`

## Fontes

- [[wiki/fontes/briefing-fundador|Briefing Fundador]] — o Fabio define a missão da agência; o que foi pedido e a única coisa que eu recusei. `2026-09-01`
- **Briefing completo** — `raw/2026-09-01-briefing-completo.md`: família, origem, poupança, destinos, janela e padrão de viagem. *(fonte lida direto; conteúdo compilado em [[wiki/sintese/o-sonho|O Sonho]])* `2026-09-01`
- [[wiki/fontes/llm-wiki-padrao|LLM Wiki — Um Padrão para Bases de Conhecimento Pessoais]] — documento fundador do método. `2026-09-01`
- [[wiki/fontes/extrato-livelo|Extrato Livelo — 13/09/2026]] — saldo real 79.479 pts, sem expiração; resolve a tarefa urgente do checklist. `2026-09-13`
- [[wiki/fontes/decisao-paris|Decisão sobre Paris e corte de Zermatt/Piemonte]] — Paris ganha os 3 compromissos (Disney, Versalhes, Louvre); destinos italianos/suíços fechados. `2026-09-13`
- [[wiki/fontes/decisao-16-dias|Decisão — duração de 16 dias]] — viagem estica de 14 para 16 dias para não apertar Paris; +R$ 3.600 no custo-alvo realista. `2026-09-13`

## Consultas arquivadas

- [[wiki/consultas/melhor-epoca|A Melhor Época]] — resposta à pergunta "qual a melhor janela do ano". `2026-09-01`
- [[wiki/consultas/relatorio-mensal-2026-09|Relatório Mensal — Setembro/2026]] — primeiro relatório visual do concierge, com fotos reais de Lauterbrunnen, Zermatt e Langhe. `2026-09-13`
- [[wiki/consultas/relatorio-mensal-2026-10|Relatório Mensal — Outubro/2026]] — a decisão Zermatt/Piemonte celebrada como resolvida; nova decisão pendente é sobre a vigilância de preços bloqueada; dois itens Livelo vencidos desde 30/09 sinalizados. `2026-10-15`
- [[wiki/consultas/relatorio-mensal-2026-11|Relatório Mensal — Novembro/2026]] — a decisão pendente segue sendo a vigilância de preços (58 rodadas bloqueadas, 56 dias sem resposta), agora com recomendação do concierge pela cadência semanal; itens Livelo seguem vencidos (46 dias); lacuna declarada de poupança real não registrada. `2026-11-15`
- [[wiki/consultas/relatorio-mensal-2026-12|Relatório Mensal — Dezembro/2026]] — decisão da vigilância de preços agora com caminho técnico concreto (diagnóstico de 13/12: rede do ambiente sem hosts liberados); 89 rodadas bloqueadas, 86 dias sem resposta; itens Livelo vencidos há 76 dias; lacuna de poupança real segue sem registro. `2026-12-15`

---

## Funcionários — `.claude/agents/`

| Nome para invocar | Papel |
|---|---|
| `controlador-financeiro` | custo-alvo, curva de poupança, veredito de orçamento |
| `cacador-ofertas` | preços, monitoramento, dossiê de execução |
| `curador-destinos` | destinos, melhor época, adequação ao perfil |
| `arquiteto-roteiro` | dia a dia, passeios, translados, 3 variações |
| `despachante` | passaporte, visto, vacina, seguro, prazos |
| `concierge-visual` | apresentação com fotos reais, material de decisão |

## Controle

- [[CLAUDE|CLAUDE.md]] — o schema, agora com §9 (o domínio).
- [[log|log.md]] — histórico cronológico.
- [[hot-cache|hot-cache.md]] — memória quente entre sessões.
- `meta/templates/` — [[meta/templates/molde-fonte|fonte]] · [[meta/templates/molde-entidade|entidade]] · [[meta/templates/molde-conceito|conceito]] · [[meta/templates/molde-sintese|síntese]]
- `meta/lint/` — relatórios de saúde *(vazio)*
