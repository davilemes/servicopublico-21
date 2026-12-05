# Mapa de atores — Atendimento ao Seguro-Desemprego pela URA da CAIXA (0800 726 0207)

**Etapa C, refação.** Este mapa saiu de uma segunda sessão `/grill-me`, com decisões Q1 a Q31. A base de evidência é o `B_relatorio_assistente_v3.md` (16/11/2026). **Data do mapa:** 04/12/2026. **Formato:** tabela RACI (Formato A do tutorial 2.1).

---

## Método e requisitos

### Método

> **Decisão do grill (Q1, Q7).** O pedido inicial citava a Aula02. Esse texto vem do modelo de prompt do tutorial 2.1 ("Siga a metodologia do @<PDF da aula2>"), mas a Aula02 trata de agentes de IA e não ensina a fazer mapa de atores. O método usado aqui é o da **Aula03, slides 29–46**:
>
> - **Passo 0:** propósito.
> - **Passo 1:** listar os atores, do cidadão para fora, em 7 categorias, com vozes críticas.
> - **Passo 2:** matriz de Mendelow.
> - **Passo 3:** incentivos e resistências.
> - **Passo 4:** relações.
> - **Passo 5:** de 5 a 8 atores-chave e hipóteses.
> - Também foram usadas as armadilhas do slide 44.

### Requisitos do tutorial 2.1 e como este mapa os cumpre

| Requisito (tutorial 2.1) | Como é cumprido |
|---|---|
| Serviço público concreto e nomeado: serviço, canal e órgão | Seguro-Desemprego; URA do 0800 726 0207; CAIXA (opera o canal e paga) e MTE (responsável pelo benefício) |
| Formato A (RACI) **ou** B (mermaid + tabela) | **Formato A** como peça central (Q4, Q17): uma RACI por ator e uma RACI atividade × ator. O mermaid entra como complemento, no Passo 4 |
| Mínimo de 7 atores distintos | 23 atores no inventário |
| Tipologia clara: papéis e categorias | 7 categorias do slide 34, mais vozes críticas e adversos |
| Todo ator do mapa aparece no transcript | Todos os 23 atores foram nomeados nas rodadas Q23–Q30 desta sessão. **Isso só vale se o transcript desta sessão substituir o `C_grill_transcript.md` (Q31)** |
| Decisões citadas (rubrica C5) | Cada seção traz as "Decisões do grill (Qn)" |
| Atores invisíveis: quem aprova, audita, fornece e normatiza | Quem aprova está na coluna A; quem audita, no Controle; quem fornece, nos Fornecedores; quem normatiza, no CODEFAT |

### Convenções herdadas da v3

> **Decisão do grill (Q6).** As convenções da v3 foram mantidas para preservar a rastreabilidade.

- **IDs:** `AT-xx`/`PI-xx` remetem aos atores da v3. `L-xx` e `T-xx` remetem às lacunas e tensões da v3 (seção 6.8), onde estão as fontes.
- **Confiança:**
  - **A:** fonte oficial, de controle ou contratual que afirma o ponto.
  - **M:** norma lida só em reprodução, snippet oficial ou inferência curta.
  - **B:** fonte única, imprensa ou hipótese.
- **S-17:** trabalho de mestrado sobre o painel da URA. É a única fonte sobre o miolo da URA e tem teto B.
- **[PROV-R]:** a afirmação depende da Res. CODEFAT 957/2022, lida só em reprodução.
- **[HIPÓTESE], [INFERÊNCIA], [INTERPRETAÇÃO]:** marcam o que não tem fonte direta.
- **"A" imputado (Q16, Q21):** quando a v3 não localizou o aprovador, o "A" é imputado com o rótulo [INFERÊNCIA], a confiança e a lacuna de origem.

---

## Passo 0 — Propósito

> **Decisão do grill (Q3).** O mapa trata do risco de **reorientação estratégica**: a transição do atendimento por voz para canais digitais, vista do lado de **quem depende da voz**. A pergunta orientadora é: *se a voz encolher, quem perde, quem decide e quem compensa?*

> **Decisão do grill (Q8).** A transição é tratada como **cenário de risco**, não como fato. Nenhuma fonte da v3 documenta uma decisão de reduzir a URA. Há quatro sinais:

