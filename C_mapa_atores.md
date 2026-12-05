# Mapa de atores — Atendimento ao Seguro-Desemprego pela URA da CAIXA (0800 726 0207)

**Produto da etapa C** (destilação interativa via `/grill-me`), construído sobre a base de evidência `B_relatorio_assistente_v3.md` (16/11/2026).
**Método:** Mapeamento de Atores em Diagnóstico de Serviço Público, Aula 03, slides 29–46 (Passos 0 a 5 e "Armadilhas comuns").
**Data:** 04/12/2026.

---

## Como ler este documento

- **Rastreabilidade.** Cada ator consolidado lista os IDs de origem da v3 (`AT-xx`, `PI-xx`). Afirmações factuais remetem às afirmações (`AF-xx`), lacunas (`L-xx`) e tensões (`T-xx`) da v3, onde estão fonte, nível de leitura e data. Este documento **não repete** a evidência; ele toma decisões sobre ela.
- **Confiança (A/M/B).** Herdada da v3 e simplificada:
  - **A** — fonte oficial, de controle ou contratual, lida integralmente ou no trecho pertinente, que afirma o ponto;
  - **M** — norma lida só em reprodução não oficial, snippet oficial, leitura antiga não reaberta ou inferência curta a partir de fonte A;
  - **B** — fonte única não oficial, imprensa isolada, inferência longa ou hipótese.
- **"Segundo S-17".** S-17 é um trabalho final de disciplina de mestrado que analisou o painel corporativo da URA (01/10–29/12/2025). É a **única** fonte sobre o miolo da URA (menu, N1/N2, códigos de bloqueio, volumes, recontato). Tudo que vem dela tem teto **B**.
- **Marcadores.** [HIPÓTESE] = plausível, sem fonte; [INTERPRETAÇÃO] = juízo analítico deste mapa; [PROV-R] = conclusão apoiada em norma lida só em reprodução não oficial (Res. CODEFAT 957/2022).

---

## Passo 0 — Propósito

> **Problema que o mapa endereça:** a **demanda falha** no atendimento do Seguro-Desemprego pelo 0207, isto é, ligações que não resolvem a necessidade do cidadão e geram **recontato** (nova ligação, ligação para outro canal, deslocamento presencial, reclamação ou ação judicial).

**Por que este propósito.** É o exemplo literal do slide 33 ("recontato em call center") e é o único problema do serviço com algum número:

| Indicador | Valor | Fonte | Conf. |
|---|---|---|---|
| Chamadas na URA (01/10–29/12/2025) | 670.685; pico de 46.826 em 15/10/2025 | Segundo S-17 (AF-32) | B |
| Chamadas repetidas pelo mesmo CPF no mesmo dia | 81.244 (12,11%) | Segundo S-17 (AF-32) | B |
| "FCR proxy" | 87,89% | Segundo S-17 (AF-37) | B |
| Encaminhamento padrão em bloqueio pedido pelo MTE (B6) | "procure o MTE"; o MTE devolve à CAIXA | Segundo S-17 (AF-35, AF-38) | B |

O recontato de 12,11% é **piso**: só conta repetição no mesmo dia, pelo mesmo CPF, no mesmo canal. Não capta a ida ao 158, ao posto do MTE, à Ouvidoria ou ao Judiciário.

**Causa-raiz de trabalho (a testar).** A **fronteira decisória**: a CAIXA **informa e paga**, mas não **decide** o direito; o MTE decide (com aferição automática pelo sistema operado pela Dataprev [PROV-R]) mas não está no canal; e quem julga o recurso não foi localizado (PI-69). O cidadão liga para quem pode dizer **o que** aconteceu, mas não **por que** nem **como resolver**. A transição digital e a acessibilidade entram como **fatores agravantes** (Passo 3), não como propósito.

**Fronteira do serviço.** Jornada do **trabalhador formal**, da descoberta do canal até o pós-atendimento (etapas 2 a 10 da jornada da v3, seção 6.4). A decisão sobre o benefício (etapa 1b: aferição, bloqueio, recurso) entra como **bastidor**, porque é onde nasce a demanda que chega à URA.

**Nota de escopo — outras modalidades.** Doméstico, resgatado, pescador artesanal e Bolsa Qualificação são pagos pela CAIXA pelo Contrato 07/2026 (A), mas **nenhuma fonte** demonstra uso do 0207 por eles (matriz modalidade × canal da v3). O pescador ainda tem cadeia própria (INSS no legado até 31/10/2025, MPA, RGP, CadÚnico, biometria) e norma não lida (Res. 1.027/2025, L-09). Esses atores estão no Apêndice A.

---

## Passo 1 — Inventário de atores

Partindo do cidadão e expandindo em círculos, nas sete categorias do slide 34, mais vozes críticas (slide 35) e atores adversos. Os cerca de 90 atores da v3 foram consolidados em **37**. Só se separou um subgrupo quando o **incentivo em relação ao recontato** é diferente.

### 1. Usuários diretos

> **Decisão do grill (Q17, Q18):** o trabalhador formal é ator-chave, e os vulneráveis ficam em **três subgrupos separados** (U2, U3, U4), e não num bloco único "vulneráveis", porque a barreira de cada um é diferente: canal inexistente, navegação e contestação.

| # | Ator | IDs v3 | Papel na jornada | O que ganha/perde com o recontato | Conf. |
|---|---|---|---|---|---|
| U1 | **Trabalhador formal** requerente/beneficiário | AT-01 | Requer no gov.br/CTPS Digital; liga para o 0207 para saber da parcela; é mandado ao MTE quando há bloqueio; religa, vai ao 158, ao posto ou ao Judiciário | Perde tempo, renda (benefício é de subsistência) e confiança; o recontato é custo **dele** | A (existência e papel); B (uso da URA, segundo S-17) |
| U2 | **Pessoa surda, com deficiência auditiva ou de fala** | AT-07 (+ canal AT-77) | A URA é menu falado. A CAIXA publica a central 0800 726 2492 e Libras/ICOM para SAC e rede física, **sem menção ao 0207** | Sem rota equivalente demonstrada, o "recontato" vira deslocamento físico ou dependência de terceiro (T-13, L-23) | A (central existe); B (equivalência) |
| U3 | **Pessoas dependentes da voz ou com barreira de navegação** — idosos e excluídos digitais, baixo letramento, deficiência visual ou cognitiva, barreira de idioma, moradores rurais | AT-06, AT-08, AT-09, AT-80, AT-81, AT-82 | Para quem não usa o app, a URA pode ser o único canal remoto; menus DTMF e mensagens genéricas pesam mais | Maior probabilidade de recontato e de depender de intermediário [HIPÓTESE]. Contexto: ~28 mi de não usuários de internet; 83% dos usuários rurais só pelo celular (AF-64) | A (grupos existem); B (dependência da URA não medida) |
| U4 | **Vítima de uso indevido do CPF** | AT-63 | Pode descobrir a fraude ao consultar e encontrar bloqueio ou benefício já pago | O canal informa a situação, mas não abre contestação [INFERÊNCIA] | B |

### 2. Operadores e linha de frente

