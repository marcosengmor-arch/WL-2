# MÓDULO 08 — GOOGLE TRENDS: TOP 30 SEARCH TRENDS COM MAIOR POTENCIAL PARA JANEIRO DE 2027
**Mercado:** EUA · **Data:** 04/12/2026 · **Série interna:** `US_WEIGHT_LOSS_MARKET_INTELLIGENCE/data/GOOGLE_TRENDS.csv` (74 termos, pytrends, geo=US, coleta 19/11/2026, janelas 3 m e 12 m) + `data/GOOGLE_TRENDS_SUMMARY.md`. **Fontes externas de hoje:** relatórios de terceiros obtidos por WebSearch (Rising Trends nov/2026, SmartScout, peptides.io, estudos acadêmicos de sazonalidade, imprensa).

> **Rótulos:** **FATO** · **SINAL** · **INFERÊNCIA** · **PREVISÃO** (ver Módulo 07). **Índice relativo** (Google Trends, 0–100 em relação ao termo-âncora do lote) ≠ **volume absoluto** (buscas/mês, estimado por ferramentas de terceiros). Nunca somar nem comparar os dois. Sazonalidade: ver seção 3.

---

## 0. Leitura executiva (10 linhas)

1. **O Google Trends não abriu hoje** (regra do projeto); a série de 12 meses até 19/11 é a nossa base, e os relatórios de terceiros cobrem nov/2026. **Google "Year in Search 2026" ainda não foi publicado** até 04/12 (normalmente sai entre 8 e 12/12).
2. **Janeiro é o pico anual de "weight loss" e "diet"** desde 2004 (estudo Google Trends 2004–2024: pico em janeiro, mínimo em dezembro). **FATO.** Nossa série confirma o vale: "weight loss" caiu de 81,6 (Q2) para 51,9 (Q4).
3. **Mas o pico de janeiro está mudando de forma**: em jan/2026, "weight loss recipes" caiu −25% a/a e "protein" subiu +25% (newsletter Early Stage Growth); "weight loss pills" está em queda (Rising Trends). **SINAL.** A avatar busca "o que comer", não "o que cortar".
4. **A conversa de menopausa é a que mais acelerou no trimestre** da série interna: "perimenopause weight gain" 9,4→26,1; "hormone therapy weight loss" 0→10,7; "weight loss after 50" 0→9,9; "menopause belly fat" 1,4→4,9 com rising "how to get rid of belly fat after menopause" (+189.900%). **FATO (índice relativo).**
5. **"Peptides" é o termo em alta mais forte fora da série interna**: "peptides weight loss" +173% (165K/mês); "peptide" 6x a/a. **SINAL** (fontes com interesse comercial).
6. **Os truques de cozinha estão em declínio na busca**: gelatin trick −92% em 12 m; baking soda trick migrou para homens; pink salt morto. O próximo não existe ainda.
7. **Creatina para mulheres** está em patamar alto e estável na busca (11x o gelatin trick), com volume absoluto estimado em ~174K/mês; "breaks seasonal pattern" (press release). Vetada como eixo.
8. **GLP-1 continua o maior cluster**: "glp 1" = 100 nas top queries de "weight loss"; Zepbound teve pico em 10/11/2026 (alerta FDA/preços); Wegovy pill com um ano de mercado em janeiro/2027 e preço subindo (US$ 149→199; um guia não verificado cita lista US$ 675 em 01/01/2027).
9. **Ceticismo entra na busca**: "is cortisol belly a real thing" (+60%), "does chia seed water help you lose weight" (+70%), "do berberine patches work" (+300%), "can I drink clove water everyday" (+190%). **INFERÊNCIA:** a avatar pesquisa para desconfiar; a copy precisa responder a pergunta antes de vender.
10. **PREVISÃO para janeiro/2027 (MÉDIA-ALTA):** sobem "menopause belly", "GLP-1 pill", "peptides", "fiber/high protein recipes", "creatine for women"; ficam estáveis "cortisol", "black seed oil", "clove water"; caem "gelatin trick", "baking soda trick" (feminino), "food noise", "Ozempic face".

---

## 1. Método

1. **Série interna (DADO):** 74 termos × 2 janelas (3 m: primeiros 30 d / últimos 30 d / últimos 7 d; 12 m: médias trimestrais q1–q4), três lotes com âncoras diferentes ("weight loss" para `ingredients`/`avatar`; "gelatin trick" para `niche`). Rising/top queries por termo. Status de busca calculado em 19/11.
2. **Atualização externa (04/12):** 18 buscas estendidas; nenhuma página aberta por WebFetch (hosts fora da rede permitida). Números são os publicados nos trechos de resultado.
3. **Projeção de janeiro:** sazonalidade histórica (estudos) × aceleração do trimestre (série) × eventos conhecidos (preço de GLP-1, calendário de VSLs de jan/2026) × regra do projeto.
4. **Confiança:** ALTA = série interna + fonte externa concordam; MÉDIA = só uma das duas; BAIXA = inferência.