| # | Sinal | Fonte (v3) | Conf. |
|---|---|---|---|
| S1 | A rubrica própria da URA ("exclusivamente eletrônico", R$ 0,71/ligação) acabou com o C11 em abr/2026. O C07 paga só por parcela (R$ 2,25), e não se sabe para onde foi o custo do atendimento | C11, C07; L-05 | A (contratos) / B (destino do custo) |
| S2 | A página atual do 0207 lista "PIS, Benefícios Sociais, FGTS e Cartão Social", sem nomear o seguro-desemprego | T-14 | A |
| S3 | A notificação "poderá" ser exclusivamente digital, com anuência | Res. 957 | M [PROV-R] |
| S4 | O gov.br do MTE aponta o 158 e os canais digitais, não o 0207 | AF-23 | A |

**Contexto de exposição.** Cerca de 28 milhões de brasileiros não usam internet, dos quais 16 milhões têm 60 anos ou mais (AF-64, A). A dependência específica da URA **não está medida**.

---

## Fronteira e segmentação

> **Decisão do grill (Q9, Q18).** A fronteira é **somente o canal 0207** (URA mais atendimento humano). Os canais alternativos entram apenas como **pontos de saída da jornada**: 158, app/CAIXA Tem, gov.br/CTPS Digital, central 0800 726 2492, agência e lotérica. Ninguém de dentro desses canais é tratado como ator. A decisão sobre o benefício entra como bastidor.

> **Decisão do grill (Q10, Q11, Q19).** Os usuários são segmentados **por barreira ao digital**, não por condição. Pessoas com deficiência **auditiva ou de fala** entram como **contraponto**: a voz as exclui hoje, e a transição pode incluí-las. Pessoas com deficiência **visual ou cognitiva** dependem da voz e entram na barreira sensorial ou cognitiva.

> **Fora do escopo (Q23).** Congresso, Judiciário, PF, advogados, blogs, bases de origem (eSocial, CNIS) e as outras modalidades. O pescador artesanal entra só como nota [HIPÓTESE] em U1 (sem fonte de uso do 0207, L-09).

**Etapas da jornada no 0207** (v3, seção 6.4), usadas nas colunas "Entra" e "Sai":

- E2: descoberta do canal
- E3: ligação
- E4: menu da URA
- E5: autenticação
- E6: autosserviço
- E7: transbordo
- E8: atendimento humano
- E9: resolução ou encaminhamento
- E10: pós-atendimento

Estão no bastidor E1 (gatilho) e E1b (requerimento e decisão).

---

## Passo 1 — Inventário em RACI por ator (modelo do tutorial)

> **Decisão do grill (Q14, Q15, Q23).** São 23 atores, organizados nas 7 categorias do slide 34, mais vozes críticas e adversos. As colunas R, A, C e I descrevem **o que** cada ator faz nesse papel. As colunas "Entra" e "Sai" indicam etapas da jornada ou o canal de saída.

### Usuários diretos (por barreira)

| # | Ator (IDs v3) | Categoria | Responsável (R) | Aprovador (A) | Consultado (C) | Informado (I) | Entra na jornada | Sai da jornada | Conf. |
|---|---|---|---|---|---|---|---|---|---|
| U1 | **Barreira de acesso**: sem internet ou dados; idosos, moradores rurais (AT-06, AT-09). *Nota: pescador artesanal [HIPÓTESE]* | Usuário dependente da voz | Iniciar a ligação; digitar o CPF | — | — | Status da parcela (C11) | E2: descobre o canal por FAQ, boca a boca ou blog | E9: agência ou lotérica (deslocamento) ou desistência [HIPÓTESE] | A (grupo) / B (uso da URA) |
| U2 | **Barreira de habilidade**: baixo letramento, idioma (AT-82, AT-08) | Usuário dependente da voz | Navegar no menu falado | — | — | Status da parcela | E3 | E8 (pede humano) ou intermediário familiar | A (grupo) / B |
| U3 | **Barreira de credencial**: sem conta gov.br ou sem senha do CAIXA Tem (AT-01, AT-42) | Usuário dependente da voz | Consultar sem login digital | — | — | Status da parcela | E3 | E9: agência (troca de telefone e e-mail do CAIXA Tem só presencial, A) | A (regra da agência) / B |
| U4 | **Barreira sensorial ou cognitiva**: deficiência visual, cognitiva ou intelectual (AT-80, AT-81) | Usuário dependente da voz | Navegar no menu por áudio | — | — | Status da parcela | E3 | E8 ou intermediário familiar | B [HIPÓTESE] |
| U5 | **Contraponto: surdos, deficiência auditiva ou de fala** (AT-07) | Usuário excluído da voz | Buscar uma rota alternativa | — | Consultado em D3 (canal acessível) | Central 2492 (escopo do SD não verificado) | E2 | Saída imediata para a central 2492 ou para o digital; equivalência com o 0207 não demonstrada (T-13) | A (central existe) / B |