> **Decisão do grill (Q19, Q20, Q21):** a URA é nó do diagrama, fora da matriz; N1 e N2 são atores separados por terem incentivos diferentes; 158, SRTE/SINE e back-office do MTE sobem para **interesse alto** por serem o destino do "procure o MTE"; os outros canais da CAIXA formam uma única rota de transbordo.

| # | Ator | IDs v3 | Papel na jornada | Relação com o recontato | Conf. |
|---|---|---|---|---|---|
| O1 | **URA do 0800 726 0207** (sistema) | AT-28 | Autoatendimento eletrônico 24h. O Contrato 11/2021 descrevia uma URA do SD "exclusivamente eletrônica" que informava "situação das parcelas e pagamentos" (AF-106). A página atual do 0207 lista "PIS, Benefícios Sociais, FGTS e Cartão Social", **sem nomear o SD** (T-14) | É onde o recontato é **medido**. Menu, autenticação e mensagens **não documentados** (L-01) | A (existência, horário); M (função pelo C11, vínculo com o 0207 inferido); B (miolo) |
| O2 | **Operador N1** | AT-29 | Triagem com "acesso limitado a sistemas"; orienta "procurar o MTE" | Não tem dado nem autoridade para resolver bloqueio; seu roteiro **produz** o encaminhamento | B (segundo S-17) |
| O3 | **Analista N2 da CAIXA** | AT-30 | Exceções; "dependente de informações externas" | Gargalo para casos que precisam de dado do MTE | B (segundo S-17) |
| O4 | **Supervisão, monitoria, treinamento e WFM** | AT-31 | Define metas, escalas, roteiros e qualidade | Se a meta for tempo médio de atendimento, pode favorecer ligações curtas com encaminhamento [HIPÓTESE] | B |
| O5 | **Central 158 do MTE** e seu Setor de Suporte | AT-21, AT-92 | Orientação, reclamação e agendamento presencial; não protocola requerimento nem recurso | **Destino** do "procure o MTE". Recebe a demanda falha da URA da CAIXA e, segundo S-17, devolve à CAIXA | A (função); M (identidade 158 × Setor de Suporte) |
| O6 | **SRTE, unidades regionais e SINE** | AT-19, AT-20, AT-70 | Recepcionam e analisam recursos contra indeferimento (Regimento SRTE); recurso presencial no SINE | Absorvem fisicamente o recontato que vira deslocamento | A (análise de recurso); M (SINE) |
| O7 | **Técnico de back-office do MTE** | AT-18 | Trata o bloqueio B6 e contestações | É quem resolve de fato o que a URA só informa; sua fila determina quantas vezes o cidadão liga | B (segundo S-17) |
| O8 | **Outros canais CAIXA**: SAC 0800 726 0101, app/CAIXA Tem, rede física (agências, lotéricas), central 0800 726 2492 | AT-42, AT-44, AT-45, AT-77 | Pagamento, consulta, reclamação; troca de telefone do CAIXA Tem só na agência | Rotas paralelas para onde o recontato transborda | A |

### 3. Gestores e decisores

> **Decisão do grill (Q22 a Q25):** a CAIXA foi **desdobrada em dois atores** (pagador × telesserviços), porque um responde pelo pagamento e o outro pelo canal; o MTE gestor é um bloco único; o FAT foi fundido ao CODEFAT; o julgamento do recurso ficou como **papel sem titular (PI-69)**, sem atribuição provisória às SRTE, porque "analisar" não é "decidir".

| # | Ator | IDs v3 | Papel | Conf. |
|---|---|---|---|---|
| G1 | **CAIXA — agente pagador** (Superintendência Nacional de Benefícios Sociais) | AT-26 | Paga as modalidades do C07; recebe lotes da Dataprev; **atende os bloqueados** por obrigação contratual (C07, 5.3.23.5); tem o **único poder contratual de bloqueio individual por indício**, reversível pelo MTE; **não decide** o direito. Remunerada a R$ 2,25 por parcela; o C07 a autoriza a usar dados dos beneficiários para ofertas (cl. 10.3, T-12) | A |
| G2 | **CAIXA — unidades de telesserviços** (Centralizadora Nacional de Atendimento em Telesserviços, CERATs) | AT-27 | Dona **provável** da operação do 0207: árvore da URA, roteiros, contratação do atendimento humano | B (nenhuma fonte primária nomeia a unidade) |
| G3 | **MTE — SPT/DGB** e unidades de apoio (signatários dos contratos, DTI) | AT-14, AT-15, AT-68 | Coordena habilitação, concessão e pagamento (Decreto 12.764/2025, art. 25, II); gere os contratos C07 (CAIXA) e D20 (Dataprev); pede bloqueios e desbloqueios; é área gestora do sistema e da Análise de Riscos | A |
| G4 | **CODEFAT e FAT** (Secretaria-Executiva no DGF/SPT) | AT-16, AT-17 | Titular normativo: "gerir o FAT e deliberar"; fixa prazos de processamento (objetivo de 30 dias, Lei 7.998, art. 19, XIV); edita a Res. 957 (recurso, notificação, aferição automática [PROV-R]) | A (lei); M (resolução) |
| PI-69 | **Julgar o recurso** — papel institucional **sem titular localizado** | PI-69 | A Res. 957 [PROV-R] atribui a uma unidade extinta; as regionais "analisam", mas quem **assina** não foi localizado (L-07). **Fora da matriz** | — |

### 4. Órgãos de controle e regulação

> **Decisão do grill (Q26 a Q29):** o TCU é **ator-chave** apesar de não tratar da URA (base da H5); ouvidorias, CGU e BC/CMN foram **agrupados** porque a incidência do novo SAC sobre o 0207 está pendente; o controle latente entra como bloco, para não cair na armadilha de descartar os órgãos de controle.

| # | Ator | IDs v3 | Papel | Conf. |
|---|---|---|---|---|
| C1 | **TCU** | AT-48 | Acórdãos 1621/2026, 1114/2025, 135/2024: fraudes em contratos de trabalho, duplicidade Empregador Web × eSocial associada a bloqueios e recursos, base de conhecimento de atendentes do SINE, governança do contrato Dataprev. Nas partes lidas, **não trata da URA CAIXA** | A (notícia e trechos); inteiro teor bloqueado (L-12) |
| C2 | **Ouvidorias e regulação do SAC**: Ouvidoria CAIXA, Ouvidoria MTE/Fala.BR, CGU (SISOUV), Banco Central/CMN | AT-46, AT-47, AT-49, AT-50 | Recebem a reclamação que é o estágio final do recontato. Ouvidoria CAIXA é "última instância interna" (Res. CMN 4.860); Ouvidoria MTE segue a Lei 13.460 (SD como 3º assunto, snippet); o BC "não interfere no caso individual". Regime de uma demanda mista (benefício × conta) é **hipótese de enquadramento** (D-10) | A (existência); M (enquadramento) |
| C3 | **Polícia Federal** | AT-56 | Repressão a fraudes (Farra Brasil 14, contas CAIXA Tem); recebe comunicação de indícios da CAIXA (C07) | A |
| C4 | **Controle latente**: Senacon/Procons, ANPD, Anatel, MPF/MPT/DPU | AT-51 a AT-54 | Poder coercitivo **latente**; nenhuma ação sobre este serviço localizada. Senacon depende da incidência do Decreto 13.135 (novo SAC), que está **pendente** (L-08) | B |