---

## 2. TOP 30 SEARCH TRENDS PARA JANEIRO DE 2027

Legenda de colunas: **Período** = janela do dado; **Variação** = o que foi medido (índice relativo ou % de terceiros); **Sazon.** = comportamento histórico em janeiro; **Acel.** = tendência nas últimas semanas da série; **Região** = US salvo indicação; **Público** = quem provavelmente busca; **Previsão** = jan/2027.

| # | Termo | Período | Variação (rótulo) | Sazon. jan | Acel. | Público provável | Previsão jan/27 | Conf. | Fonte |
|---|---|---|---|---|---|---|---|---|---|
| 1 | **menopause belly fat** | 3 m até 19/11 | 1,4→3,4→4,9; rising "how to get rid of belly fat after menopause" +189.900% (FATO, índice) | alta (resolução + "barriga") | ↑↑ | mulheres 45–65 | **↑ forte**; termo-lead da categoria | ALTA | GT interna; FMI |
| 2 | **perimenopause weight gain** | 3 m | 9,4→19,0→26,1 (pico 27/08); rising "perimenopause sudden weight gain" +130% (FATO) | média-alta | ↑↑ | 40–52 | ↑ | ALTA | GT interna |
| 3 | **hormone therapy weight loss** | 3 m | 0→5,7→10,7 (pico 03/10) (FATO); coincide com fim do black box/estudo HT+GLP-1 | média | ↑↑ | 50–65 | ↑ (notícia de HRT segue) | MÉDIA | GT interna |
| 4 | **weight loss after 50** | 3 m | 0→7,8→9,9; rising "50 pound weight loss before and after" +200% | alta | ↑ | 50–70 | ↑ forte em jan | ALTA | GT interna |
| 5 | **how to speed up metabolism after 40** | 3 m rising | +665.500% (FATO, rising query de "metabolism after 40") | alta | ↑ | 40–55 | ↑ | MÉDIA | GT interna |
| 6 | **weight loss** (genérico) | 12 m | 65,9→81,6→80,5→51,9; pico 07/06/2026 (FATO); jan é pico anual 2004–2024 (FATO, estudo) | **pico anual** | ↓ sazonal | todos | ↑↑ (sobe de dez para jan), mas com mix diferente (protein > recipes) | ALTA | GT interna; Cambridge/PLoS |
| 7 | **glp 1** | top query de "weight loss" | =100 (FATO) | alta (franquia zera; preço) | → | 35–65 | ↑ | ALTA | GT interna |
| 8 | **Wegovy pill** | 12 m | pico 04/01/2026 (lançamento); 3,5–4,9 estável; rising "wegovy pill vs injections data" +13.300% (FATO) | **pico em janeiro** (aniversário; reajuste de preço) | → | 40–65 | ↑ (preço US$ 149→199; lista 2027 incerta) | MÉDIA | GT interna; Fierce Pharma |
| 9 | **Zepbound** | 3 m | pico 10/11/2026 (alerta FDA/preços); rising "ozempic zepbound eye risk warnings" +56.200% | média | ↑ | 40–65 | → / ↑ se houver notícia de preço | MÉDIA | GT interna |
| 10 | **peptides weight loss** | nov/2026 | **+173%, 165K/mês** (SINAL, Rising Trends); "peptide" 1,22M/mês mar/26 vs 201K (6x) | média-alta | ↑↑ | 35–60, mais homens | ↑↑; vocabulário novo da categoria | MÉDIA | Rising Trends; peptides.io |
| 11 | **retatrutide** | 2026 | vídeos 2,2 M (base); experimental, não aprovado | média | ↑ | biohackers, 35–55 | ↑ (risco de marca) | BAIXA | peptides.io |
| 12 | **GLP-1 microdosing** | 2026 | 15% dos usuários injetáveis já microdosaram, 9,3% atuais (Evidation/ISPOR 2026) (SINAL) | média | ↑ | mulheres 40–60 (náusea 2,5x) | ↑ | MÉDIA | Yahoo Health; PeptideDeck |
| 13 | **what happens when you stop taking Ozempic** | 3 m rising | +100.050% (FATO) | alta (reganho pós-festas) | ↑ | ex-usuárias 40–65 | ↑ — **sub-avatar "after the shot"** | ALTA | GT interna |
| 14 | **GLP-1 supplement / natural GLP-1 supplement** | 3 m | "glp 1 natural supplement" +1.000%; marcas donas: "embody" +4.682.250%, "medvi" (FATO) | alta | ↑ | 40–65 | ↑; busca de marca domina | ALTA | GT interna |
| 15 | **GLP-1 friendly** | 3 m | 1,4→2,7→3,6 (em aceleração leve, varejo) | média | ↑ | compradoras de supermercado | ↑ leve | MÉDIA | GT interna; AP |
| 16 | **creatine for women** | 12 m / abs. | 44,5→71,8→65,5→45,4 (patamar alto); ~174.400/mês, +33.800 a/a (SINAL); "best creatine for women" top | **quebra padrão sazonal** (release) | → busca / ↑ varejo | 40–65 | ↑ em jan (resolução) | ALTA | GT interna; SmartScout |
| 17 | **fibermaxxing / fiber for weight loss / psyllium husk weight loss** | 3 m | baixo volume; "does psyllium husk help with weight loss" +90%; "why is fiber good for weight loss" +190% (FATO) | alta (sopas; "adicione") | ↑ leve | 40–70 | ↑; cresce via conteúdo mainstream | MÉDIA | GT interna; NPR |
| 18 | **cottage cheese recipes for weight loss / high protein recipes** | 3 m | "cottage cheese diet" consolidada baixa; rising "pumpkin and cottage cheese" +750%; jan/26: protein +25%, weight loss recipes −25% (SINAL) | alta | → | 35–60 | ↑ (janeiro proteico) | MÉDIA | GT interna; Early Stage Growth |
| 19 | **Mediterranean diet** | 2026 | ~1 M/mês, +82% a/a (SINAL, Rising Trends) | **alta** (U.S. News "best diet" sai em janeiro) | ↑ | 45–70 | ↑ forte | MÉDIA | Rising Trends |
| 20 | **cortisol belly** | 3 m | 44,0 (pico 20/09)→17,8→19,0; rising "is cortisol belly a real thing" +60% | média | ↓ | 35–55 | → ; ceticismo cresce | ALTA | GT interna |
| 21 | **cortisol cocktail** | 3 m | 0→0,9→2,1 (pico 18/11); "recipe for weight loss" +300%; top "harmonia cortisol cocktail" (marca) (FATO) | média (estresse de janeiro) | ↑ (ad-driven) | 35–55 | → / ↑ se VSL rodar | MÉDIA | GT interna; News Beep |
| 22 | **berberine patches / GLP-1 patches** | 3 m | "do berberine patches work for weight loss" +300% (FATO); Today.com cobriu patches | média | ↑ | 45–65 | ↑ busca, ↑ reclamação | MÉDIA | GT interna; Today |
| 23 | **black seed oil** | 12 m | 57,4→73,5→58,7→64,1 (patamar alto; 12x gelatin trick); rising de marca "purely nutrient ethiopian..." +26.150% | baixa | → | 45–70 | → ; só sobe se VSL "Resilia" escalar | MÉDIA | GT interna |
| 24 | **clove water** | 12 m | 34,3→28,5→24,2→25,8 (consolidada); rising "can i drink clove water everyday" +190%, "clove water benefits for women" | média (bebida quente) | → | 55–75 | → / ↑ leve (inverno) | MÉDIA | GT interna |
| 25 | **baking soda trick** | 12 m (lote niche) | 19,0→11,4→13,5→23,9 (2ª onda, pico 13/09/2026); rising "baking soda trick for men step by-step" +102.550% (FATO) | média | → platô | **homens** 45–65 (migração) | ↓ no feminino; **o nosso termo precisa de "bedtime"/"ritual"** para não disputar a SERP masculina | ALTA | GT interna |
| 26 | **gelatin trick** | 12 m | 63,5→54,2→17,8→5,1 (−92%); rising "korean gelatin" +810.750% (mutação pele) | pico foi 04/01/2026 | ↓↓ | — | ↓ ; não volta | ALTA | GT interna |
| 27 | **food noise** | 12 m | pico 05/04/2026 (5)→1,0; rising "how to get rid of food noise" +130% | baixa | ↓ | usuárias GLP-1 | → ; vocabulário útil na copy, não termo de aquisição | ALTA | GT interna |
| 28 | **Ozempic face** | 3 m rising | "what does ozempic do to your face" +45.550%; "ozempic droopy face" +16.700% (FATO) | baixa | ↑ rising / ↓ nível | 45–65 | → ; objeção pronta ("não quero o rosto") | MÉDIA | GT interna |
| 29 | **medvi / tirzepatide cost / compounded semaglutide** | 3 m | "medvi weight loss" 70 (top de "weight loss"); "is compounded semaglutide safe" +80% | alta (preço em jan) | ↑ | 40–60 | ↑ ; telehealth domina SERP de janeiro | MÉDIA | GT interna |
| 30 | **celebrity weight loss** (Trisha Yearwood, Valerie Bertinelli, Oprah menopause) | 3 m | "trisha yearwood weight loss" +21.700%; "valerie bertinelli weight loss" pico 15/11/2026; "oprah menopause special" top (FATO) | alta (especiais de TV em janeiro) | ↑ pontual | 50–70 | ↑ pontual; Valerie em alta = bom para a nossa protagonista | MÉDIA | GT interna |