### Operadores e linha de frente

| # | Ator (IDs v3) | Categoria | R | A | C | I | Entra | Sai | Conf. |
|---|---|---|---|---|---|---|---|---|---|
| O1 | **URA 0207** (AT-28), sistema | Operador automatizado | Autoatendimento 24h: "situação das parcelas e pagamentos" (C11) | — | — | Lotes semanais vindos do motor (via CAIXA) | E3 | E6 (resolve status) ou E7 (transbordo) | A (existência e horário) / B (miolo, S-17) |
| O2 | **Operador N1** (AT-29) | Linha de frente | Triagem com "acesso limitado a sistemas"; orienta a "procurar o MTE" (S-17) | — | Consulta O3 | Roteiros (FP128, FP051) | E8 | E9: encaminha ao 158 ou ao MTE | B |
| O3 | **Analista N2 da CAIXA** (AT-30) | Linha de frente | Trata exceções, dependendo de dado externo (S-17) | — | Consulta a Dataprev (dado) | — | E8 (escalado) | E9 | B |
| O4 | **Terceirizada do atendimento humano, não identificada** (AT-32) | Operador contratado | Presta o atendimento humano (C07 admite subcontratar "atendimento ao público") | — | Consultada em D1 | Metas da CAIXA Telesserviços | E8 | E8 | B |

### Gestores e decisores

| # | Ator (IDs v3) | Categoria | R | A | C | I | Entra | Sai | Conf. |
|---|---|---|---|---|---|---|---|---|---|
| G1 | **CAIXA Telesserviços** (AT-27) | Gestor do canal | Desenhar a árvore da URA, os roteiros e a contratação do humano | **A em D2** [INFERÊNCIA, B; T-14] | — | — | E2 (escopo publicado) | E10 | B |
| G2 | **CAIXA agente pagador** (AT-26) | Gestor e pagador | Pagar (C07, R$ 2,25/parcela); atender os bloqueados (5.3.23.5) | **A em D1** [INFERÊNCIA, B; L-05]; **A em D3** [INFERÊNCIA, M; T-13] | Consultada em D4 e D5 | Lotes do motor | E6 (dado da parcela) | E9: agência ou lotérica | A |
| G3 | **MTE SPT/DGB** (AT-14) | Decisor do benefício | Coordenar habilitação, concessão e pagamento (Decreto 12.764, art. 25) | **A em D4** [INFERÊNCIA, M; PROV-R]; **A em D5** [INFERÊNCIA, M aferição / B recurso; PI-69, L-11]; **A em D6** [INFERÊNCIA, B; L-08] | Consultado em D1 e D2 | — | E1b (bastidor) | E9: recebe o "procure o MTE" (158, SRTE) | A |
| G4 | **CODEFAT/FAT** (AT-16, AT-17) | Normatizador e financiador | Normatizar o programa; prazo-objetivo de 30 dias (Lei 7.998, art. 19, XIV) | — | Consultado em D5 | — | Bastidor | Bastidor | A / M |

### Controle e regulação

| # | Ator (IDs v3) | Categoria | R | A | C | I | Entra | Sai | Conf. |
|---|---|---|---|---|---|---|---|---|---|
| C1 | **TCU** (AT-48) | Controle externo | Auditar o MTE e a Dataprev (Acórdãos 1621/2026, 1114/2025, 135/2024) | — | Consultado em D6 | — | Bastidor | Bastidor | A (sem acórdão sobre a URA nas partes lidas) |
| C2 | **Ouvidorias CAIXA e MTE, e CGU** (AT-46, AT-47, AT-49) | Controle interno e social | Receber reclamações (Lei 13.460; Res. CMN 4.860) | — | — | Informadas em D6 | E10 | E10 | A |
| C3 | **Senacon/Procons e Banco Central** (AT-50, AT-51) | Regulação de SAC | Fiscalizar o SAC **se** o Decreto 13.135 incidir: 80% das chamadas em até 20 s, humano das 8h às 20h todos os dias, no máximo 5 níveis de menu | — | Consultados em D6 | — | E4 (níveis de menu) | E10 | A (texto) / B (incidência pendente, L-08) |
| C4 | **MPF/DPU** (AT-54) | Defesa de direitos coletivos | Ação coletiva possível (precedente: ACP do Auxílio Emergencial, 2020) | — | Consultados em D3 e D6 | — | Bastidor | Bastidor | B (poder latente) |