### 5. Fornecedores

> **Decisão do grill (Q30 a Q32):** a Dataprev entra junto com o motor que opera, como ator-chave; a terceirizada entra **sem nome e com interesse incerto**, e a Speedmais fica fora por falta de vínculo demonstrado com o 0207.

| # | Ator | IDs v3 | Papel | Conf. |
|---|---|---|---|---|
| F1 | **Dataprev** e o **motor de decisão** que opera: SD Transacional/BGSD (aferição automática [PROV-R], emissão de parcelas e lotes) e Análise de Riscos SD (indícios e bloqueio integrado) | AT-23, AT-36, AT-37 | Executora contratada (D20). Nas normas examinadas, **sem atribuição específica**. Efeito decisório **mediado por sistema** [INTERPRETAÇÃO]. Quem autoriza cada bloqueio: **não localizado** (L-11) | A (contrato); M (aferição); B (autorização) |
| F2 | **Terceirizada do atendimento humano do 0207** — **não identificada** | AT-32 | O C07 admite subcontratar "atendimento ao público". Histórico na imprensa: Indra (2014), BS Tecnologia (2019–2021). A Speedmais (contrato CAIXA de 20/10/2026) **não** tem vínculo demonstrado com o 0207 | B (L-03) |
| F3 | **Tecnologia de contact center**: telecom, plataforma de URA, ACD/PABX, gravação, WFM, sistemas de consulta SISDE/SIISO | AT-33, AT-34, AT-35 | Fornecedores **não localizados** (L-04). A integração em tempo real com o MTE (API SIISO → SISDE) é **alegação de S-17 não corroborada**; os contratos só documentam lotes e arquivos | B |
| F4 | **Bases de dados de origem**: Serpro (eSocial), CNIS, Receita Federal (CPF) | AT-24, AT-25, AT-39, AT-40 | Alimentam a aferição. TCU: eSocial com "baixo nível de auditabilidade" | A |

### 6. Intermediários

> **Decisão do grill (Q33):** advogados e despachantes são listados aqui, mas classificados no **bloco dos adversos** na matriz, porque se beneficiam da complexidade (slide 37).

| # | Ator | IDs v3 | Papel | Conf. |
|---|---|---|---|---|
| I1 | **Intermediário familiar ou informal** | AT-10 | 18% fizeram serviço gov.br para outra pessoa; ligar para a URA por alguém é [HIPÓTESE]; às vezes vetor de fraude | M |
| I2 | **Empregador, RH e contador** | AT-11 | Comunica a dispensa no Empregador Web e no eSocial; a duplicidade entre os dois é associada pelo TCU a bloqueios e recursos. **Origem a montante** de parte da demanda falha | A |
| I3 | **Advogados e despachantes** | AT-64 | Judicialização do bloqueio B5 e de indeferimentos [HIPÓTESE, sem fonte]. Pelo slide 37, beneficiam-se da complexidade | B |
| I4 | **Sites de terceiros e blogs** | AT-61 | Informação divergente ("0800 substituído pelo 158"), contradita pela página da CAIXA (T-10) | M |

### 7. Normatizadores e Judiciário

| # | Ator | IDs v3 | Papel | Conf. |
|---|---|---|---|---|
| N1 | **Congresso Nacional** | AT-13 | Lei 7.998; Lei 15.399/2026; PDL 569/2026 | A |
| N2 | **Poder Judiciário** | AT-55 | Decide caso a caso; bloqueio B5 (segundo S-17); reemissão por decisão judicial [PROV-R]. Saída final do recontato não resolvido | M |

*(O CODEFAT, normatizador principal, está em G4 por ser também gestor do FAT. O BC/CMN, normatizador do SAC e da ouvidoria bancária, está em C2.)*

### 8. Vozes críticas (slide 35)

> **Decisão do grill (Q9, Q35 a Q37):** vozes críticas viram **categoria própria**, com [HIPÓTESE] onde falta evidência e sem pesquisa nova.

A v3 quase não as mapeou. Entram aqui para evitar o "espelho da gestão". Onde não há evidência de atuação sobre **este** serviço, a marca é [HIPÓTESE]; nenhuma pesquisa nova foi feita.

| # | Ator | IDs v3 | Por que importa para o recontato | Conf. |
|---|---|---|---|---|
| V1 | **Sindicatos**: bancários da CAIXA, trabalhadores de telemarketing, centrais de trabalhadores | AT-62 | Telemarketing absorve o desgaste de ligações repetidas; bancários fizeram greve em set/2026; centrais representam o beneficiário no CODEFAT (tripartite) [INFERÊNCIA] | M (existência); B (pauta sobre a URA) |
| V2 | **Plataformas de reclamação** (Reclame Aqui, consumidor.gov.br) | AT-65 | Registro público do recontato que virou queixa; na amostra da v3, as reclamações recaem sobre o MTE e ex-empregadores | B (amostra não sistemática) |
| V3 | **Controle social e jornalismo de dados** (Transparência Brasil, Fiquem Sabendo, Agência Pública) e **conselhos de usuários** da Lei 13.460 | — (novo) | Poderiam obter via LAI os dados que faltam (L-02, L-18) e dar voz a quem não liga | [HIPÓTESE] |
| V4 | **Academia** — autoria de S-17 | — (novo; S-17) | Única análise do miolo da URA; ao mesmo tempo voz crítica e fonte única | B |

### 9. Atores adversos

> **Decisão do grill (Q38):** três adversos em bloco de "sinal invertido", fora dos quadrantes, mantendo a separação entre evidência da PF/TCU e relato da imprensa.

Têm poder operacional para desviar o fluxo; o "interesse" tem sinal invertido.

| # | Ator | IDs v3 | Relação com o recontato | Conf. |
|---|---|---|---|---|
| X1 | **Engenharia social** (falsa central, spoofing de 0800 da CAIXA, phishing) | AT-58 | Um cidadão que liga muitas vezes sem resposta é alvo de quem "resolve" por telefone [HIPÓTESE]. Spoofing só na imprensa; nenhum caso ligado ao 0207 | B |
| X2 | **Fraude de habilitação** (empresas de fachada, vínculos fictícios) | AT-59 | Motiva a Análise de Riscos e os bloqueios, que geram demanda legítima na URA | A (TCU) |
| X3 | **Cooptação interna e tomada de conta** (empregados da CAIXA e de lotéricas, agentes do SINE) | AT-60, AT-84, AT-85 | Atinge contas CAIXA Tem; SD "também" atingido, sem proporção. Sem relação demonstrada com o 0207 | A (PF); B (RedeX) |

---

## Passo 2 — Classificação (Matriz de Mendelow)

### Eixos redefinidos para o propósito

> **Decisão do grill (Q8):** os eixos de Mendelow foram **redefinidos** em função do propósito do Passo 0 (Q2), o que muda quadrantes em relação à v3 (coluna Δ v3).

- **Poder** = capacidade de **bloquear ou viabilizar** a mudança que reduziria o recontato (normativo, contratual, operacional ou veto).
- **Interesse** = quanto o ator **ganha ou perde** com a resolução no primeiro contato (ou, inversamente, com o recontato).