---

## 3. Sazonalidade de janeiro — o que a história diz (FATO) e o que muda (SINAL)

| Evidência | Conteúdo | Rótulo |
|---|---|---|
| Estudo Google Trends 2004–2024 (Cambridge, Proc. Nutrition Society) | "weight loss" e "diet" **reaching their highest peaks each year in January and lowest points in December** | FATO |
| PLoS ONE 2012 (Ayers et al.) | interesse em fitness, dieta, perda de peso e parar de fumar **consistently peaks in January** | FATO |
| Análise estadual 2025 (DeMayo Law) | buscas de weight loss **spiked sharply in January and again in March** | SINAL |
| Google × Naver (Research Square) | sazonalidade de "diet" com pico em abril e vale em outubro (metodologia mais frouxa) | SINAL contrário |
| Early Stage Growth, jan/2026 | categoria "fitness & weight loss" **on a downward trend**; **weight loss recipes −25% YoY, protein +25%** | SINAL |
| Statista, jan/2026 | 31% dos respondentes queriam perder peso em 2026 | FATO |
| Rising Trends, nov/2026 | "weight loss pills" **declining**; "peptides weight loss" +173% | SINAL |
| SmartScout release, out/2026 | creatina **"breaks seasonal pattern"**; "stronger start to the 2027 resolution season" | SINAL (release) |