### Fornecedores

| # | Ator (IDs v3) | Categoria | R | A | C | I | Entra | Sai | Conf. |
|---|---|---|---|---|---|---|---|---|---|
| F1 | **Dataprev + motor** (SD Transacional/BGSD, Análise de Riscos; AT-23, AT-36, AT-37) | Fornecedor de TI | Aferição automática [PROV-R], bloqueios e lotes semanais; CTPS Digital | — | Consultada em D2 (o que a URA consegue informar) | — | E1b (bastidor) | E6 (o dado que chega à URA) | A / M |
| F2 | **Tecnologia de contact center** (telecom, ACD/PABX, SISDE/SIISO; AT-33, AT-34, AT-35) | Fornecedor de TI | Plataforma da URA, fila e transbordo | — | Consultada em D2 | — | E3 | E7 | B (fornecedores não localizados) |

### Intermediários

| # | Ator (IDs v3) | Categoria | R | A | C | I | Entra | Sai | Conf. |
|---|---|---|---|---|---|---|---|---|---|
| I1 | **Intermediário familiar** (AT-10) | Intermediário informal | Ligar ou usar o digital por outra pessoa (18% fizeram serviço gov.br para outra pessoa, A) | — | — | Status da parcela | E3 (liga por U1, U2 ou U4) | E9 | A (dado gov.br) / B (URA) |

### Vozes críticas (slide 35)

| # | Ator (IDs v3) | Categoria | R | A | C | I | Entra | Sai | Conf. |
|---|---|---|---|---|---|---|---|---|---|
| V1 | **Sindicatos**: bancários, telemarketing, centrais (AT-62) | Voz crítica | Representar operadores; greve da CAIXA em set/2026; bancada no CODEFAT | — | — | Informados em D1 | Bastidor | Bastidor | M / B |
| V2 | **Conselhos de usuários e controle social** (Lei 13.460) | Voz crítica | Avaliar o serviço; obter dados por LAI | — | Consultados em D3 | — | E10 | E10 | [HIPÓTESE] |

### Adversos

| # | Ator (IDs v3) | Categoria | R | A | C | I | Entra | Sai | Conf. |
|---|---|---|---|---|---|---|---|---|---|
| X1 | **Engenharia social / falsa central** (AT-58) | Adverso | Spoofing de 0800 da CAIXA com o roteiro "CAIXA Tem bloqueada" | — | — | — | E2 (confusão de canais) | Roubo de conta ou de dados | B (imprensa) |

---

## RACI atividade × ator: as seis decisões da transição

> **Decisão do grill (Q15, Q16, Q21, Q22).** Cada decisão tem exatamente um **A**. Onde a v3 não localizou o aprovador, o A é **imputado** e marcado com *.

**Legenda:**

- **R:** responsável. **A:** aprovador. **C:** consultado. **I:** informado.
- **A\*:** aprovador imputado [INFERÊNCIA]; a confiança e a lacuna estão na última coluna.