Na v3, o interesse era "no atendimento pela URA". A mudança desloca atores; a coluna **Δ v3** explica cada caso. Sistemas (O1, F3 e o motor de F1) **não** entram na matriz: o interesse deles é atribuído a quem os opera. PI-69 fica fora por não ter titular.

> **Natureza.** Juízo de modelagem, não medição. Nenhuma fonte mede poder ou interesse. Toda posição é [INTERPRETAÇÃO], com a confiança da evidência que a sustenta.

```mermaid
quadrantChart
    title Poder para mudar x Interesse na resolucao no 1o contato
    x-axis Baixo interesse --> Alto interesse
    y-axis Baixo poder --> Alto poder
    quadrant-1 Gerenciar de perto
    quadrant-2 Manter satisfeito
    quadrant-3 Monitorar
    quadrant-4 Manter informado
    MTE SPT-DGB: [0.80, 0.88]
    CAIXA pagador: [0.72, 0.82]
    CAIXA Telesservicos: [0.82, 0.66]
    Dataprev: [0.25, 0.80]
    CODEFAT: [0.22, 0.90]
    TCU: [0.30, 0.74]
    Judiciario: [0.15, 0.70]
    Congresso: [0.08, 0.93]
    Trabalhador formal: [0.95, 0.15]
    Surdos e dependentes da voz: [0.90, 0.07]
    Operador N1: [0.70, 0.18]
    Supervisao WFM: [0.58, 0.42]
    Central 158: [0.78, 0.30]
    SRTE e SINE: [0.72, 0.38]
    Ouvidorias e BC: [0.62, 0.46]
    Sindicatos: [0.56, 0.34]
    Terceirizada: [0.40, 0.40]
    Empregador: [0.20, 0.36]
    Fornecedores TI: [0.12, 0.33]
    Controle latente: [0.18, 0.45]
```

*(Posições aproximadas para leitura visual; a tabela abaixo é a referência.)*

| Quadrante | Ator (poder; interesse) | Justificativa | Δ v3 |
|---|---|---|---|
| **Gerenciar de perto** | **G3 MTE SPT/DGB** (A; A) | Coordena a concessão, pede os bloqueios, gere os dois contratos e define que dado chega à CAIXA. O "procure o MTE" volta para ele via 158, SRTE e Ouvidoria (SD é o 3º assunto do Fala.BR, snippet) | Interesse M → **A**: na v3 a URA "não era canal dele"; pelo novo eixo, o recontato é demanda dele |
| | **G1 CAIXA agente pagador** (A; A) | Obrigada a atender bloqueados; único poder de bloqueio por indício; dona do canal. Se o custo da URA não é mais remunerado (rubrica ausente do C07), cada recontato é custo sem receita [HIPÓTESE, T-02]; risco reputacional | = |
| | **G2 CAIXA Telesserviços** (M–A; A) | Controla árvore da URA, roteiros, metas e contratação do humano — alavancas diretas do recontato [INFERÊNCIA, conf. B] | Poder M → **M–A**: o novo eixo valoriza poder sobre o desenho do canal |
| **Manter satisfeito** | **F1 Dataprev** (A; B) | Sem alteração no motor e nos arquivos de lote, a URA não consegue explicar motivo de bloqueio. Remunerada por contrato e SLA, não por resolução | = |
| | **G4 CODEFAT** (A; B) | Pode normatizar o que deve ser informado ao cidadão, prazos e notificação; não acompanha o canal | = |
| | **C1 TCU** (A; B, latente M) | Na rotina, não olha a URA; mas já auditou base de conhecimento de atendentes do SINE e bloqueios associados a duplicidade de dados. Pode "redesenhar da noite pro dia" (slide 37) | = |
| | **N1 Congresso**, **N2 Judiciário** (A; B) | Condicionam o resultado sem acompanhar o canal; o Judiciário é a saída final do recontato | = |
| **Manter informado** | **U1 Trabalhador formal** (B; A) | Maior público documentado; absorve o custo do recontato | = |
| | **U2 Surdos; U3 dependentes da voz; U4 vítima de CPF** (B; A) | Recontato mais provável e mais caro [HIPÓTESE] | Interesse M → A para U3 e U4 |
| | **O2 Operador N1; O3 Analista N2** (B; A/M) | Sofrem a repetição; não têm autonomia | = |
| | **O4 Supervisão/WFM** (M; M) | Depende da métrica usada [HIPÓTESE] | = |
| | **O5 Central 158; O6 SRTE e SINE; O7 back-office MTE** (B–M; A) | Recebem a demanda encaminhada pela CAIXA | Interesse B → **A**: são o destino do encaminhamento |
| | **C2 Ouvidorias, CGU e BC** (M; M) | Recebem o recontato que vira reclamação; BC tem poder normativo sobre o SAC, incidência no 0207 pendente | = |
| | **V1 Sindicatos** (M; M) | Poder de greve; desgaste dos operadores | Interesse B → M |
| | **V2–V4 vozes críticas** (B; M) | [HIPÓTESE] | Novos |
| | **I1 Intermediário familiar** (B; M) | Absorve parte do recontato no lugar do cidadão | = |
| **Monitorar** | **F2 Terceirizada** (M; incerto) | Se paga por ligação ou posição, o recontato pode ser receita, e o interesse se inverte [HIPÓTESE] | Interesse M → **incerto** |
| | **I2 Empregador** (M; B) | Origem a montante de bloqueios; não sente o recontato | = |
| | **F3 Fornecedores de TI; F4 bases de dados** (M; B) | Condicionam a viabilidade técnica | = |
| | **C4 Controle latente** (M latente; B) | Nenhuma ação localizada | = |
| | **I4 Blogs** (B; B) | Ruído informacional | = |
| **Adversos** (sinal invertido) | **X1 Engenharia social** (M; interesse no recontato [HIPÓTESE]); **I3 Advogados e despachantes** (B; interesse na complexidade [HIPÓTESE]); **X2, X3** (M; B) | Ganham com a não resolução ou com o canal confuso | I3 passou de "monitorar" para cá, seguindo o slide 37 |

---

## Passo 3 — Incentivos e resistências

Aplicado ao quadrante "gerenciar de perto" e aos atores-chave do Passo 5. Conf. = confiança da evidência por trás da célula.