**INFERÊNCIA:** o pico de janeiro é certo, mas se divide em três buscas distintas: (a) **remédio** (GLP-1 pill, preço, telehealth), (b) **comida proteica/fibra** ("o que comer"), (c) **corpo depois dos 40** (menopausa, metabolismo, HRT). A nossa VSL conversa com (c) e usa (b) como ritual; não disputa (a).

**PREVISÃO (calendário):** 26/12–02/01 começa a subida; 05–12/01 pico de "weight loss"/"diet"; 13–25/01 pico de termos de nicho (menopause belly, after 50) — foi nesse intervalo que Oat/Choco escalaram em 2026 (110k→304k reações entre 05 e 20/01). Confiança MÉDIA.

---

## 4. Cruzamento: termos × nosso mecanismo

| Nosso elemento | Termo(s) que ele responde | Risco na SERP |
|---|---|---|
| "Menopause Acid Belly" (MUS) | #1, #2, #4, #5 | "is cortisol belly real" mostra que "nome de barriga" já gera ceticismo — provar com o copo, não com o nome |
| "Estrogen Blackout" (MUP) | #3 (HRT), #2 | notícias de HRT (black box) ajudam |
| Relógio do ácido (noite) | nenhum termo direto = **oceano azul**; "bedtime" diferencia de "baking soda trick" (#25, masculino) | "baking soda" sozinho cai na SERP de homens e fact-checks |
| Células L / "o GLP-1 do seu corpo" | #7, #13, #14, #15 | termos dominados por marcas (Embody, medvi); usar como vocabulário |
| Nome 2 "peptide ritual" | #10, #11 | retatrutide = risco Lilly; usar "peptide" genérico |
| Valerie Bertinelli | #30 | pico 15/11/2026 confirma reconhecimento |

---

## 5. Lacunas e limitações

1. **Google Trends fechado** desde 19/11: não há leitura de dezembro; a sazonalidade de janeiro é projetada, não medida.
2. **Volumes absolutos** (165K, 174K, 1 M) vêm de ferramentas de terceiros com métodos e janelas diferentes (Rising Trends, SmartScout, peptides.io); não comparar entre si nem com o índice.
3. **Glimpse, Exploding Topics, Semrush, Ahrefs**: nenhuma página aberta; o orçamento de busca acabou antes das queries específicas (Glimpse/Exploding Topics nov/2026, "menopause" all-time high, hibisco).
4. **Year in Search 2026**: não publicado até 04/12; verificar em 09–12/12.
5. **Compressão de escala**: nos lotes ancorados em "weight loss", termos de nicho ficam em 0–4 e muitos marcados "Evidência insuficiente"; por isso usei o lote `niche` para comparar mecanismos.
6. **Pytrends** é amostrado: duas coletas do mesmo termo divergem alguns pontos; tratar q1→q4 como direção, não como medida.
7. **Sem dados de região/estado** (não coletados em 19/11); "Região" na tabela é US agregado.
8. **Orforglipron** (pílula da Lilly): status contraditório nas fontes (aprovada com US$ 149 vs. pendente até fim de 2026) — um lançamento em dez/jan mudaria o cluster GLP-1; não confirmado.

---

## 6. Fontes (acessadas 04/12/2026)

- Série interna: `US_WEIGHT_LOSS_MARKET_INTELLIGENCE/data/GOOGLE_TRENDS.csv` e `GOOGLE_TRENDS_SUMMARY.md` (coleta 19/11/2026, pytrends, geo=US); `tools/trends_collect.py`.
- Cambridge, "Understanding searches for weight loss using Google Trends" (2004–2024) — https://cambridge.org/core/journals/proceedings-of-the-nutrition-society/article/understanding-searches-for-weight-loss-using-google-trends/7A187FAA68C0EC83ECFB1F4076278056
- Ayers et al., PLoS ONE 2012 — https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0048158 · https://pmc.ncbi.nlm.nih.gov/articles/PMC3479111
- Research Square, "Seasonal Trends in Global Dieting Online" — https://www.researchsquare.com/article/rs-25703/v1
- DeMayo Law, weight loss resolutions by state (2025) — https://demayolaw.com/research/weight-loss-resolutions-for-the-new-year/
- Early Stage Growth, "January 2026: early consumer signal" — https://read.earlystagegrowth.com/p/january-2026-early-consumer-signal
- Food Institute (Statista jan/2026) — https://foodinstitute.com/focus/nutrition-new-years-tradition-data-personalization-drive-smarter-choices-in-2026/
- Rising Trends, Top 50 Nutrition Trends (nov/2026) — https://www.risingtrends.co/trends/nutrition-trends-2026 · Cooking & Recipe Trends — https://www.risingtrends.co/trends/cooking-recipes-trends-2026 · Peptide trend — https://www.risingtrends.co/blog/peptides-trend
- peptides.io, Gray-Market Peptide Report 2026 — https://peptides.io/research/gray-market-peptide-report/
- SmartScout (ago/2026) — https://www.smartscout.com/blog/women-are-fueling-creatines-biggest-year-in-three-decades-and-amazons-data-shows-exactly-why · MarketersMedia release (out/2026) — https://news.marketersmedia.com/creatine-demand-breaks-seasonal-pattern-as-women-focused-searches-accelerate/89205259
- Fierce Pharma, Wegovy pill US debut (jan/2026) — https://www.fiercepharma.com/pharma/novos-wegovy-pill-makes-us-debut-starter-dose-launching-149-month-cash-paying-patients · PR Newswire FDA approval 22/12/2025 — https://www.prnewswire.com/news-releases/fda-approves-novo-nordisks-wegovy-pill-the-first-and-only-oral-glp-1-for-weight-loss-in-adults-302648344.html · Telehealth Ally price guide (não verificado) — https://telehealthally.com/guides/glp1-april-2026-price-changes
- Yahoo Health, GLP-1 microdosing — https://health.yahoo.com/your-body/weight-management/article/the-latest-glp-1-trend-big-hopes-for-tiny-doses-232742155.html · PeptideDeck statistics (Evidation/ISPOR 2026) — https://www.peptidedeck.com/blog/glp-1-microdosing-statistics
- Today.com, GLP-1 patches — https://www.today.com/health/diet-fitness/glp-1-patches-rcna232201
- News Beep, cortisol cocktail (~07/11/2026) — https://www.newsbeep.com/us/909085/
- NPR, fibermaxxing 18/05/2026 — https://www.npr.org/2026/05/18/nx-s1-5821598/fibermaxxing-healthy-fiber-foods-diet-benefits
- AP via Yahoo, GLP-1 Friendly labels — https://health.yahoo.com/your-body/weight-management/weight-loss/articles/food-companies-targeting-users-weight-144222027.html
- Future Market Insights, menopause supplements — https://www.futuremarketinsights.com/reports/menopause-supplement-market
- Pinterest Predicts 2027 (08/12/2026) — https://pinboostr.com/pinterest-trends-2027/