| Decisão | CAIXA Telesserviços | CAIXA agente pagador | MTE SPT/DGB | CODEFAT/FAT | Dataprev + motor | Terceirizada | Tecnologia | TCU | Senacon/BC | Ouvidorias/CGU | MPF/DPU | U1–U4 | U5 | Sindicatos | Conselhos | A imputado: base |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **D1** Manter ou financiar o canal de voz | R | **A\*** | C | | | C | | | | | | I | | I | | CAIXA pagador: fim da rubrica URA no C11; C07 só por parcela. **B; L-05**. Alternativa discutida: MTE como contratante (Q22) |
| **D2** Definir o escopo e o conteúdo do 0207 | **A\*** / R | | C | | C | | C | | | | | I | I | | | CAIXA Telesserviços, "dona provável" do canal. **B; T-14** |
| **D3** Oferecer canal alternativo acessível | R | **A\*** | | | | | | | | | C | I | C | | C | CAIXA pagador publica a central 2492 e Libras/ICOM. **M; T-13** |
| **D4** Notificar o cidadão sobre o benefício | | C | **A\*** | | R | | | | | | | I | I | | | Notificação digital com anuência. **M; [PROV-R]** |
| **D5** Decidir o benefício (aferição, bloqueio, recurso) | | I | **A\*** | C | R | | | | | | | I | I | | | Decreto 12.764, art. 25 (aferição, M); recurso sem titular localizado. **B; PI-69, L-07, L-11** |
| **D6** Fiscalizar a qualidade e a acessibilidade do atendimento | | | **A\*** | | | | | C | C | R | C | I | I | | | MTE como gestor do C07; Decreto 13.135 com incidência pendente. **B; L-08** |

**Leitura.**

1. **Todas as seis decisões têm o A imputado.** Nenhum aprovador do canal de voz está documentado na v3. Esse é o achado central para o propósito.
2. **Os usuários são só "I", nunca "C"**, exceto U5 em D3. Quem depende da voz não é consultado em nenhuma decisão sobre ela.
3. **O A está concentrado em CAIXA e MTE.** Os atores externos (TCU, Senacon/BC, MPF/DPU) só aparecem como "C" em D3 e D6.

---

## Passo 2 — Matriz de Mendelow

> **Decisão do grill (Q12, Q20, Q24).** Os eixos foram **redefinidos pelo propósito**:
>
> - **poder:** capacidade de manter, reduzir, substituir ou financiar o canal de voz, ou de impor um canal alternativo acessível;
> - **interesse:** ganho ou perda com a mudança de canal.
>
> A URA (sistema) fica fora da matriz. Todas as posições são [INTERPRETAÇÃO].

| Quadrante | Atores (poder; interesse) |
|---|---|
| **Gerenciar de perto** | G1 CAIXA Telesserviços (A; A): opera o canal e arca com o custo · G2 CAIXA agente pagador (A; A): o C07 não remunera a URA (L-05) · G3 MTE SPT/DGB (A; A): a transição favorece a estratégia gov.br e a CTPS Digital |
| **Manter satisfeito** | C1 TCU (A; B, latente) · G4 CODEFAT/FAT (M–A; B) · C3 Senacon/Procons e BC (M–A, latente; B): incidência do Decreto 13.135 pendente |
| **Manter informado** | U1–U4 (B; A, **perdem**) · U5 surdos (B; A, **ganham**) · I1 intermediário familiar (B; A): vira procurador forçado · O2 operador N1 (B; A): emprego · O4 terceirizada (M; A): volume de contrato · V1 sindicatos (M; A) · V2 conselhos de usuários (B; M) |
| **Monitorar** | F1 Dataprev + motor (M; B): define o que a URA consegue dizer, não o canal · F2 tecnologia de contact center (M; M) · O3 analista N2 (B; M) · C2 ouvidorias/CGU (M; M) · C4 MPF/DPU (M, latente; M) |
| **Adversos** | X1 engenharia social (M; ganha com a confusão de canais durante a transição) |

A terceirizada (M; A) está na fronteira com "gerenciar de perto". Ficou em "manter informado" porque não foi identificada e não tem poder de decisão sobre o canal (Q24).

---

## Passo 3 — Incentivos e resistências

> **Decisão do grill (Q29).** O quadro cobre os atores de "gerenciar de perto" e o TCU. As células são [INTERPRETAÇÃO], com a confiança da base indicada.