| Ator | Ganha hoje com o serviço como está (manutenção) | Perderia com a mudança (resistência) | Ganharia com a mudança (alavanca) | Conf. |
|---|---|---|---|---|
| **U1 Trabalhador formal** | Nada; no máximo, a URA confirma a parcela 24h por telefone, sem internet | Nada, salvo se a mudança retirar o canal de voz (transição digital) e excluir U2/U3 | Saber **motivo e próximo passo** na primeira ligação; menos deslocamentos | A (interesse); B (dados da URA) |
| **G1 CAIXA agente pagador** | Separação clara de responsabilidade: "não decidimos, só pagamos" reduz risco jurídico; tarifa por parcela independe da qualidade do atendimento; base de beneficiários utilizável para ofertas (cl. 10.3) | Receber dado de motivo pode trazer **responsabilidade** por explicar decisão alheia; custo de integração | Menos ligações e reclamações sem receita (se T-02 se confirmar); reputação; cumprimento da obrigação de atender bloqueados com resolução real | A (contrato); B (custo, T-02) [INTERPRETAÇÃO] |
| **G2 CAIXA Telesserviços** | Árvore e roteiros estáveis; métricas de volume e tempo atendidas | Redesenho da URA e retreinamento; se a meta for tempo médio, ligações resolutivas podem ser mais longas | Queda do volume total pelo fim do recontato; FCR como métrica | B [INTERPRETAÇÃO] |
| **G3 MTE SPT/DGB** | A CAIXA absorve a primeira onda de perguntas; o motor automático escala sem servidores | Expor motivos de bloqueio da Análise de Riscos pode **revelar critérios antifraude**; exigiria alterar o D20 e o C07 | Menos demanda no 158, nas SRTE, na Ouvidoria e no Judiciário; resposta ao TCU sobre base de conhecimento | A (papel); M (risco antifraude, T-03) [INTERPRETAÇÃO] |
| **F1 Dataprev** | Contrato e SLA definidos por processamento e lote; nenhuma meta de resolução | Pouca: a mudança tende a gerar demanda contratual nova | Nova entrega (motivo estruturado, API) remunerada [HIPÓTESE] — o slide 45 alerta que fornecedores lucram com complexidade | A (contrato); B (incentivo) |
| **G4 CODEFAT** | Norma estável; foco na sustentabilidade do FAT | Custo de normatizar transparência de motivo; tensão com antifraude | Cumprimento do objetivo legal de 30 dias; menos reemissões e decisões judiciais | A (lei); M (resolução) [INTERPRETAÇÃO] |
| **C1 TCU** | — (não é parte interessada na rotina) | — | Explicabilidade da decisão automatizada e trilha de auditoria dos bloqueios convergem com achados anteriores (eSocial pouco auditável; bloqueios por duplicidade) | A (acórdãos, partes lidas); B (inferência) |

**Fatores agravantes (vindos das opções descartadas no Passo 0):**
- **Transição digital** — o MTE divulga o 158 e o app; a página do 0207 não nomeia o SD; a notificação "poderá" ser só digital [PROV-R]. Empurra a demanda para canais que nem todos usam (T-04).
- **Acessibilidade** — sem rota equivalente demonstrada para U2 (T-13).
- **Antifraude** — cautelares sem manifestação prévia [PROV-R] protegem o FAT e geram demanda que a URA não explica (T-03).

---

## Passo 4 — Relações

### 4.1 Diagrama de cebola (quem está onde)

Cidadão no centro; cada camada envolve a anterior.

```mermaid
flowchart TB
  subgraph L5["Ecossistema externo e vozes críticas"]
    direction TB
    EMP["Empregador / RH"]
    BLOG["Blogs e sites"]
    SIND["Sindicatos"]
    RECL["Plataformas de reclamação"]
    SOC["Controle social / academia (S-17)"]
    ADV["Advogados e despachantes"]
    ADVS["Adversos: spoofing, fraude, cooptação"]
    subgraph L4["Controle e normatização"]
      direction TB
      CONG["Congresso"]
      COD["CODEFAT / FAT"]
      TCU["TCU"]
      JUD["Judiciário"]
      OUV["Ouvidorias, CGU, BC/CMN"]
      LAT["Controle latente: Senacon, ANPD, Anatel, MP/DPU"]
      PF["Polícia Federal"]
      subgraph L3["Gestão e decisão"]
        direction TB
        MTE["MTE SPT/DGB"]
        CXP["CAIXA agente pagador"]
        CXT["CAIXA Telesserviços"]
        PI69["PI-69 julgar recurso (sem titular)"]
        subgraph L2["Bastidores e fornecedores"]
          direction TB
          DTP["Dataprev + motor de decisão"]
          BASES["Bases: eSocial, CNIS, CPF"]
          TERC["Terceirizada (não identificada)"]
          TI["Tecnologia de contact center"]
          BO["Back-office MTE / N2 CAIXA"]
          subgraph L1["Linha de frente"]
            direction TB
            URA["URA 0207"]
            N1["Operador N1"]
            C158["Central 158"]
            SRTE["SRTE / SINE"]
            OUTR["SAC, app, agência, 0800 726 2492"]
            subgraph L0["Centro"]
              CID["Trabalhador formal<br/>+ surdos, dependentes da voz,<br/>vítima de CPF, intermediário familiar"]
            end
          end
        end
      end
    end
  end
```

### 4.2 Mapa de influência (como a demanda falha circula)

**Legenda dos tipos de seta:** **[N]** normativa; **[C]** contratual/financeira; **[D]** dados/arquivos; **[I]** informação ao cidadão; **[E]** encaminhamento. **Traço contínuo** = confiança A; **tracejado** = M ou B. Nós em vermelho formam o **ciclo do recontato**.

```mermaid
flowchart LR
  CONG["Congresso"] -->|"[N] Lei 7.998"| COD["CODEFAT"]
  COD -.->|"[N] Res. 957 PROV-R"| MTE["MTE SPT/DGB"]
  MTE -->|"[C] Contrato D20"| DTP["Dataprev"]
  MTE -->|"[C] Contrato C07"| CXP["CAIXA pagador"]
  MTE -->|"[C] pede bloqueio/desbloqueio"| CXP
  EMP["Empregador"] -->|"[D] Empregador Web / eSocial"| BASES["Bases eSocial, CNIS, CPF"]
  BASES -.->|"[D] aferição automática PROV-R"| MOT["Motor SD + Análise de Riscos"]
  DTP -->|"opera"| MOT
  MOT -->|"[D] lotes semanais"| CXP
  CXP -.->|"governa (inferência)"| CXT["CAIXA Telesserviços"]
  CXT -.->|"desenha / contrata"| URA["URA 0207"]
  CXT -.->|"[C] subcontrata"| TERC["Terceirizada"]
  MTE -->|"[I] gov.br lista o 158, não o 0207"| CID["Trabalhador formal"]
  BLOG["Blogs"] -.->|"[I] divergente"| CID
  CID -.->|"liga"| URA
  URA -.->|"[I] status da parcela"| CID
  URA -.->|"transbordo"| N1["Operador N1"]
  N1 -.->|"[E] procure o MTE (B6)"| C158["Central 158"]
  C158 -->|"[E] agenda presencial"| SRTE["SRTE / SINE"]
  C158 -.->|"[E] devolve à CAIXA (S-17)"| CID
  CID -.->|"recontato 12,11% (S-17)"| URA
  SRTE -.->|"analisa recurso"| PI69["PI-69 sem titular"]
  BO["Back-office MTE"] -.->|"trata B6"| MOT
  N1 -.->|"[E] B5: Judiciário"| JUD["Judiciário"]
  CID -->|"manifestação"| OUV["Ouvidorias / BC / CGU"]
  TCU["TCU"] -->|"[N] determinações"| MTE
  TCU -->|"[N] determinações"| DTP
  SPOOF["Spoofing"] -.->|"falsa central"| CID

  classDef ciclo fill:#fde2e1,stroke:#c0392b,color:#000;
  class CID,URA,N1,C158 ciclo;
```

### 4.3 Relações de cada ator

Todos os 37 atores do inventário, com suas relações próprias. Tipos: **[N]** normativa; **[C]** contratual/financeira; **[D]** dados; **[I]** informação ao cidadão; **[E]** encaminhamento; **[X]** relação adversa. Base: coluna "Interage com" e tabela de arestas da v3 (6.5).

| Ator | Relaciona-se com | Natureza da relação | Conf. |
|---|---|---|---|
| U1 Trabalhador formal | O1 URA; O2 N1; O5 158; O6 SRTE/SINE; O8 canais CAIXA; C2 Ouvidorias; N2 Judiciário; I2 Empregador | Liga e religa à URA [I]; é encaminhado ao 158 e às SRTE [E]; recebe pagamento por O8 [C]; reclama nas ouvidorias; judicializa; depende da comunicação de dispensa feita pelo empregador [D] | A (canais) / B (uso da URA) |
| U2 Surdos e deficiência auditiva ou de fala | O8 (central 0800 726 2492, Libras no SAC e agências); O1 URA; I1 familiar | Sem acesso ao menu falado da URA; usa a central 2492 sem equivalência demonstrada [I]; depende de terceiro para ligar | A (central) / B (equivalência) |
| U3 Dependentes da voz | O1 URA; I1 familiar; O8 rede física | A URA como único canal remoto [I] [HIPÓTESE]; intermediação familiar; deslocamento para agência | B |
| U4 Vítima de uso indevido do CPF | O1 URA; G3 MTE; X2 Fraude de habilitação | Descobre a fraude ao consultar [I]; precisa contestar no MTE [E]; é afetada por X2 [X] | B |
| O1 URA 0207 | U1–U4; O2 N1; F3 tecnologia; G2 Telesserviços | Informa status [I]; transborda ao N1; roda sobre a plataforma de F3; desenhada e operada por G2 | A (existência) / B (miolo) |
| O2 Operador N1 | O1 URA; O3 N2; O4 supervisão; U1; O5 158 | Recebe o transbordo; escala ao N2; segue roteiro e metas de O4; encaminha ao MTE [E] | B (S-17) |
| O3 Analista N2 | O2 N1; F3 (SISDE/SIISO); F1 motor | Recebe exceções; consulta sistemas; depende de dado do MTE/Dataprev (API não corroborada) [D] | B |
| O4 Supervisão, monitoria e WFM | O2 N1; G2 Telesserviços; F2 Terceirizada | Define metas e escalas do N1; responde a G2; atua na terceirizada | B |
| O5 Central 158 | U1; O6 SRTE; G3 MTE | Recebe o "procure o MTE"; agenda presencial nas SRTE [E]; devolve à CAIXA (S-17); acompanhada pelo Setor de Suporte do MTE | A (função) / B (devolução) |
| O6 SRTE, regionais e SINE | U1; O5 158; G3 MTE; PI-69 | Atendimento presencial; recepcionam e analisam recursos; remetem à decisão (titular não localizado) | A |
| O7 Back-office do MTE | F1 motor; G3 MTE; G1 CAIXA | Trata bloqueios B6 e contestações; aciona desbloqueio, que segue para a CAIXA [C] | B |
| O8 Outros canais CAIXA | U1, U2; G1 pagador; C2 Ouvidorias; X1, X3 | Pagamento e consulta [C][I]; SAC como porta para a Ouvidoria; alvo de engenharia social e de tomada de conta [X] | A |
| G1 CAIXA agente pagador | G3 MTE; F1 Dataprev; G2 Telesserviços; F4 RFB; C3 PF; G4 FAT; O8 canais | Contrato C07 [C]; recebe lotes [D]; governa o canal; batimento de CPF [D]; comunica indícios à PF; recebe recursos do FAT [C] | A |
| G2 CAIXA Telesserviços | G1 pagador; O1 URA; O4 supervisão; F2 terceirizada; F3 tecnologia | Opera o 0207; desenha a URA e os roteiros; contrata atendimento humano e plataforma [C] | B (inferência) |
| G3 MTE SPT/DGB | G4 CODEFAT; G1 CAIXA; F1 Dataprev; O5 158; O6 SRTE; C1 TCU; C2 Ouvidoria MTE | Executa a norma [N]; contratos C07 e D20 [C]; pede bloqueios [C]; coordena 158 e SRTE; recebe determinações do TCU [N]; responde no Fala.BR | A |
| G4 CODEFAT e FAT | N1 Congresso; G3 MTE; G1 CAIXA | Recebe competência da Lei 7.998 [N]; normatiza via Res. 957 [N] [PROV-R]; o FAT repassa ao agente pagador [C] | A / M |
| PI-69 Julgar recurso | O6 SRTE; U1 | Recebe a análise das SRTE; decide o recurso do cidadão (titular não localizado) | M |
| C1 TCU | G3 MTE; F1 Dataprev; N1 Congresso | Determinações em acórdãos [N]; fiscaliza o contrato da Dataprev; auxilia o Congresso | A |
| C2 Ouvidorias, CGU e BC/CMN | U1; O8 SAC; G1 CAIXA; G3 MTE | Recebem reclamações; a CGU orienta as ouvidorias [N]; o BC regula SAC e ouvidoria da CAIXA [N] | A / M |
| C3 Polícia Federal | G1 CAIXA; X2; X3 | Recebe indícios da CAIXA; reprime fraude de habilitação e cooptação [X] | A |
| C4 Controle latente | G1 CAIXA; G3 MTE; F3 telecom; X1 | Senacon (SAC), ANPD (dados), Anatel (numeração e spoofing), MP/DPU (direitos coletivos): poder sem ação localizada | B |
| F1 Dataprev e motor | G3 MTE; G1 CAIXA; F4 bases; O7 back-office; C1 TCU | Contrato D20 [C]; lotes à CAIXA [D]; consome eSocial/CNIS [D]; bloqueios tratados pelo back-office; auditada pelo TCU | A / M |
| F2 Terceirizada | G2 Telesserviços; O2 N1; O4 supervisão; V1 sindicatos | Contratada para o atendimento humano [C]; emprega os operadores; relação trabalhista com sindicatos | B |
| F3 Tecnologia de contact center | G2 Telesserviços; O1 URA; O3 N2; C4 Anatel | Fornece URA, ACD, gravação e SISDE/SIISO; numeração regulada pela Anatel | B |
| F4 Bases de origem | I2 Empregador; F1 Dataprev; G1 CAIXA | Recebe dados do empregador [D]; alimenta a aferição [D]; a RFB valida CPF para a CAIXA [D] | A |
| I1 Intermediário familiar | U2, U3; O1 URA | Liga ou usa serviço por outra pessoa [HIPÓTESE]; possível vetor de fraude | M |
| I2 Empregador, RH e contador | F4 bases; U1 | Comunica a dispensa ao eSocial e ao Empregador Web [D]; a duplicidade gera bloqueios que chegam ao U1 | A |
| I3 Advogados e despachantes | U1; N2 Judiciário | Representam o cidadão na judicialização [HIPÓTESE]; ganham com a complexidade | B |
| I4 Blogs e sites | U1; X1 | Informação divergente sobre o canal [I]; ambiente explorável por falsas centrais | M / B |
| N1 Congresso | G4 CODEFAT; C1 TCU | Legisla (Lei 7.998, Lei 15.399) [N]; recebe auxílio do TCU | A |
| N2 Judiciário | U1; G1 CAIXA; G3 MTE; I3 | Decide caso a caso; bloqueio B5 e reemissão (S-17, [PROV-R]); recebe as ações dos advogados | M |
| V1 Sindicatos | F2 terceirizada; G1 CAIXA; G4 CODEFAT | Representam operadores e bancários (greve em set/2026); bancada dos trabalhadores no CODEFAT [INFERÊNCIA] | M / B |
| V2 Plataformas de reclamação | U1; G3 MTE; G1 CAIXA | Publicizam queixas; amostra recai sobre o MTE e ex-empregadores | B |
| V3 Controle social e conselhos de usuários | G3 MTE; G1 CAIXA; C2 | Podem pedir dados via LAI e cobrar via Lei 13.460 [HIPÓTESE] | B |
| V4 Academia (S-17) | O1 URA; G1 CAIXA | Analisou o painel da URA; única fonte do miolo do canal | B |
| X1 Engenharia social | U1, U3; O8 canais | Falsa central e spoofing do 0800 contra o cidadão [X] | B |
| X2 Fraude de habilitação | F4 bases; F1 motor; C3 PF; U4 | Vínculos fictícios inseridos nas bases [X]; motivam a Análise de Riscos; reprimidos pela PF; criam vítimas de CPF | A |
| X3 Cooptação e tomada de conta | O8 canais; G1 CAIXA; C3 PF | Acesso indevido a contas CAIXA Tem [X]; investigados pela PF | A / B |