| Ator | Ganha hoje (manutenção) | Perderia com a transição (resistência) | Ganharia (alavanca) |
|---|---|---|---|
| **CAIXA Telesserviços** | Canal estável, roteiros conhecidos, URA barata (R$ 0,71/ligação no fim do C11, A) | Volume, estrutura e contratos de contact center; e, se mantiver a voz sem tarifa, custo sem receita [HIPÓTESE] | Menos custo por contato; acessibilidade como padrão (central 2492) |
| **CAIXA agente pagador** | Tarifa de R$ 2,25/parcela independe do canal (A); canal de voz atende os bloqueados (5.3.23.5, A) | Mais procura presencial (agência e lotérica) dos excluídos digitais | Usuários no CAIXA Tem, base para ofertas (cl. 10.3, T-12) [HIPÓTESE] |
| **MTE SPT/DGB** | A CAIXA absorve a primeira onda de dúvidas sem custo explícito para o MTE | Mais 158, SRTE e ouvidoria se a voz cair; risco de Judiciário e de MPF/DPU por exclusão | Notificação digital [PROV-R] e alinhamento com a estratégia gov.br |
| **TCU** | — | — | Pode cobrar economicidade (cortar o canal) **ou** acessibilidade. [INTERPRETAÇÃO]: não há acórdão sobre a URA nas partes lidas |

**Achado.** Os dois atores com caneta sobre o canal (CAIXA e MTE) **ganham com a transição**. Quem perde (U1–U4) tem **poder baixo**.

---

## Passo 4 — Mapa de influência

> **Decisão do grill (Q25).** Um único mapa de influência. Natureza das setas: **[N]** normativa; **[C]** contratual; **[$]** financeira; **[I]** informação; **[S]** saída da jornada. Linha contínua indica confiança A; tracejada, M ou B. Em vermelho, os usuários que dependem da voz; em verde, o contraponto.

```mermaid
flowchart LR
  COD["CODEFAT/FAT"] -.->|"[N] Res. 957"| MTE["MTE SPT/DGB"]
  COD -->|"[$] FAT"| CXP["CAIXA agente pagador"]
  MTE -->|"[C] C07 R$ 2,25/parcela"| CXP
  MTE -->|"[C] D20"| DTP["Dataprev + motor"]
  DTP -->|"[I] lotes semanais"| CXP
  CXP -.->|"governa"| CXT["CAIXA Telesserviços"]
  CXT -.->|"[C] subcontrata"| TERC["Terceirizada (não identificada)"]
  CXT -.->|"[C] plataforma"| TEC["Tecnologia de contact center"]
  CXT -.->|"desenha"| URA["URA 0207"]
  TEC -.-> URA
  URA -.->|"transbordo"| N1["Operador N1"]
  N1 -.->|"escala"| N2["Analista N2"]
  TERC -.-> N1
  U14["U1–U4 dependentes da voz"] -.->|"liga"| URA
  FAM["Intermediário familiar"] -.->|"liga por"| URA
  U14 -.-> FAM
  U5["U5 surdos (contraponto)"] -->|"[S] central 2492"| ALT["Saídas: 158, app/CAIXA Tem, gov.br, 2492, agência"]
  N1 -.->|"[S] procure o MTE"| ALT
  U14 -.->|"[S] deslocamento"| ALT
  TCU["TCU"] -->|"[N] acórdãos"| MTE
  TCU -->|"[N]"| DTP
  SEN["Senacon/Procons e BC"] -.->|"[N] Decreto 13.135 (se incidir)"| CXT
  MPF["MPF/DPU"] -.->|"[N] latente"| MTE
  U14 -->|"reclama"| OUV["Ouvidorias/CGU"]
  OUV -.-> MTE
  SIND["Sindicatos"] -.-> TERC
  CONS["Conselhos de usuários"] -.->|"LAI"| MTE
  X1["Engenharia social"] -.->|"falsa central"| U14
  classDef perde fill:#fde2e1,stroke:#c0392b,color:#000;
  classDef ganha fill:#e1f5e1,stroke:#27ae60,color:#000;
  class U14,FAM perde;
  class U5 ganha;
```

**Leitura.**

1. **As alavancas sobre o canal são contratuais e financeiras**, e todas ficam dentro da dupla MTE–CAIXA. O C11, que remunerava a URA, acabou.
2. **Nenhuma seta sai dos usuários para quem decide**, exceto via ouvidorias. Isso é coerente com a RACI, em que os usuários são só "I".
3. **O único freio externo direto sobre o canal** (Senacon/BC) é tracejado, porque depende da incidência pendente do Decreto 13.135.

---

## Passo 5 — Atores-chave e hipóteses