**Leitura do mapa.**
1. **A informação de "por quê" nunca chega à linha de frente da CAIXA.** O único fluxo documentado do motor para a CAIXA são **lotes** de pagamento (A). Motivo de bloqueio ou indeferimento em tempo real não tem caminho documentado (a API SIISO → SISDE é alegação de S-17).
2. **O ciclo** Cidadão → URA → N1 → 158 → Cidadão → URA fecha sem passar por quem decide. Só o caminho 158 → SRTE → PI-69 chega perto da decisão, e termina num papel sem titular.
3. **Atores-ponte.** O MTE (contratos, bloqueio, 158, ouvidoria) e a CAIXA agente pagador (lotes, canal, rede) concentram as conexões. O CODEFAT e o TCU influenciam só pelo MTE e pela Dataprev; **nenhum ator de controle ou normatização toca a URA diretamente**.
4. **A descoberta do canal já começa errada.** O gov.br aponta para o 158; a página da CAIXA não nomeia o SD; blogs dizem que o 0207 acabou.

---

## Passo 5 — Atores-chave e diagnóstico

### 5.1 Atores-chave (7)

Critério: poder de bloquear ou viabilizar a redução do recontato, mais o cidadão (slide 44: "esquecer o cidadão" é armadilha).

| # | Ator | Por que é chave |
|---|---|---|
| 1 | **U1 Trabalhador formal** | Suas escolhas (religar, ir ao 158 ou ao posto, judicializar) definem para onde o recontato transborda |
| 2 | **G1 CAIXA agente pagador** | Contrato, obrigação de atender bloqueados, bloqueio por indício, canal |
| 3 | **G2 CAIXA Telesserviços + URA 0207** | Árvore, roteiro, métricas: alavancas diretas do recontato |
| 4 | **G3 MTE SPT/DGB** | Decide (como órgão) e define o que flui para a CAIXA; destino do "procure o MTE" |
| 5 | **F1 Dataprev + motor (AT-36/37)** | Onde a demanda falha nasce: aferição automática e bloqueio |
| 6 | **G4 CODEFAT** | Norma sobre recurso, notificação e prazos — o que o cidadão tem direito de saber |
| 7 | **C1 TCU** | Pode impor explicabilidade e trilha de auditoria; ou reforçar o antifraude que gera bloqueios |

**De fora, com justificativa:** a terceirizada (F2, não identificada); PI-69 (sem titular); o Judiciário (atua caso a caso, sem alavanca sistêmica sobre o canal).

### 5.2 Hipóteses diagnósticas

Cada hipótese descreve como a posição e os incentivos dos atores-chave **mantêm** a demanda falha hoje.

**H1 — A URA não tem autoridade nem dado para responder "por quê".**
- **Atores:** G1, G2, G3, F1.
- **Mecanismo:** o C11 contratava uma URA "exclusivamente eletrônica" sobre "situação das parcelas e pagamentos"; o fluxo documentado MTE/Dataprev → CAIXA é de lotes. Bloqueio ou indeferimento só pode ser **constatado**, não **explicado**. O N1 encaminha ao MTE, e o cidadão volta.
- **Evidência:** C11 e C07 (A); fluxo de lotes (A); "procure o MTE" e 12,11% (B, S-17); T-01.
- **Como testar:** ligação de teste documentada com CPF bloqueado (consentida); LAI à CAIXA pelos normativos FP128/FP051 e pela tabela de códigos B1/B5/B6 (L-01, L-11); LAI ao MTE pelo plano de trabalho do ACT MTE–CAIXA (L-06).

**H2 — O incentivo contratual remunera volume, não resolução.**
- **Atores:** G1, G2, F2, G3.
- **Mecanismo:** o C11 pagava por ligação (R$ 0,53, depois R$ 0,68 e R$ 0,71); o atendimento humano nunca teve rubrica própria; o C07 remunera só por parcela (R$ 2,25). Nenhum instrumento mede ou paga primeira resolução.
- **Evidência:** C11 e apostilamentos (A); C07 (A); custo atual da URA desconhecido (T-02, [HIPÓTESE]).
- **Como testar:** LAI ao MTE pelo ETP 2/2026 e pelos relatórios mensais de "ligações recebidas" do C11 (L-05, L-18); LAI à CAIXA pelo contrato de atendimento humano do 0207 e suas métricas (L-03).

**H3 — A decisão é opaca na origem.**
- **Atores:** F1, G3, G4, PI-69.
- **Mecanismo:** aferição "automática pelo sistema" [PROV-R]; quem autoriza cada bloqueio da Análise de Riscos não foi localizado; o recurso é analisado nas regionais, mas a autoridade que decide não foi localizada. Se nenhum ponto da cadeia tem o "porquê" em forma comunicável, nenhum canal o transmite.
- **Evidência:** D20 (A); Res. 957 (M); Regimento SRTE (A); L-07, L-11, T-07.
- **Como testar:** ler no navegador o DOU da Res. 957 e alteradoras (L-15); LAI ao MTE pela portaria de delegação do recurso e pelo fluxo de autorização dos bloqueios.

**H4 — A descoberta do canal é contraditória.**
- **Atores:** U1, G3, G1, I4.
- **Mecanismo:** o gov.br do MTE lista o 158 e não o 0207; a página da CAIXA não nomeia o SD; blogs dizem que o 0207 foi substituído. Parte do recontato pode ser ligação no canal errado.
- **Evidência:** páginas oficiais (A); blog (M, contradito); T-10, T-14.
- **Como testar:** comparar, em data fixa, todas as páginas oficiais; perguntar ao cidadão, na pesquisa com usuários, por onde ele chegou ao 0207.

**H5 — A pressão antifraude aumenta a demanda falha.** [INTERPRETAÇÃO, conf. B]
- **Atores:** C1, G3, F1, G1, X2.
- **Mecanismo:** os acórdãos do TCU enfatizam fraude e duplicidade de dados; o MTE responde com Análise de Riscos e cautelares sem manifestação prévia [PROV-R]; cada bloqueio é uma ligação que a URA não resolve. O controle que protege o FAT cria fricção estrutural (slide 45).
- **Evidência:** TCU (A, partes lidas); D20 4.24 (A); cautelar (M); ligação causal (B).
- **Como testar:** ler o inteiro teor dos Acórdãos 1621/2026 e 135/2024 (L-12); LAI pelo volume mensal de bloqueios da Análise de Riscos, cruzado com o volume da URA.

---

## Mudanças recentes e gatilhos de releitura

O mapa não é peça fixa (slide 44).

| Data | Evento | Efeito no mapa |
|---|---|---|
| 01/11/2025 | Defesos passam do INSS para o MTE (Lei 15.399) | Fora do escopo; relevante se o escopo se ampliar |
| abr/2026 | Fim do C11; a rubrica URA não consta do C07 (vigente desde 16/04/2026) | Base de H2; custo atual da URA desconhecido |
| set/2026 | Greve da CAIXA | Poder de veto de V1 exercido |
| 20/10/2026 | Contrato CAIXA–Speedmais (atendimento multimeios), sem vínculo demonstrado com o 0207 | Pode ser a nova F2; verificar |
| 31/10/2026 | Fim da transição de autenticação do Defeso | Fora do escopo |

**Reler o mapa quando:**
- uma **ligação de teste** ao 0207 for transcrita (inclusive pela central 2492, com TTY);
- chegar resposta de **LAI** sobre ETP 2/2026, relatórios do C11, anexos do C07, contrato do atendimento humano ou autoridade decisória do recurso;
- o **DOU** da Res. 957 e da Res. 1.027 for lido;
- o **inteiro teor** dos acórdãos do TCU for lido;
- o rótulo **"Benefícios Sociais" do 0207** mudar ou o seguro-desemprego for nomeado/removido.

---

## Checklist das armadilhas (slide 44)

| Armadilha | Como foi tratada |
|---|---|
| Esquecer o cidadão | U1 é ator-chave; U2–U4 separados por barreira; o cidadão está no centro da cebola e do ciclo |
| Ignorar intermediários | I1–I4; despachantes e advogados tratados como adversos à simplificação (slide 37) |
| Descartar os órgãos de controle | TCU é ator-chave; controle latente mapeado; nenhum toca a URA diretamente (achado) |
| Confundir com organograma | CAIXA e MTE desdobrados por função; PI-69 mostra que a norma diz uma coisa e a estrutura outra |
| Tratar o mapa como peça fixa | Quadro de mudanças e gatilhos de releitura |
| Excluir vozes críticas | Categoria própria (V1–V4), com HIPÓTESE onde falta evidência |

---

## Próximos passos de evidência

O mapa para no diagnóstico. O ganho de confiança depende de quatro atos humanos, já identificados na v3:

1. **Ligar para o 0207 e transcrever** (data, hora, menu, autenticação, mensagens, transbordo), também pela central 0800 726 2492 com TTY. Testa H1 e H4.
2. **Pedir via LAI** ao MTE e à CAIXA: relatórios de "ligações recebidas" do C11, ETP 2/2026, anexos do C07, contrato e métricas do atendimento humano, tabela de códigos de bloqueio, autoridade decisória do recurso. Testa H1, H2, H3, H5.
3. **Ler no navegador** o DOU da Res. CODEFAT 957/2022 e da 1.027/2025, com alteradoras. Testa H3.
4. **Ler no navegador** o inteiro teor dos Acórdãos TCU 1621/2026 e 135/2024. Testa H5.

---

## Apêndice A — Atores da v3 fora do escopo deste mapa

| IDs v3 | Atores | Motivo |
|---|---|---|
| AT-02, AT-03, AT-05, AT-12, AT-86 | Doméstico, resgatado, Bolsa Qualificação, empregador doméstico, Auditoria-Fiscal do Trabalho | Outras modalidades; sem uso do 0207 em fonte |
| AT-04, AT-22, AT-71 a AT-75, AT-91 | Pescador artesanal, INSS (legado), MPA, RGP, entidades de pesca, Fundacentro, MDS/CadÚnico, bases biométricas | Cadeia própria do Seguro-Defeso; Res. 1.027 não lida (L-09) |
| AT-57, AT-88, AT-89 | ICOM, Speedmais, Centralizadora de Segurança da CAIXA | Ecossistema CAIXA sem vínculo demonstrado com o 0207 |
| AT-78, AT-79, AT-90 | Encarregados de dados CAIXA e MTE; prestadores de autenticação | Privacidade e identidade; não documentados para o 0207 e sem ligação direta com o recontato |
| AT-66, AT-67, AT-76, AT-83 | MJSP/ENCCLA, CCAF, bancos recebedores, empregador público | Sem relação com o recontato no corpus |
| AT-87 | Portal de Demandas SIRCA (MTE ↔ CAIXA) | Canal entre gestores; incorporado à relação G3 → G1 ("pede bloqueio/desbloqueio") |

## Apêndice B — Decisões de modelagem desta etapa

| Decisão | Escolha |
|---|---|
| Método | Aula 03, Passos 0–5 (a Aula 02 não trata de mapa de atores) |
| Propósito | Demanda falha e recontato; causa-raiz = fronteira decisória |
| Fronteira | Jornada do trabalhador formal; decisão como bastidor (D-03 da v3: opção b) |
| Detalhamento | ~90 atores da v3 consolidados em 37, com IDs de origem |
| Sistemas | Nós dos diagramas, fora da matriz (D-01 da v3: híbrido) |
| Eixos de Mendelow | Poder para mudar × interesse na resolução no 1º contato |
| Vozes críticas | Categoria própria, com HIPÓTESE, sem pesquisa nova |
| Diagramas | Cebola + mapa de influência tipado |
| Incerteza | A/M/B; "segundo S-17"; remissão à v3 |
| Fecho | Diagnóstico e próximos passos de evidência; sem redesenho (to-be fica para o Service Blueprint, Aula 04) |

**Rastreio para o transcript (`C_grill_transcript.md`).** Rodadas 1–3 (Q1–Q16): método, propósito, entregável, incerteza, fronteira, detalhamento, sistemas, eixos, vozes críticas, diagramas, atores-chave, incentivos, hipóteses H1–H5, temporalidade, fecho e tamanho. Rodada 4 (Q17–Q21): usuários diretos e linha de frente (U1–U4, O1–O8), mantendo U2, U3 e U4 separados. Rodada 5 (Q22–Q25): CAIXA desdobrada em G1 e G2, MTE como bloco G3, CODEFAT/FAT como G4, PI-69 fora da matriz. Rodada 6 (Q26–Q29): TCU como ator-chave, ouvidorias agrupadas (C2), PF (C3), controle latente (C4). Rodada 7 (Q30–Q34): Dataprev e motor (F1), terceirizada sem nome e Speedmais fora (F2), tecnologia e bases (F3, F4), intermediários (I1–I4), Congresso e Judiciário (N1, N2). Rodada 8 (Q35–Q39): vozes críticas (V1–V4), adversos (X1–X3) e encerramento.