> **Decisão do grill (Q28).** Sete atores-chave:
>
> 1. **U1–U4 dependentes da voz** (coletivo);
> 2. **U5 surdos** (contraponto);
> 3. **CAIXA Telesserviços**;
> 4. **CAIXA agente pagador**;
> 5. **MTE SPT/DGB**;
> 6. **TCU**;
> 7. **Senacon/Procons e BC**.
>
> Ficaram fora: a Dataprev (influencia o conteúdo, não o canal), o CODEFAT (sem sinal de agir sobre o canal), a terceirizada (não identificada) e o MPF/DPU (poder só latente).

> **Decisão do grill (Q30).** Cinco hipóteses, cada uma com teste. H1 e H2 são o núcleo.

| H | Enunciado | Atores | Evidência (conf.) | Como testar |
|---|---|---|---|---|
| **H1** | **O canal de voz ficou sem responsável explícito.** Com o fim da rubrica URA (C11 → C07, abr/2026), ninguém é remunerado nem cobrado pela continuidade do canal. O A de D1 é imputado | CAIXA pagador, CAIXA Telesserviços, MTE | C11 e C07 (A); destino do custo desconhecido (L-05, B) | LAI sobre o ETP 2/2026 e as quantidades executadas no C11 (L-18) |
| **H2** | **A transição desloca a demanda, não a elimina.** Quem perde a voz vai à agência ou lotérica, ao 158 ou ao intermediário familiar, e o custo muda de mãos | U1–U4, CAIXA pagador, MTE, intermediário familiar | 28 mi de não usuários (A); senha do CAIXA Tem só em agência (A); 18% usam gov.br por outra pessoa (A); deslocamento [HIPÓTESE] | LAI sobre volumes de agência e do 158 antes e depois de abr/2026 |
| **H3** | **A transição é assimétrica em equidade e ninguém mede os dois lados.** Exclui U1–U4 e pode incluir U5, mas nenhum ator tem mandato de demonstrar equivalência entre os canais | U1–U5, CAIXA Telesserviços | Central 2492 publicada (A); equivalência com o 0207 não demonstrada (T-13) | Chamada de teste com TTY; LAI sobre a cobertura do SD na 2492 (L-23) |
| **H4** | **O único freio externo depende de uma lacuna.** Se o Decreto 13.135 incidir, a voz humana ganha piso (8h–20h, sete dias) e o incentivo da CAIXA a reduzir o canal se inverte | Senacon/BC, CAIXA | Texto do decreto (A); incidência pendente (L-08) | Nota do MJSP ou da Senacon; critérios do BC (art. 1º, parágrafo único) |
| **H5** | **A transição amplia a janela de engenharia social.** A confusão de canais (o gov.br aponta o 158, a página do 0207 não nomeia o SD, blogs dizem que o 0207 foi substituído) expõe quem depende da voz à falsa central | U1–U4, engenharia social, CAIXA, MTE | Páginas oficiais (A); spoofing só na imprensa (B) | Alertas oficiais da CAIXA, da Anatel e da PF; amostra de reclamações |

---

## Datação e gatilhos de releitura

> **Decisão do grill (Q27).** O mapa é datado de **04/12/2026**. Deve ser relido quando ocorrer qualquer um destes gatilhos:

1. Resposta da LAI sobre o **ETP 2/2026**, que diz quem paga a URA (L-05). Afeta D1 e H1.
2. **Ligação de teste** ao 0207, que revela o menu e a autenticação (L-01). Afeta U2, U4 e H3.
3. Definição da **incidência do Decreto 13.135** sobre o 0207 (L-08). Afeta C3, D6 e H4.
4. Mudança no **escopo publicado** do 0207 (T-14). Afeta D2 e o sinal S2.
5. Identificação da **contratada do atendimento humano** ou demonstração de vínculo da Speedmais com o 0207 (L-03). Afeta O4 e a matriz.

## Armadilhas do slide 44

| Armadilha | Como foi evitada |
|---|---|
| Esquecer o cidadão | Usuários segmentados por barreira, e os dependentes da voz como ator-chave |
| Ignorar intermediários | Intermediário familiar (I1), "procurador forçado" na transição |
| Descartar o controle | TCU e Senacon/BC como atores-chave; MPF/DPU latentes |
| Confundir com organograma | CAIXA desdobrada em pagador e telesserviços; "A" imputado explícito onde a hierarquia não responde |
| Mapa fixo | Datado, com cinco gatilhos de releitura |
| Excluir vozes críticas | Sindicatos, conselhos de usuários e o contraponto U5 |
