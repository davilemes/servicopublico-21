# v3 — Quem decide, executa e só informa na URA do Seguro-Desemprego CAIXA

**Mapa de atores do Atendimento ao Seguro-Desemprego pela URA da CAIXA (0800 726 0207), versão 3, revisada ponto a ponto contra a segunda auditoria (`B_auditoria_v2.md`, 16/11/2026)**

A v3 mantém a resposta central, mas agora cada elo traz o nível de leitura da fonte que o sustenta. O **CODEFAT** é o titular normativo: "Compete ao Codefat gerir o FAT e deliberar" (Lei 7.998, art. 19, documento integral lido no [Planalto](https://www.planalto.gov.br/ccivil_03/leis/l7998.htm)). O **DGB/SPT/MTE** coordena habilitação, concessão e pagamento (Decreto 12.764/2025, art. 25, II). A Res. CODEFAT 957/2022 manda aferir os requisitos "de forma automática pelo sistema seguro-desemprego", mas essa resolução só foi lida em reprodução não oficial, e por isso a afirmação vale como **conclusão provisória**. Esse sistema é operado pela **Dataprev** por contrato; nas normas examinadas, não localizamos atribuição específica a ela. A **CAIXA** executa o pagamento das modalidades expressamente cobertas pelo Contrato 07/2026 e informa pelo 0800 726 0207. Seu **único poder contratual de bloqueio individual por indício** é cautelar e pode ser revertido pelo MTE. Esse poder é distinto da **suspensão sistêmica** de pagamentos por falta de repasse (C07, 5.8), e nenhum dos dois decide o direito ao benefício. O achado novo mais forte é documental. O texto integral do **Contrato 11/2021** define o item "Atendimento em Canal Telesserviços (URA)" (R$ 0,53 na assinatura; R$ 0,68 e R$ 0,71 após reajustes) como atendimento **exclusivamente eletrônico via URA** sobre a "situação das parcelas e pagamentos" do Seguro-Desemprego ([MTE](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/pdf/11_2021.pdf)). O atendimento humano, portanto, ficava fora dessa rubrica, e o contrato não nomeia o número telefônico nem informa quantidades executadas. Do lado decisório, o **Regimento Interno das SRTE** (Portaria MTE 1.107/2025, em compilação oficial) atribui a unidades regionais do MTE a tarefa de "recepcionar e analisar" recursos contra indeferimento. A autoridade que formalmente **decide** o recurso continua não localizada. Por isso, o julgamento do recurso passa a ser tratado como **papel institucional abstrato**, e não como ator com poder pontuado. O miolo da URA (menu, autenticação, transbordo, volumes) continua apoiado numa única fonte acadêmica (S-17). A própria página oficial do 0207 hoje descreve o escopo como "PIS, Benefícios Sociais, FGTS e Cartão Social", sem nomear o seguro-desemprego. A contagem também muda. Pelo critério estrito da segunda auditoria, das 32 falhas originais **22 estão corrigidas, 1 defendida e 9 continuam pendentes com texto saneado**. A v2 dizia "30 corrigidas", contagem que a v3 reconhece como enganosa (B-2).

**Data da síntese:** 16/11/2026.

**Base documental** (ver o Anexo de rastreabilidade, com caminhos, arquivos e AF dependentes):
- cinco cadernos da v1 (14/11/2026), em `research_notes/Atores URA Seguro Desemprego CAIXA/`;
- quatro cadernos da v2 (16/11/2026), em `research_notes/Atores URA Seguro Desemprego CAIXA v2/`;
- dois cadernos da v3 (16/11/2026), em `research_notes/Atores URA Seguro Desemprego CAIXA v3/`.

Onde as versões divergem, prevalece a v3. O documento é autossuficiente: não é preciso ler a v1 nem a v2.

**Auditorias de referência (B-1).** Neste espaço de trabalho, a primeira auditoria está salva como **`B_auditoria.md`** (datada de 14/11/2026, com 32 falhas sobre o texto AT-01–AT-67 / AF-01–AF-86). Ela corresponde ao arquivo que o auditor chama de **`B_relatorio_auditoria_v1.md`**: o conteúdo e a numeração das 32 falhas coincidem. O nome difere porque o arquivo foi salvo neste espaço com outro nome. A segunda auditoria está salva como **`B_auditoria_v2.md`** (16/11/2026). Nesta v3, "falha n" refere-se às 32 falhas da primeira auditoria. Os itens "A-n", "B-n" e "C-n" referem-se às seções A, B e C da segunda.

---

## Convenções da v3

### Níveis de leitura (B-3)

Cada fonte e cada afirmação recebe um destes níveis. O nível descreve **o que foi efetivamente lido**, e não a autoridade da fonte.

| Código | Nível | Definição | Exemplos nesta v3 |
|---|---|---|---|
| **DI** | Documento integral lido | Todo o texto disponível foi lido ou extraído e buscado | Contrato 11/2021 (PDF de 30 p.); C07; D20; Lei 7.998 no Planalto; NT CGU 989/2025; Aviso de Privacidade CAIXA; tabela C16A do Cetic.br |
| **TO** | Trecho oficial consultado | Página ou documento oficial aberto, mas só a seção pertinente foi lida, ou a ferramenta devolveu trechos curtos e paráfrase | Lei 15.399/2026; Regimento Interno das SRTE; Decreto 13.135 (MJSP e Planalto); páginas da CAIXA; releases da PF |
| **IA** | Instrumento completo, anexos ausentes | O corpo do instrumento foi lido integralmente, mas os anexos citados não estão publicados ou não foram extraídos | C07 (Anexos I–V do TR não publicados); C11 (Anexo V, leiaute da URA, e tabela de quantidades 10.1.1 ausentes do texto extraído) |
| **RNO** | Reprodução não oficial | Texto normativo lido em agregador (LegisWeb, Normas Legais, Lex), cuja fidelidade e vigência não foram conferidas | Res. CODEFAT 957/2022; Res. 987/2023; Res. 1.031/2025; Res. CODEFAT 467/2005 |
| **SN** | Snippet | Conteúdo conhecido só pelo resumo do buscador | Res. 1.029/2025; Conecta gov.br; Serpro (Datavalid, 2020); C16B |
| **NL** | Não localizado | Fonte procurada e não obtida. Os termos, sites e datas estão no Anexo | Texto oficial da Res. 957 e da Res. 1.027 no DOU; Estatuto Social vigente da Dataprev; autenticação na URA 0207 |

O qualificador **"(v1)"** marca leitura feita em 14/11/2026 e não reaberta depois. O qualificador **"(v2)"** marca leitura de 16/11/2026 na rodada v2.

**Regra para instrumentos com anexos ausentes (IA).** O corpo do texto sustenta conclusões. O que depende do anexo ausente (IMR, leiautes, quantidades, definição de unidade de medida) fica como **não demonstrado**.

### Rótulos de afirmação

| Rótulo | Significado |
|---|---|
| **[FATO]** | Fonte de tipo 1 a 3 (ver Método) em nível DI, TO ou IA (corpo) que afirma o ponto |
| **[PROV-R]** | **Conclusão provisória baseada em reprodução não oficial** (substitui o [FATO-R] da v2, B-14). Não é fato jurídico confirmado: vigência, alterações e consolidação não foram certificadas |
| **[FATO-SN]** | Conteúdo de página oficial conhecido só por snippet |
| **[RELATO-FONTE]** | O que uma fonte não primária afirma (S-17, imprensa, blog, agregador) |
| **[INFERÊNCIA]** | Dedução com o raciocínio exposto |
| **[HIPÓTESE]** | Plausível, mas a validar |
| **[INTERPRETAÇÃO]** | Tese analítica dos pesquisadores, limitada ao corpus indicado |
| **[AUSÊNCIA]** | "Não localizado", com termos, bases e data. Não prova inexistência |

### Papéis

| Papel | Definição |
|---|---|
| **DECIDE (D)** | Titular da norma ou da competência, ou quem pratica o ato que define o direito |
| **EXECUTA (E)** | Opera, processa, paga ou pratica atos materiais |
| **INFORMA (I)** | Presta informação ou atendimento sem poder sobre o direito |
| **PI** (novo, B-9) | **Papel institucional abstrato**: função prevista em norma cujo titular concreto não foi identificado. Não recebe nota de existência, poder ou posição na matriz |

### Escopo (B-8)

| Código | Alcance |
|---|---|
| **F** | Trabalhador formal |
| **F+BQ** | Formal com Bolsa Qualificação. Não é modalidade autônoma: o C07 a descreve como "Formal com Bolsa Qualificação" |
| **D** | Doméstico |
| **R** | Resgatado |
| **P** | Pescador artesanal |
| **C07** | Modalidades expressamente cobertas pelo Contrato 07/2026: F+BQ, P, D e R. Vale para pagamento e para as cláusulas do contrato, e não prova uso do 0207 por modalidade |
| **Prog.** | Norma ou competência geral do programa. Quando a base é a Res. 957, o alcance é F, D, R e BQ [PROV-R]; o pescador segue a Res. 1.027 (não lida) |
| **URA** | Canal 0800 726 0207. Uso pelo formal segundo S-17; demais modalidades não verificadas |
| **CAIXA-geral** | Atua na CAIXA além do seguro-desemprego |
| **Transversal** | Grupo populacional, sem cruzamento com beneficiários |
| **Potencial** | Incidência não demonstrada |

O código "T" da v2 foi eliminado.

### Notação e fonte única

- AT-xx = ator (6.2); PI-xx = papel institucional; AF-xx = afirmação (6.7); S-xx = fonte (6.9); L-xx = lacuna; T-xx = tensão; D-xx = decisão de modelagem.
- **Fonte única S-17:** é sempre citada como "segundo S-17 (painel corporativo URA, 01/10–29/12/2025, extraído em 21/04/2026; sem confirmação independente)". S-17 é um trabalho final de disciplina de mestrado, sem revisão por pares, com dataset não publicado.

---

## Resposta à segunda auditoria

**Disposições.** Cada ponto recebe exatamente uma:
- **CORRIGIDA:** o problema específico apontado foi resolvido no texto, com evidência;
- **DEFENDIDA:** o texto é mantido, com argumento e evidência;
- **PENDENTE:** falta evidência. O texto diz o que falta, onde está e como obter.

"**PENDENTE (texto saneado)**" indica que a redação foi corrigida para não afirmar além da evidência, mas que o fato continua sem confirmação. Nesses casos, a mudança de rótulo **não** é contada como correção.

| ID | Ponto | Disposição | O que mudou / argumento | Evidência (nível de leitura) | Onde na v3 |
|---|---|---|---|---|---|
| **A-1** | Decreto 13.135 tratado como se valesse para o 0207 | **PENDENTE (texto saneado)** | O decreto regula o SAC "nas relações de consumo" (art. 1º) e alcança duas classes de fornecedores: (I) os regulados pelo Executivo federal, conforme critérios do regulador; (II) os que prestam serviços financeiros "por meio de plataformas ou outros meios digitais" sob supervisão do BC. Não usa "serviço público" nem "benefício". A acessibilidade (art. 10) é delegada ao regulador (parágrafo único). A v3 retira qualquer frase de que o decreto "vale" para o 0207, e os parâmetros aparecem só como régua condicional. **Falta:** critérios do BC/CMN para o inciso I; manifestação da Senacon, do BC ou do MJSP; qualificação jurídica da relação. **Como obter:** LAI à Senacon e ao BC; consulta formal ao MJSP | MJSP, Biblioteca Digital, reprodução oficial do DOU (**TO**); Planalto (TO, v2); in.gov.br **NL** ("socket hang up") | 6.1 §8; AF-50, AF-51, AF-101; AT-51; L-08; T-05 |
| **A-4** | Competência, processamento e bloqueio | **CORRIGIDA** | (i) "Único poder próprio" passou a ser "**único poder contratual de bloqueio individual por indício**" (C07, 5.3.23), separado da **suspensão sistêmica de pagamentos por falta de repasse** (C07, 5.8); nenhum dos dois decide o direito. (ii) O art. 4º, § 1º, sustenta só a "aferição automática pelo sistema" [PROV-R]. A v3 não diz que a Dataprev opera todos os componentes decisórios. Diz que a imputação do ato ao MTE é inferência jurídica e que delegação, autoria da cautelar e autorização dos bloqueios estão pendentes (ver C-2) | C07 (**IA**); Res. 957 (**RNO**) | 6.1 §1–2; ficha AT-26; AT-14, AT-23; AF-09, AF-12 |
| **A-6** | "Recurso não analisa fato fora das bases" | **PENDENTE (texto saneado)** | Deixa de ser "defendida com texto literal" e vira **conclusão provisória baseada em reprodução**: art. 27, §§ 5º–6º; art. 4º, § 2º; art. 28, § 1º. A vigência não pode ser certificada: as Res. 987/2023, 1.027/2025, 1.031/2025, 1.036/2026 e 1.043/2026 alteraram a 957, e um snippet da LegisWeb traz marcação de revogação ambígua. **Falta:** DOU de 23/09/2022 e das alteradoras; compilação oficial. **Como obter:** DOU em navegador humano ("Leitura Jornal"); LAI ao MTE (Secretaria-Executiva do CODEFAT) pedindo o texto compilado | **RNO**; DOU **NL** (in.gov.br "socket hang up"; espelho do TSE com HTTP 403; Portal FAT com HTTP 404, 16/11/2026) | AF-05, AF-06; 6.4 etapa 1b; L-15 |
| **A-7** | Art. 19, XIV, e objetivo de 30 dias | **DEFENDIDA** | O Planalto foi lido por inteiro. A sequência do art. 19 é: I vetado; II–XI; XII–XIII vetados; **XIV** substantivo ("fixar prazos para processamento e envio ao trabalhador da requisição do benefício do seguro-desemprego"…, com "objetivo o prazo de 30 (trinta) dias"); XV vetado; **"XIV" (Vetado)**; XVII. O segundo "XIV" é um veto sem conteúdo, quase certamente erro de numeração do XVI, e não concorre com o primeiro. Nenhum inciso tem nota de alteração, o que sugere redação original [INFERÊNCIA]. **Ressalvas:** o Planalto "não substitui" o DOU de 12/01/1990, e o trecho intermediário do XIV não foi transcrito por inteiro (limite da ferramenta). O ponto não depende da Res. 957 | Planalto, Lei 7.998 (**DI**) | AF-03; ficha AT-16 |
| **A-8** | Seguro-Defeso, INSS e MPA | **PENDENTE (texto saneado)** | Os arts. 2º, 3º, 7º e 10 da Lei 15.399 foram incorporados. O texto diz que a lei **não** resolve os casos-limite (ver B-13). Na matriz, os canais de requerimento do pescador estão atribuídos à página do MTE, com nível. Recurso, notificação e biometria do pescador ficam "não verificado". **Falta:** Res. 1.027/2025 e alterações (1.035/2026; 1.045/2026, esta só por fonte única não oficial); página do INSS sobre o legado; Lei 15.077; Mensagem de veto. **Como obter:** DOU em navegador humano; LAI ao MTE e ao INSS | Lei 15.399 (**TO**); Res. 1.027 (**NL**; ementa em RNO e SN) | AT-04, AT-22, AT-91; AF-60, AF-97, AF-113; matriz modalidade × canal; L-09 |
| **A-11** | API SIISO → SISDE | **CORRIGIDA** | A alegação de S-17 aparece como "**alegação de fonte única não verificada**" em 6.1, AF-41 e AT-35, e no diagrama como aresta tracejada "H". A busca de corroboração não encontrou nada: SIISO/SISDE em fonte pública, Conecta gov.br, C07 e C11 (os contratos só descrevem arquivos e lotes). A existência de API continua desconhecida (C-5) | C07 e C11 (**IA**); Conecta (**SN**); busca sem resultado (Anexo) | 6.1 §4; AF-41; diagrama; tabela de arestas; L-06 |
| **A-13** | Remuneração da URA | **PENDENTE (texto saneado)** | O C11 foi lido por inteiro: cl. 3.1, f, "Atendimento em Canal Telesserviços (URA) R$ 0,53"; Projeto Básico, 7.1.8.20, atendimento "exclusivamente por meio do atendimento eletrônico via URA", que "disponibiliza informações sobre a situação das parcelas e pagamentos"; 7.1.8.21, relatório analítico mensal das "ligações recebidas". R$ 0,68 (AP7) e R$ 0,71 (AP8) são o mesmo item após reajustes. A redação segura está em B-6. **Falta:** vínculo documental com o 0207; quantidades executadas; custo do atendimento humano; alocação atual do custo. **Como obter:** LAI ao MTE pedindo os relatórios do 7.1.8.21 e as faturas (Processo SEI 19965.126175/2020-28) e o ETP 2/2026 | C11 (**IA**: Anexo V e tabela 10.1.1 ausentes do texto extraído); AP7 e AP8 (**DI**) | 6.1 §3; AT-26 a AT-28; AF-89, AF-106; T-02; L-05, L-18 |
| **A-15** | Lei 13.460 × CMN/CDC | **PENDENTE (texto saneado)** | A divisão "benefício = Lei 13.460; conta/cartão = CMN/CDC" foi rebaixada a **hipótese de enquadramento**, e D-10 passa a admitir sobreposição de regimes. A NT CGU 989/2025, lida por inteiro, confirma que o SISOUV alcança estatais "exploradoras de atividade econômica", mas não trata de demanda mista. O mecanismo mais próximo é o encaminhamento de matéria alheia (Decreto 9.492, art. 16, § 3º). A Lei 13.460, art. 1º, § 2º, II, admite coexistência com o CDC. **Falta:** jurisprudência e doutrina; Portaria Normativa CGU 116/2024. **Como obter:** pesquisa no STJ e nos TRFs; consulta à OGU/CGU | NT CGU 989 (**DI**); Lei 13.460 (**TO**) | AF-52, AF-108; D-10; T-05 |
| **A-16** | Libras, TTY e 0800 726 2492 | **PENDENTE (texto saneado)** | O 2492 subiu de snippet para trecho oficial (páginas "CAIXA e Acessibilidade" e "Libras – Atendimento"): 24h, escopo genérico de "produtos e serviços". Tecnologia (TTY, texto), autenticação e cobertura do seguro-desemprego **não são informadas**. Libras por videochamada (ICOM) é oferecida ao SAC e à rede física, sem menção ao 0207. A v3 diz: **não há evidência de rota acessível equivalente à URA do 0207**. **Como obter:** chamada de teste com TTY; LAI à CAIXA | Páginas CAIXA (**TO**, obtidas por cliente HTTP comum, ver Método) | AT-07, AT-77, AT-57; AF-27; L-23 |
| **A-19** | Confiança sem método | **CORRIGIDA** | A recalibração foi feita **relação por relação**. A exige fonte de tipo 1–3 em nível DI, TO ou IA (corpo) que afirme o ponto. Ator composto só recebe A se a fonte afirma o ponto para cada componente. A coluna Rel. passa a ser uma faixa mín–máx. Reprodução e "leitura v1" têm teto M; S-17 tem teto B. **Mudanças:** AT-14 Pap. A→M, Rel. A→B–A; AT-23 Rel. A→M–A; AT-26 Rel. A→B–A; AT-41 Rel. A→M; AT-69 saiu da lista de atores (B-9); AF-13, AF-17 e AF-68 de A→M | Método; tabelas | Método; 6.2; 6.7 |
| **A-20** | Fontes ausentes ou inauditáveis | **PENDENTE (texto saneado)** | **Corrigido:** os 11 cadernos estão no Anexo, por caminho, com as AF que dependem de cada um e as buscas sem resultado; a base do item URA agora é o C11 integral, e não só os apostilamentos. **Pendente:** AF apoiadas em leitura v1 não reaberta (AF-09 em parte, AF-11 em parte, AF-13, AF-15 em parte, AF-17, AF-25, AF-65 em parte, AF-66, AF-68, AF-69, AF-70 em parte, AF-81, AF-82), agora com teto M. **Como resolver:** reabrir C07 5.3.6.8, D20 (ANS) e o FAQ da CAIXA | Anexo | Anexo; 6.7; 6.9 |
| **A-24** | Arestas do diagrama | **CORRIGIDA** | Todas as arestas seguem uma única legenda, e o nível de leitura está na tabela. "DOC" só se usa com fonte de tipo 1–3 em DI, TO ou IA. Mudanças: a API é aresta "H"; Speedmais e ICOM saíram do mapa da URA; AT-26 → AT-01 ficou restrita a "paga (C07)"; AT-01 → AT-28 foi rebaixada a M (FAQ lido só na v1; a página atual não nomeia o seguro-desemprego); PI-69 não tem aresta de poder | — | 6.5 |
| **A-25** | Atores omitidos | **PENDENTE (texto saneado)** | Novos atores: AT-89 Centralizadora Nacional de Segurança e Prevenção à Fraude (PF; ecossistema CAIXA); AT-90 prestadores de autenticação não nomeados (Aviso de Privacidade CAIXA); AT-91 bases biométricas governamentais do Defeso (Lei 15.399, art. 7º; provedores não nomeados); AT-92 Setor de Suporte à Central de Atendimento Telefônico do MTE (Regimento SRTE, art. 30). A cadeia de autenticação do **0207** continua **não documentada** (C-1). O inventário segue declarado incompleto | Aviso de Privacidade (**DI**); PF (**TO**); Lei 15.399 (**TO**); Regimento SRTE (**TO**) | 6.2; AF-56, AF-97, AF-107, AF-111 |
| **A-30** | Fontes secundárias chamadas de oficiais | **PENDENTE (texto saneado)** | A seção 6.9 ganhou nível de leitura para cada fonte. [FATO-R] virou [PROV-R], e a tabela de resposta não usa "corrigida" quando só o rótulo mudou. Continuam em RNO ou NL: a Res. 957 e a Res. 1.027, com as alteradoras, e o inteiro teor dos Acórdãos 1621/2026 e 135/2024 (bloqueio do WAF). **Como obter:** DOU e pesquisa.apps.tcu.gov.br em navegador humano | 6.9 | 6.9; Convenções |
| A-3 (ressalva) | TCU 1621 atribuído à CAIXA | **CORRIGIDA** | Toda afirmação de ausência ("não cita CAIXA, 0800 ou 158") ficou restrita à notícia oficial; o inteiro teor não foi lido | Notícia TCU (**TO**) | AF-22; AT-48 |
| A-9 (ressalva) | Mistura de modalidades | **CORRIGIDA** | 6.1 não diz mais "a CAIXA executa e informa" sem escopo. O código "T" foi eliminado. O C07 prova pagamento contratado, e não uso do 0207 por modalidade (ver B-8) | C07 (**IA**) | 6.1; 6.2 |
| A-12 (ressalva) | Prazos de 60 e 67 dias | **CORRIGIDA** | Em AF-91, o "~127 dias" virou **[HIPÓTESE]** dependente de "vencimento", termo que não está definido. Não é risco calculado. A conciliação segue aberta em C-5 | C07 (**IA**); Res. 957 (**RNO**) | AF-91; T-11 |
| A-17 (ressalva) | 83% rural | **CORRIGIDA** | Indicador **C16A** da TIC Domicílios 2025, linha "Área: Rural", coluna "Apenas telefone celular" = 83. A base é o total de usuários de Internet de 10 anos ou mais. Não confundir com o C16B (47%, conhecido por snippet) | Cetic.br C16A (**DI**, tabela) | AT-09; AF-64 |
| A-21 (ressalva) | R$ 1 bi × R$ 1,9 bi | **CORRIGIDA** | O R$ 1,9 bi passa a ser soma feita pela imprensa, sem demonstração de que corresponda ao conceito do TCU. Não é usado como conclusão | S-10 (imprensa) | AF-20 |
| A-22 (ressalva) | AT-60 e modalidade do caso | **CORRIGIDA** | Escopo de AT-60: "contas sociais CAIXA Tem". O seguro-desemprego aparece como benefício "também atingido", sem proporção nem modalidade, e as duas fases não têm relação com o 0207 | PF, 1ª e 2ª fases (**TO**) | AT-60, AT-84; AF-56 |
| A-26 (nota) | Matriz poder × interesse | **CORRIGIDA** | A segunda auditoria lista a falha 26 como corrigida no resumo e como parcial na tabela. A v3 aplica uma regra única de quadrante e trata AT-69 e AT-88 (B-9, B-10) | — | 6.6 |
| A-27 (ressalva) | Frases categóricas sem rótulo | **CORRIGIDA** | Foi feita uma varredura nas fichas, no sumário e no diagrama. A lista completa está no Registro de mudanças, item 6 | — | 6.1; 6.3; 6.5 |
| A-28 (ressalva) | ACD "registra continuamente" | **CORRIGIDA** | A frase aparece sempre como "segundo S-17". O horário do 0207 agora tem fonte oficial (TO, v3); callback e abandono continuam como S-17 | Página CAIXA (**TO**); S-17 | AT-34; AF-24, AF-37 |
| **B-1** | Nome do arquivo da 1ª auditoria | **CORRIGIDA** | Neste espaço, a 1ª auditoria está salva como `B_auditoria.md` e corresponde ao `B_relatorio_auditoria_v1.md` do auditor (mesmas 32 falhas, 14/11/2026). A 2ª auditoria está salva como `B_auditoria_v2.md`. Os dois nomes são citados no cabeçalho | Arquivos do espaço de trabalho | Cabeçalho |
| **B-2** | "30 corrigidas e 2 defendidas" | **CORRIGIDA** | A v2 contou mudanças de rótulo como correção. A v3 reconhece o erro e recontou pelo critério estrito: **22 corrigidas, 1 defendida, 9 pendentes (texto saneado)** | Recontagem abaixo | Recontagem |
| **B-3** | "Fonte primária lida diretamente" ambíguo | **CORRIGIDA** | Seis níveis (DI, TO, IA, RNO, SN, NL) foram definidos e aplicados a cada fonte (6.9) e a cada AF (6.7). Conclusões sobre IMR, leiautes, quantidades e unidade de medida, que dependem de anexos ausentes, ficam "não demonstradas" | Convenções | Convenções; 6.7; 6.9 |
| **B-4** | Regras de confiança violadas | **CORRIGIDA** | Ver A-19. AT-69 deixou de ser ator (B-9). AT-23, AT-14 e AT-41 têm faixa de relação, e não mais A em bloco | — | 6.2 |
| **B-5** | "Único poder próprio" da CAIXA | **CORRIGIDA** | Nova redação: a CAIXA tem o **único poder contratual de bloqueio individual por indício** (5.3.23.1-3), reversível pelo MTE. Em separado, pode fazer **suspensão sistêmica** dos pagamentos se não houver repasse (5.8), "observando o Decreto 8.535". Os dois afetam a execução, e nenhum decide elegibilidade | C07 (**IA**) | 6.1 §2; AT-26 |
| **B-6** | URA do C11 vinculada ao 0207 sem prova | **CORRIGIDA** | Redação segura: "um contrato anterior (C11, abr/2021–abr/2026) remunerava, por tarifa unitária, um 'Canal de Telesserviços' de atendimento **exclusivamente eletrônico via URA** sobre parcelas e pagamentos do Seguro-Desemprego, comprovado por relatório de 'ligações recebidas'. A rubrica não consta do C07. O vínculo com o 0207 é **provável, não documentado**, e a alocação atual do custo é desconhecida". O texto não diz mais que a tarifa do C07 "não cobre" o custo | C11 (**IA**); C07 (**IA**) | 6.1 §3; AT-27, AT-28; AF-89, AF-106 |
| **B-7** | Dataprev "apenas por contrato" | **CORRIGIDA** | Redação: "nas normas examinadas (Lei 7.998; Lei 6.125; Decreto 12.764/2025) **não localizamos atribuição específica** à Dataprev no Seguro-Desemprego; o TCU a descreve como 'empresa estatal contratada'. Não foram examinados o Estatuto Social vigente (não localizado) nem normas de CNIS/eSocial" | Planalto (**TO/DI**); TCU (**SN** de S-07); Estatuto (**NL**) | 6.1 §1; AT-23; AF-04 |
| **B-8** | Escopo "T" | **CORRIGIDA** | "T" foi trocado por "**C07**" (modalidades expressamente cobertas pelo contrato), com pagamento e canal discriminados por modalidade. A BQ aparece como "F+BQ", anexa ao formal. A aresta AT-26 → AT-01 diz "paga (C07)". O 0207 tem uso pelo formal só segundo S-17 | C07 (**IA**) | Convenções; 6.2; diagrama |
| **B-9** | Unidade julgadora com poder A | **CORRIGIDA** | AT-69 virou **PI-69, papel institucional abstrato** ("julgar o recurso"), sem nota de existência, sem poder pontuado e fora da matriz. As unidades concretas que "recepcionam e analisam" recursos (Regimento SRTE) entram em AT-19 com poder M (O). A autoridade decisória formal está **não localizada** | Regimento SRTE (**TO**); Res. 957 art. 28 (**RNO**) | 6.2 (quadro PI); AT-19; 6.6 |
| **B-10** | Speedmais na matriz | **CORRIGIDA** | AT-88 saiu do mapa da URA, do diagrama e da matriz, e foi para o quadro "**Ecossistema CAIXA (vínculo com a URA não demonstrado)**", junto com AT-57 (ICOM) e AT-89 | Extrato DOU (**TO**) | 6.2 (quadro); 6.6 |
| **B-11** | Papel LGPD estendido do pagamento à URA | **CORRIGIDA** | O papel operador/controlador vale **só** para a "operacionalização de pagamentos" (C07, 5.3.24.2; C11, 15.2). Para o atendimento telefônico, a única fonte é o Aviso de Privacidade da CAIXA: cita "centrais telefônicas" e "Seguro-Desemprego", e não trata de gravação, prazo ou base legal. **Tensão nova:** a cl. 10.3 do C07 autoriza a CAIXA a tratar dados dos beneficiários "para fins de ofertas de serviços e produtos", finalidade típica de controlador (T-12) | C07 (**IA**); Aviso de Privacidade (**DI**) | AT-26, AT-78, AT-79; AF-93, AF-109, AF-110; T-12 |
| **B-12** | API de S-17 não corroborada | **CORRIGIDA** | Ver A-11. AF-41 vira "alegação de S-17 não verificada", e a aresta é "H" | Busca sem resultado | AF-41; diagrama |
| **B-13** | Datas do Defeso | **PENDENTE (texto saneado)** | A Lei 15.399, art. 2º, dá ao INSS os defesos até 31/10/2025, "inclusive os pendentes". Não trata de defeso que atravessa 31/10–01/11/2025, de pedido protocolado depois, nem de recurso, reemissão ou revisão do legado. O art. 3º remete as "normas de transição" ao CODEFAT. O art. 7º fixa a transição de autenticação até 31/10/2026 (já encerrada em 16/11/2026), e o art. 10 autoriza pagamento excepcional de defesos anteriores a 2026. **Falta:** Res. 1.027 e alterações. **Como obter:** DOU; LAI ao MTE | Lei 15.399 (**TO**); Res. 1.027 (**NL**) | AT-04, AT-22; AF-60, AF-97, AF-113; L-09 |
| **B-14** | Res. 957 e 1.027 só em reprodução | **PENDENTE (texto saneado)** | Toda conclusão que depende delas leva [PROV-R]: agente pagador designado, aferição automática, notificação digital, recurso, unidade julgadora, cautelar, 67 dias e Selic como receita do FAT. A Res. 1.027 está **NL**, e nada sobre notificação ou recurso do pescador é afirmado. **Como obter:** DOU em navegador humano; LAI | **RNO**; **NL** | Convenções; 6.1; AF-05 a AF-09, AF-90, AF-113; L-15 |
| **B-15** | "Benefício × conta" como matriz fechada | **PENDENTE (texto saneado)** | Ver A-15. É hipótese de enquadramento: uma mesma ligação pode envolver execução de política pública, conta, instrumento de pagamento e relação de consumo | NT CGU 989 (**DI**) | D-10; AF-51, AF-52, AF-108 |
| **B-16** | Equivalência da central 2492 | **PENDENTE (texto saneado)** | A existência do 2492 deixou de ser usada como resposta à barreira. A equivalência funcional não está demonstrada. **Como obter:** chamada de teste com TTY e com voz; LAI à CAIXA | Páginas CAIXA (**TO**) | AT-07, AT-77; T-13 |
| **C-1** | Conteúdo real e modalidade da URA | **PENDENTE** | **Avanços:** o horário e o escopo oficiais do 0207 foram lidos (TO), e a página **não nomeia o seguro-desemprego** ("PIS, Benefícios Sociais, FGTS e Cartão Social"); o C11 descreve uma URA exclusivamente eletrônica que informava a "situação das parcelas e pagamentos" do Seguro-Desemprego (sem número). **Falta:** menu, níveis, mensagens, autenticação, transbordo, callback. **Como obter:** chamada de teste documentada (data, hora, transcrição); LAI à CAIXA (roteiro FP128) | Página CAIXA (**TO**); C11 (**IA**); S-17 | AT-28; AF-24, AF-106; L-01 |
| **C-2** | Atribuição do ato administrativo | **PENDENTE** | **Avanço:** o Regimento SRTE atribui "recepcionar e analisar recursos" a Setores/Núcleos das SRTE, Gerências Regionais e Agências Regionais, e "cadastrar recursos" a núcleos de atendimento. "Analisar" pode não ser "decidir". Não localizados: autoridade decisória formal e delegação; quem autoriza os bloqueios da Análise de Riscos; quem pratica a cautelar do art. 23, § 4º. A Res. CODEFAT 1.029/2025 (gestão de riscos no FAT) é pista (SN). **Como obter:** Regimento da SPT; Portaria MTE consolidada nº 1/2025; LAI ao MTE | Regimento SRTE (**TO**); Res. 1.029 (**SN**) | PI-69; AT-19, AT-37; AF-07, AF-107, AF-112; L-07, L-11 |
| **C-3** | Natureza jurídica do atendimento | **PENDENTE** | Decreto 13.135 (TO): consumo, sem "serviço público". NT CGU 989 (DI): silente sobre demanda mista. A matriz "benefício × conta" é hipótese. **Como obter:** manifestação da Senacon, do BC ou da CGU; jurisprudência | ver A-1, A-15 | D-10; L-08 |
| **C-4** | Contrato de atendimento | **PENDENTE (texto saneado)** | O C11 integral define a rubrica (ver A-13). O C07 prevê atendimento aos bloqueados (5.3.23.5, igual ao 7.1.23.5 do C11) e admite subcontratar "atendimento ao público" (4.6.1.1), sem remuneração própria. **Falta:** anexos do C07, ETP 2/2026, quantidades executadas no C11 | C11, C07 (**IA**) | AF-89, AF-92, AF-106; L-05, L-18 |
| **C-5** | Dados e integração; "vencimento" | **PENDENTE** | Os contratos documentam lotes e retorno diário. Não há consumidor identificado do DaaS nem confirmação de API da CAIXA. "Vencimento" (C07, 5.3.17.1) segue sem definição. **Como obter:** leiautes dos Anexos I–IV do C07; ACT MTE–CAIXA; LAI | C07, C11, D20 (**IA**) | AF-11, AF-41, AF-91, AF-100; L-06 |
| **C-6** | Privacidade do atendimento telefônico | **PENDENTE (texto saneado)** | Ver B-11. Não localizados: política de gravação e de retenção, mensagem de aviso de gravação no 0207, autenticação na URA, RIPD do MTE. **Como obter:** LAI ao Encarregado da CAIXA; chamada de teste | Aviso de Privacidade (**DI**); C07 (**IA**) | AT-78, AT-79; AF-93, AF-94, AF-109, AF-110; L-17 |
| **C-7** | Seguro-Defeso | **PENDENTE** | Ver A-8 e B-13. As bases biométricas aparecem só como "bases de dados governamentais" (Lei 15.399, art. 7º). A menção a TSE e CNH (Lei 10.779, art. 1º, § 10) é paráfrase da ferramenta, sem transcrição | Lei 15.399 (**TO**) | AT-91; AF-97 |
| **C-8** | Estatísticas e "250 mil/dia" | **PENDENTE (texto saneado)** | **Origem do 250 mil esclarecida:** é a **expectativa de demanda** anunciada no lançamento do 0207, em 02/10/2012, para o canal inteiro (PIS, seguro-desemprego, FGTS, Cartão Social). Não é capacidade atual. S-17 a reapresenta como "dimensionado para suportar", sem fonte. Chamadas, recontato, duração, abandono e FCR continuam só em S-17. **Como obter:** LAI à CAIXA (painel URA; ACD) | JurisWay reproduzindo a Agência Brasil (**DI**, reprodução secundária); S-17 | AF-28, AF-32; L-02 |
| **C-9** | Evidência de fraude e relação com o 0207 | **PENDENTE (texto saneado)** | As duas fases da Farra Brasil 14 foram lidas (TO). A PF descreve cooptação de empregados da CAIXA e de lotéricas para acesso a contas CAIXA Tem; seguro-desemprego e FGTS são "também" atingidos. **Não há** proporção, modalidade nem menção a 0800, URA ou telefone. Foi acrescentado AT-89. **Como obter:** LAI à PF ou à CAIXA; inquérito ou denúncia, quando públicos | PF (**TO**) | AT-60, AT-84, AT-89; AF-56 |
| **C-10** | Rastreabilidade de versão | **CORRIGIDA** | O **Anexo de rastreabilidade** lista os 11 cadernos por caminho (v1, v2, v3), as AF e seções que dependem de cada um, e as buscas sem resultado, com termos, sites e datas | Arquivos do espaço de trabalho | Anexo |

### Recontagem honesta das 32 falhas da primeira auditoria

A v2 declarou "30 corrigidas e 2 defendidas". **A contagem estava errada (B-2):** tratou como correção casos em que só o rótulo mudou para "pendente", em que a norma primária não foi lida ou em que a fonte não foi aberta. A v3 aplica o critério estrito da segunda auditoria. "Corrigida" quer dizer que o problema específico foi resolvido no texto, e não que o assunto está comprovado.

| Situação na v3 | Falhas | Quantidade |
|---|---|---|
| **Corrigidas** (problema específico resolvido no texto) | 2, 3, 4, 5, 9, 10, 11, 12, 14, 17, 18, 19, 21, 22, 23, 24, 26, 27, 28, 29, 31, 32 | **22** |
| **Defendidas** | 7 | **1** |
| **Pendentes (texto saneado)**: redação corrigida, fato sem confirmação | 1, 6, 8, 13, 15, 16, 20, 25, 30 | **9** |
| **Total** | | **32** |

**Ressalva sobre as 22 corrigidas.** Em quatro delas (4, 5, 12 e 31), a redação está corrigida, mas parte do conteúdo depende da Res. 957, lida só em reprodução. Essas partes continuam como **conclusão provisória** [PROV-R], e não como fato jurídico confirmado (B-14).

**Itens novos da segunda auditoria (B-1 a B-16):**
- **12 corrigidos:** B-1 a B-12;
- **4 pendentes com texto saneado:** B-13 a B-16.

**Pontos abertos (C-1 a C-10):**
- **1 corrigido:** C-10;
- **9 pendentes:** C-1 a C-9. Destes, quatro têm texto saneado (C-4, C-6, C-8 e C-9) e cinco ganharam evidência nova sem fechamento (C-1, C-2, C-3, C-5 e C-7).

### Registro de mudanças v2 → v3

**1. Atores acrescentados (4):**

| ID | Ator | Fonte |
|---|---|---|
| AT-89 | CAIXA – Centralizadora Nacional de Segurança e Prevenção à Fraude | PF, 2ª fase; vai para o quadro de ecossistema |
| AT-90 | Prestadores de autenticação/validação não nomeados | Aviso de Privacidade CAIXA |
| AT-91 | Bases biométricas governamentais do Seguro-Defeso | Lei 15.399, art. 7º |
| AT-92 | MTE – Setor de Suporte à Central de Atendimento Telefônico | Regimento SRTE, art. 30 |

**2. Atores reclassificados, movidos ou redefinidos:**

| ID | Mudança |
|---|---|
| AT-69 → PI-69 | Vira papel institucional abstrato, fora da matriz |
| AT-19 | Passa a ser "SRTE e unidades descentralizadas", que recepcionam e analisam recursos pelo Regimento |
| AT-88 (Speedmais) e AT-57 (ICOM) | Movidos para o quadro "Ecossistema CAIXA (vínculo com a URA não demonstrado)" |
| AT-26 | Poder redescrito (B-5); escopo "C07"; LGPD restrita ao pagamento; interesse comercial (cl. 10.3) acrescentado |
| AT-27 e AT-28 | Rubrica C11 descrita como URA exclusivamente eletrônica; vínculo com o 0207 provável, não documentado |
| AT-23 | "Nas normas examinadas não localizamos atribuição específica" |
| AT-60 | Escopo "contas CAIXA Tem" |
| AT-77 | De snippet para trecho oficial; equivalência não demonstrada |
| AT-78 e AT-79 | Papel LGPD limitado |

**3. Afirmações:**
- **Novas:** AF-106 a AF-113.
- **Corrigidas:** AF-03, AF-04, AF-05, AF-06, AF-07, AF-12, AF-24, AF-27, AF-28, AF-41, AF-50, AF-51, AF-52, AF-56, AF-60, AF-64, AF-89, AF-91, AF-93, AF-94, AF-97, AF-101.
- **Rebaixadas por leitura v1:** AF-13, AF-17, AF-68.
- Nenhuma foi renumerada. O AF-78 continua reservado.

**4. Convenções:**
- seis níveis de leitura;
- [PROV-R] no lugar de [FATO-R];
- papel "PI";
- escopo "C07" no lugar de "T";
- coluna Rel. como faixa mín–máx;
- regra única de quadrante na matriz.

**5. Correções de números e datas:**
- **R$ 0,53** como preço original do item URA no C11;
- "250 mil/dia" como expectativa de 2012;
- horário humano do 0207 de 8h–21h, e não as 8h–22h de 2012;
- 83% rural como C16A;
- fim da transição de autenticação do Defeso (31/10/2026), já ocorrido na data desta síntese.

**6. Varredura de frases categóricas (A-27).** Cada frase da v2 foi trocada pela redação da v3:

| Frase da v2 | Redação da v3 |
|---|---|
| "a CAIXA executa e informa; o único poder próprio dela é cautelar e contratual" (6.1) | Ver 6.1 §2 |
| Título da ficha AT-26, "executa, informa e só cautela" | "paga as modalidades do C07, informa e bloqueia por indício" |
| Título da ficha AT-01, "maior público, mediador involuntário" | "maior público documentado; 'mediador' é interpretação" |
| Título das fichas AT-36/37, "onde o 'decidir' vira processamento" | "aferição automática [PROV-R] e bloqueio com autorização não documentada" |
| Título da ficha AT-48, "audita o MTE e o canal digital, não a URA" | "nas partes lidas, audita o MTE e o canal digital" |
| "O 0800 726 0207 [...] é o canal oficial da CAIXA para consultar a parcela" (6.1) | Qualificada pelo escopo atual da página e pelo FAQ lido só na v1 |
| Diagrama: "paga" | "paga (C07)" |
| Diagrama: "Speedmais" | Removida |
| Sumário: "operado pela Dataprev com base apenas em contrato" | Ver B-7 |
| "esse item desapareceu" | "a rubrica não consta do C07 examinado" |

**7. Estrutura:**
- Anexo de rastreabilidade novo;
- quadro de ecossistema CAIXA;
- quadro de papéis institucionais;
- tensões novas T-12 (LGPD × ofertas) e T-13 (acessibilidade × equivalência);
- lacuna nova L-23.

---

## Método da v3

### Tipo de fonte (autoridade), independente do nível de leitura

| Tipo | Descrição |
|---|---|
| 1 | **Primária oficial**: norma no Planalto, DOU, BCB ou reprodução oficial do DOU (Biblioteca Digital do MJSP); página oficial do órgão; compilação publicada pelo próprio órgão (por exemplo, o Regimento SRTE no gov.br). O Planalto "não substitui o texto publicado no DOU" |
| 2 | **Controle**: acórdão, voto ou notícia oficial do TCU; release da PF; decisão da CMRI; documento judicial |
| 3 | **Compras**: contrato, apostilamento, extrato oficial |
| 4 | **Acadêmica ou técnica**: S-17, IJSN, Cetic.br. O Cetic.br é primário para os próprios dados |
| 5 | **Imprensa** |
| 6 | **Relato, blog ou agregador** |

A reprodução não oficial de norma tem conteúdo normativo, mas o nível de leitura dela é sempre **RNO**.

### Regras de confiança (recalibradas, B-4 e A-19)

**Três confianças por ator:**
- **Ex.**: o ator existe;
- **Pap.**: o ator faz o que a linha descreve;
- **Rel.**: as interações listadas existem.

**A** exige fonte de **tipo 1–3** em nível **DI, TO ou IA** (só para o corpo do instrumento) que **afirme expressamente o ponto**. Três limites:
- **Ator composto** (vários órgãos, unidades ou sistemas numa linha) só recebe A se a fonte afirma o ponto **para cada componente**. Caso contrário, o teto é M.
- **Relação agregada:** a coluna Rel. é uma **faixa mín–máx** entre as relações listadas, e nenhuma lista de relações recebe um "A" único. A confiança de cada relação está na tabela de arestas (6.5).
- **Tetos:** RNO, SN de página oficial e leitura v1 não reaberta têm teto **M**; S-17, imprensa isolada, documento não lido, inferência de mais de um passo e hipótese têm teto **B**.

**M** cabe em três situações: os casos com teto M; duas ou mais fontes de tipo 4 ou 5 convergentes; inferência direta e curta a partir de fonte A.

**B** cabe nos demais casos.

**Escopo e nível por afirmação.** Cada AF traz escopo (código da tabela de Convenções), fonte e data, **nível de leitura** e confiança.

### Bloqueios e meios de acesso (16/11/2026)

- **in.gov.br:** "socket hang up" para a busca do DOU, o texto da Res. 957 e a URL presumida da Res. 1.027.
- **Espelho do DOU no TSE** (sintse.tse.jus.br): HTTP 403.
- **portalfat.mte.gov.br/codefat/resolucoes-2/:** HTTP 404.
- **TCU:** o WAF bloqueou o inteiro teor dos Acórdãos 1621/2026 e 135/2024 (v2).
- **STJ (Súmula 297):** HTTP 403 (v2).
- **Página gov.br do doméstico:** HTTP 404 (v2).
- **Notícia do MTE sobre a Labor Fictus:** exige login (v2).
- **Páginas da caixa.gov.br:** na v2, a ferramenta de leitura web caiu em *redirect loop*. Na v3, as páginas foram obtidas com **cliente HTTP comum** (curl, com cookie de sessão e User-Agent de navegador). São páginas públicas e responderam HTTP 200. Não houve contorno de autenticação nem de bloqueio de acesso, apenas a troca de cliente para uma página aberta. Páginas obtidas assim: Atendimento, Acessibilidade, Libras, Aviso de Privacidade e Acesso ao CAIXA Tem. O FAQ do seguro-desemprego (S-15) **não** foi reaberto.
- **Limite da ferramenta de leitura web:** devolve só trechos literais curtos de normas longas (Planalto, MJSP). Por isso esses textos estão em **TO**, salvo quando o documento foi baixado e extraído por inteiro.

Nenhum bloqueio foi contornado por meios não públicos.

---

## 6.1 Sumário executivo

**1. A decisão está repartida em camadas, e um dos elos é papel sem titular localizado.**

| Camada | Quem | Base (nível de leitura) |
|---|---|---|
| Titularidade normativa | CODEFAT: "gerir o FAT e deliberar" | Lei 7.998, art. 19 (**DI**, [Planalto](https://www.planalto.gov.br/ccivil_03/leis/l7998.htm)) |
| Coordenação de habilitação, concessão e pagamento | DGB/SPT/MTE | Decreto 12.764/2025, art. 25, II (TO) |
| Aferição dos requisitos | "Sistema seguro-desemprego", "de forma automática" | Res. 957, art. 4º, § 1º [PROV-R] |
| Operação do sistema | Dataprev, pelo Contrato 20/2024 | D20 (IA) |
| Julgamento do recurso | **PI-69: papel institucional sem titular localizado** | Res. 957, art. 28 [PROV-R]; Regimento SRTE (TO) |

- **Dataprev:** nas normas examinadas, **não localizamos atribuição específica** a ela no Seguro-Desemprego. O TCU a descreve como "empresa estatal contratada para a execução dos processamentos" (snippet de S-07).
- **Recurso:** pela reprodução da Res. 957, ele é julgado "em única instância pela Secretaria de Trabalho do Ministério do Trabalho e Previdência", unidade que não existe na estrutura atual. O Regimento Interno das SRTE atribui a unidades regionais do MTE a tarefa de "recepcionar e analisar recursos contra indeferimento" ([MTE](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/institucional/regimento-interno/00_ri-das-srte_alterado-pela-portaria-1748-de-13-de-outubro-de-2025_atual.pdf)). Quem **decide** formalmente não foi localizado.
- **Imputação dos atos:** que os atos sejam imputados ao MTE é **[INFERÊNCIA]** jurídica, e não ato identificado.
- **Evidências:** AF-01 a AF-04, AF-06, AF-07, AF-107.

**2. A CAIXA paga as modalidades do C07, informa e bloqueia por indício. Não decide o direito.**
- **Pagamento:** a CAIXA paga as quatro modalidades expressamente cobertas pelo Contrato 07/2026: Formal com Bolsa Qualificação, Pescador, Doméstico e Resgatado (IA, [C07](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/072026completo.pdf)). A Res. 957 a designa agente pagador [PROV-R]. A lei fala em "Bancos Oficiais Federais", no plural.
- **Poder sobre a execução:** a CAIXA tem o **único poder contratual de bloqueio individual por indício**. É cautelar, comunicado ao MTE, que "poderá, a qualquer tempo, solicitar o não bloqueio ou desbloqueio" (5.3.23.1-3).
- **Poder distinto:** a **suspensão sistêmica** dos pagamentos quando não há repasse, "observando o disposto no Decreto nº 8.535" (5.8). Afeta o cidadão, mas não decide elegibilidade.
- **Atendimento:** responde pelo "atendimento a beneficiários que tenham seus benefícios eventualmente bloqueados" (5.3.23.5, igual ao 7.1.23.5 do C11). O MTE tem "total responsabilidade" pelos bloqueios que pede (5.3.23.8).
- **Uso do 0207 por modalidade:** só tem fonte para o formal, e essa fonte é S-17.
- **[INTERPRETAÇÃO], limitada ao corpus contratual:** a obrigação de atender vem sem o poder de resolver o que não é dela. A frequência disso não está medida.
- **Evidências:** AF-08, AF-10, AF-12.

**3. A remuneração do atendimento eletrônico mudou de instrumento em abril de 2026, e não se sabe para onde foi o custo.**
- **Contrato 11/2021** (abr/2021–abr/2026): remunerava, por tarifa unitária, um "Canal de Telesserviços" de atendimento **exclusivamente eletrônico via URA**, que "disponibiliza informações sobre a situação das parcelas e pagamentos do Programa Seguro-Desemprego". A comprovação era um relatório mensal das "ligações recebidas" (Projeto Básico, 7.1.8.20–21).
- **Preço:** R$ 0,53 na assinatura (cl. 3.1, f), R$ 0,68 no 4º reajuste e R$ 0,71 a partir de 16/12/2025. Os 48.974.350 atendimentos dos apostilamentos são **projeção** para 60 meses.
- **O que o C11 não diz:** não nomeia o número telefônico, e o atendimento **humano** não era remunerado por essa rubrica.
- **Contrato 07/2026:** não tem essa rubrica. O item único é "Pagamento de Parcelas", a R$ 2,25 (170.366.759 parcelas; R$ 383.325.207,75; de 16/04/2026 a 16/04/2031).
- **Vínculo com o 0207:** **provável, não documentado**.
- **Custo atual:** a alocação do custo do atendimento é **desconhecida** (ETP 2/2026 não obtido).
- **Evidências:** AF-10, AF-89, AF-106.

**4. Os dados fluem por arquivo nos contratos. A API citada por S-17 não foi corroborada.**
- **Lotes:** C07 e C11 descrevem lotes semanais e movimento diário liquidado. O D20 fixa o envio "até as 06:00 horas da manhã de domingo".
- **API:** o D20 contém um serviço de API (DaaS) sem consumidor identificado. S-17 afirma que a CAIXA "já consome APIs internas e externas no canal URA" (SIISO → SISDE), mas **é alegação de fonte única não verificada**.
- **Busca de corroboração:** nada encontrado em fontes públicas, no Conecta gov.br nem nos contratos.
- **Evidências:** AF-11, AF-41, AF-88, AF-100.

**5. Os canais estão separados por função. O escopo oficial do 0207 não nomeia mais o seguro-desemprego.**
- **Página oficial da CAIXA**, lida em 16/11/2026 (TO, [CAIXA](https://www.caixa.gov.br/atendimento/Paginas/default.aspx)): o 0800 726 0207 faz "Atendimento referente a PIS, Benefícios Sociais, FGTS e Cartão Social". Atendimento eletrônico 24h por dia, 7 dias por semana; humano de segunda a sexta, 8h–21h, e aos sábados, 10h–16h.
- **Em 2012**, no lançamento, o seguro-desemprego era citado expressamente.
- **Base atual da ligação com o seguro-desemprego:**
  - o FAQ da CAIXA, lido só na v1;
  - a leitura de "Benefícios Sociais";
  - o C11, que descreve uma URA do Seguro-Desemprego sem dar o número.
- **158 do MTE:** orientação e agendamento do presencial.
- **Requerimento e recurso:** gov.br, CTPS Digital ou presencial.
- **Evidências:** AF-23 a AF-25, AF-28, AF-29.

**6. A caixa-preta da URA continua sendo fonte única.**
- **Itens em causa:** menu DTMF, CPF digitado, N1/N2, SISDE/SIISO, códigos B1/B5/B6, volumes.
- **Volumes, segundo S-17** (painel corporativo URA, 01/10–29/12/2025, extraído em 21/04/2026; sem confirmação independente):
  - 670.685 chamadas;
  - 81.244 repetidas pelo mesmo CPF no mesmo dia (12,11%);
  - duração média de 49,4 s.
- **Contradição em S-17:** diz que a URA dá "status do benefício, pendências e orientações" e também "sem detalhamento de status, motivo ou ação".
- **Ponto a favor da primeira leitura:** o C11 confirma, para o período do contrato, uma URA que informava a "situação das parcelas e pagamentos". Isso apoia "status da parcela", mas não "motivo".
- **Evidências:** AF-30 a AF-40, AF-99, AF-106.

**7. Quem opera o canal não está identificado.**
- **Atendimento humano:** a contratada do 0207 é desconhecida.
- **C07:** admite subcontratar "atendimento ao público" (4.6.1.1).
- **Speedmais:** o contrato CAIXA–Speedmais (multi-sites) não cita o 0207 e foi para o ecossistema CAIXA, fora do mapa da URA.
- **Tecnologia:** telecom, plataforma, ASR/TTS, CRM e gravação **não localizados**.
- **Evidências:** AF-42, AF-43, AF-49, AF-92.

**8. O novo SAC tem parâmetros claros, mas a incidência sobre o 0207 continua pendente.**
- **O que o Decreto 13.135/2026 exige** (vigente desde ~02/11/2026):
  - 80% das chamadas em até 20 s e o restante em até 300 s;
  - atendimento humano das 8h às 20h, sete dias por semana;
  - retorno em até 300 s em interrupção acidental;
  - no máximo cinco níveis para finalizar a demanda;
  - acessibilidade "de forma ampla", com regras delegadas ao regulador (art. 10, parágrafo único).
- **Alcance:** o decreto vale "nas relações de consumo" e para duas classes de fornecedores. Não menciona serviço público nem benefício ([MJSP](https://bibliotecadigital.mj.gov.br/bitstream/1/17722/1/DEC_PR_2026_13135.html)).
- **Nenhuma conformidade ou desconformidade é afirmada.**
- **Evidências:** AF-50, AF-51, AF-101.

**9. Controle e repressão: nas partes lidas, nenhum ato mira a URA.**
- **TCU**, nas partes lidas:
  - Acórdão 1621/2026, sobre o canal digital do formal;
  - Acórdão 1114/2025, que dá acesso ao DataLake em 10 dias;
  - Acórdão 135/2024, com indícios acima de R$ 1 bi.
- **PF**, Farra Brasil 14 (duas fases): investiga cooptação de empregados da CAIXA e de lotéricas para acessar contas sociais do CAIXA Tem. Atuou em conjunto com a "Centralizadora Nacional de Segurança e Prevenção à Fraude" da CAIXA. O seguro-desemprego é benefício "também" atingido, sem proporção e sem relação com o 0207.
- **Evidências:** AF-20 a AF-22, AF-56.

**10. Privacidade: o papel LGPD documentado é o do pagamento, não o do atendimento.**
- **C07 e C11:** a CAIXA é "OPERADOR" e o MTE "CONTROLADOR" só para a "operacionalização de pagamentos".
- **Tensão no próprio C07:** a cl. 10.3 permite à CAIXA tratar dados dos beneficiários "para fins de ofertas de serviços e produtos".
- **Atendimento telefônico:** o Aviso de Privacidade da CAIXA inclui "centrais telefônicas" e o "Seguro-Desemprego" entre as finalidades, mas não fala de gravação, prazo de guarda específico nem base legal ([CAIXA](https://www.caixa.gov.br/privacidade/aviso-de-privacidade/Paginas/default.aspx)).
- **Evidências:** AF-93, AF-109, AF-110.

**11. Maiores incertezas:**
- autoridade decisória do recurso e fluxo de autorização dos bloqueios;
- texto oficial e vigência da Res. 957 e da Res. 1.027;
- incidência do Decreto 13.135;
- conteúdo real e autenticação da URA;
- contratada e fornecedores do canal;
- vínculo do item URA do C11 com o 0207 e custo atual;
- casos-limite do Defeso;
- equivalência da central 0800 726 2492;
- inteiro teor dos Acórdãos 1621/2026 e 135/2024.

---

## 6.2 Inventário de atores

**Legenda:**
- **Escopo:** ver Convenções.
- **Papel:** D, E, I; "—" = nenhum.
- **Poder** (avaliação preliminar dos pesquisadores, ver 6.6): A/M/B, com a dimensão: N = normativo; O = operacional; C = coercitivo; V = veto.
- **Int. URA:** interesse no atendimento pela URA.
- **Ex., Pap., Rel.:** confiança, conforme o Método. Rel. é uma faixa mín–máx entre as relações listadas.
- **(composto):** a linha agrega vários órgãos, unidades ou sistemas.
- **Nível:** o nível de leitura dominante das AF citadas.

| ID | Ator | Tipo | Camada | Escopo | Papel no serviço (D/E/I) | Interesses | Poder | Int. URA | Interage com | AF (nível) | Ex. | Pap. | Rel. |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AT-01 | Trabalhador formal requerente/beneficiário | Pessoa/papel | Linha de frente | F | E: requer no gov.br, na CTPS Digital ou presencialmente; recorre no gov.br, na CTPS, nas SRTE ou no SINE; consulta a CAIXA (0207 pelo FAQ v1; apps) e o 158 (orientação). — D | Receber no prazo; saber status, motivo e próximo passo | B | A | AT-14, AT-19, AT-21, AT-26, AT-28, AT-41, AT-76 | AF-23–25, AF-75 (TO; v1) | A | A | B–A |
| AT-02 | Empregado doméstico | Pessoa/papel | Linha de frente | D | E: requer por serviço gov.br próprio (HTTP 404 em 16/11/2026); recurso admitido no gov.br; pago pela CAIXA (C07) | Idem AT-01 | B | M | AT-12, AT-14, AT-26 | AF-10, AF-65, AF-98 (IA; TO; SN) | A | M | B–A |
| AT-03 | Trabalhador resgatado | Pessoa/papel | Linha de frente | R | E: requer pelo gov.br/CTPS [FATO-SN]; resgate comprovado pela fiscalização [PROV-R/secundário]; pago pela CAIXA (C07) | Proteção imediata | B | M | AT-14, AT-26, AT-86 | AF-10, AF-63, AF-105 (IA; RNO) | A | M | B–A |
| AT-04 | Pescador artesanal (seguro-defeso) | Pessoa/papel | Linha de frente | P | E: requer na CTPS Digital, no Emprega Brasil ou em posto do MTE (defesos desde 1º/11/2025); legado no INSS (defesos até 31/10/2025, inclusive pendentes); depende de RGP, biometria e CadÚnico. Recurso e notificação: **não verificados** (Res. 1.027 NL) | Receber no defeso; saber qual órgão responde | B | B (sem vínculo com a URA) | AT-14, AT-22, AT-26, AT-71–75, AT-91 | AF-60, AF-96, AF-97 (TO) | A | A | B–A |
| AT-05 | Beneficiário da Bolsa Qualificação | Pessoa/papel | Linha de frente | F+BQ | Pago como "Formal com Bolsa Qualificação" (C07); requerimento e canal não verificados | Receber durante o curso | B | B | AT-14, AT-26 | AF-10 (IA) | A | B | B–A |
| AT-06 | Pessoa idosa ou excluída digitalmente | Pessoa/papel (vulnerável) | Linha de frente | Transversal | — D/E. Contexto: ~28 mi de não usuários de internet, 16 mi com 60 anos ou mais. Dependência da URA **não medida** | Ser atendida sem internet | B | A [HIPÓTESE] | AT-10, AT-28, AT-44 | AF-64 (DI) | A (grupo) | B | B |
| AT-07 | Pessoa surda (Libras), com deficiência auditiva ou de fala | Pessoa/papel (vulnerável) | Linha de frente | Transversal | — D/E. A CAIXA publica a central 0800 726 2492 (TO) e Libras/ICOM para SAC e rede física (TO), **sem menção ao 0207**. Equivalência funcional não demonstrada. Barreira do menu falado: [HIPÓTESE] | Canal remoto acessível e equivalente | B | A [HIPÓTESE] | AT-28, AT-44, AT-57, AT-77 | AF-27 (TO) | A | M | B |
| AT-08 | Migrante, refugiado ou pessoa com barreira de idioma | Pessoa/papel (vulnerável) | Linha de frente | F | — D/E. Barreiras na URA: [HIPÓTESE] | Entender bloqueios cadastrais | B | M | AT-14, AT-28 | AF-81 (v1) | M | B | B |
| AT-09 | Morador rural ou remoto | Pessoa/papel (vulnerável) | Linha de frente | Transversal | — D/E. Contexto: segundo a TIC Domicílios 2025 (C16A), 83% dos **usuários de Internet** (10 anos ou mais) em área rural acessaram a rede só pelo celular. Não mede uso da URA | Acesso sem deslocamento | B | M [HIPÓTESE] | AT-28, AT-44 | AF-64 (DI) | A (grupo) | B | B |
| AT-10 | Intermediário familiar ou informal | Ator indireto | Ecossistema externo | Transversal | E (por terceiros): 18% fizeram serviço gov.br para outra pessoa; ligar à URA por alguém é [HIPÓTESE] | Ajudar; às vezes vetor de fraude | B | M | AT-01, AT-06, AT-28 | AF-64, AF-80 (DI; —) | A | M | B |
| AT-11 | Empregador PJ, RH e contador | Ator indireto | Ecossistema externo | F | E: comunica a dispensa no Empregador Web e no eSocial; duplicidade associada pelo TCU a bloqueios e recursos | Cumprir a obrigação | M (O) | B | AT-38, AT-40 | AF-22, AF-65 (TO; RNO) | A | A | M–A |
| AT-12 | Empregador doméstico | Ator indireto | Ecossistema externo | D | E: CPF e datas do vínculo pedidos no requerimento [FATO-SN] | Cumprir a obrigação | B | B | AT-02, AT-40 | AF-65 (SN) | A | M | B–M |
| AT-13 | Congresso Nacional | Organização pública | Governança | Prog. | D (lei): Lei 7.998; Lei 15.399/2026; PDL 569/2026 (sustar partes da Res. 1.027) | Controle político | A (N, V) | B | AT-16, AT-48 | AF-03, AF-97 (DI; TO) | A | A | M–A |
| AT-14 | MTE – SPT / DGB / CG do Seguro-Desemprego, Abono e Identificação Profissional | Organização pública (composto) | Governança | Prog. (P desde 1º/11/2025) | **D**: o DGB coordena habilitação, concessão e pagamento (decreto); os atos se imputam ao órgão [INFERÊNCIA]. **E**: área gestora do SD Transacional e do BGSD (D20); gere o C07 (lotes, SIRCA, pedidos de bloqueio e desbloqueio); o Secretário da SPT é a instância da glosa (C07, 7.39). **I**: gov.br, 158 | Cobertura, antifraude, custo, resposta ao TCU | A (N, O, V) | M | AT-15, AT-16, AT-19, AT-23, AT-26, AT-36, AT-48, AT-71, AT-87 | AF-01, AF-12, AF-16, AF-22, AF-102 (TO; IA) | A | M | B–A |
| AT-15 | MTE – Secretário-Executivo e Diretor de Logística, Orçamento e Contabilidade (signatários) | Organização pública (composto) | Governança | C07; D20 | E (ato contratual): assinam o C07 e o D20 "consoante subdelegação" da Portaria MTE 635/2023 | Regularidade contratual | M (O, V contratual) | B | AT-23, AT-26 | AF-10, AF-16 (IA) | A | A | A |
| AT-16 | CODEFAT | Conselho tripartite | Governança | Prog. | **D** (norma): gere o FAT e delibera; fixa prazos de processamento com objetivo de 30 dias (art. 19, XIV, DI); Res. 957 e alterações [PROV-R]; Res. 1.027 (NL); normas de transição do Defeso (Lei 15.399, art. 3º) | Sustentabilidade do FAT | A (N) | B | AT-13, AT-14, AT-17 | AF-03, AF-05 (DI; RNO) | A | A | M–A |
| AT-17 | FAT e Departamento de Gestão de Fundos (SPT) | Fundo e unidade (composto) | Governança | Prog.; C07 | E: recursos "transferidos pelo FAT ao agente pagador" [PROV-R]; recebe a Selic do saldo (C07, 5.11, IA) e os não pagos; o DGF executa a Secretaria-Executiva do CODEFAT (decreto, TO) | Equilíbrio financeiro | M (O) | B | AT-16, AT-26 | AF-02, AF-08, AF-90 (TO; RNO; IA) | A | M | M–A |
| AT-18 | Técnico de back-office do MTE | Pessoa/papel | Bastidores | F | E: trata o bloqueio B6 e contestações (segundo S-17) | Fila de análise | M (O) | B | AT-14, AT-36 | AF-33 (S17) | M | B | B |
| AT-19 | SRTE e unidades descentralizadas (Setores/Núcleos de Identificação do Trabalhador, Registro Profissional e Benefícios; Gerências Regionais I e II; Agências Regionais) | Unidades públicas (composto) | Linha de frente | F, D | **E**: "recepcionar e analisar recursos contra indeferimento da concessão do benefício do seguro-desemprego" (Regimento SRTE, arts. 27, VIII; 32, XV; 33, XIV; 36, XII); habilitação (32, XIV; 7º, XII); núcleos de atendimento "cadastrar recursos" (7º, XI; 8º, XVIII); atendimento agendado pelo 158. **D formal: não localizada** (ver PI-69) | Atender o público presencial; prazo de análise | M (O) | B | AT-01, AT-14, AT-21 | AF-75, AF-107 (TO) | A | A (análise) | M–A |
| AT-20 | SINE / Postos de Atendimento ao Trabalhador | Rede estadual e municipal (composto) | Linha de frente | F, D | E: recurso presencial (gov.br; Res. 957 art. 27, § 1º [PROV-R]); seus atendentes estão no achado de base de conhecimento do 1621/2026 (notícia) | Atendimento local | M (O) | B | AT-01, AT-14, AT-70 | AF-22, AF-75 (TO) | A | M | B–M |
| AT-21 | Central 158 (MTE) | Canal público | Linha de frente | F, D (outras não verificadas) | I: "dúvidas, reclamações ou sugestões"; agendamento do presencial. Não protocola requerimento nem recurso em fonte oficial. Operador e horário: não localizados. Unidade de acompanhamento: AT-92 | Desafogar o presencial | B (O) | B | AT-01, AT-14, AT-19, AT-92 | AF-23, AF-29 (TO) | A | A | M–A |
| AT-22 | INSS | Autarquia | Governança/Retaguarda | P (defesos até 31/10/2025) | **D/E**: "receber e processar os requerimentos, habilitar os beneficiários e apurar irregularidades" dos defesos até 31/10/2025, inclusive pendentes (Lei 15.399, art. 2º). Recurso, reemissão e revisão do legado: **a lei não trata** | Encerrar o legado | M (N, O no legado) | B | AT-04, AT-14 | AF-60, AF-97 (TO) | A | A | M–A |
| AT-23 | Dataprev | Empresa pública | Retaguarda | Prog. (D20) | **E**: opera SD Transacional, BGSD, Análise de Riscos, CTPS Digital e Plataforma de Atendimento (D20); envia lotes semanais à CAIXA. **Nas normas examinadas não localizamos atribuição específica**; o TCU a descreve como "empresa estatal contratada" (SN) | Cumprir o SLA; manter o contrato | A (O) | B | AT-14, AT-15, AT-24, AT-26, AT-36, AT-37, AT-39, AT-68 | AF-04, AF-16, AF-19 (IA; DI) | A | A | M–A |
| AT-24 | Serpro | Empresa pública | Retaguarda | F | E: data lake do eSocial transformado pela Dataprev em "eSocial Negócio" (TCU) | Operar o eSocial | M (O) | B | AT-23, AT-40 | AF-19 (DI) | A | A | A |
| AT-25 | Receita Federal (base CPF) | Órgão público | Retaguarda | C07 | Base que o sistema da CAIXA "poderá" usar no batimento; forma de acesso não documentada | Integridade cadastral | M (O) | B | AT-26 | AF-87 (IA) | A | M | B–M |
| AT-26 | CAIXA – agente pagador (Superintendência Nacional de Benefícios Sociais) | Empresa pública | Governança/Bastidores | **C07 (F+BQ, P, D, R)** para pagamento; atendimento URA: F segundo S-17, demais não verificadas | **E**: paga; abre a Poupança Social Digital; fecha lotes; devolve não pagos; envia o movimento diário liquidado; comunica indícios à PF; atende os bloqueados (5.3.23.5). **Poder contratual:** único poder de bloqueio individual por indício (5.3.23), reversível pelo MTE; em separado, suspensão sistêmica dos pagamentos sem repasse (5.8). — D sobre o direito. **I**: 0207, apps, rede. **LGPD:** "operador" só para a operacionalização de pagamentos | Tarifa de R$ 2,25 por parcela; risco jurídico e reputacional; antifraude; **ofertas de produtos aos beneficiários (cl. 10.3)** | A (O, V parcial) | A | AT-14, AT-15, AT-17, AT-23, AT-25, AT-27, AT-42, AT-44, AT-56, AT-76, AT-87 | AF-08, AF-10–13, AF-87–93, AF-110 (IA; RNO) | A | A | B–A |
| AT-27 | CAIXA – unidades de telesserviços (Centralizadora Nacional de Atendimento em Telesserviços, centralizadora de SP, CERATs) | Unidades de empresa pública (composto) | Bastidores | URA | E: dona provável da operação do canal [INFERÊNCIA]. Nenhuma fonte primária nomeia a unidade que opera o 0207 | Custo por contato; capacidade | M (O) | A | AT-26, AT-28, AT-31, AT-32 | AF-46, AF-89, AF-106 (imprensa; IA) | M | B | B–M |
| AT-28 | URA do 0800 726 0207 ("Atendimento CAIXA Cidadão") | Sistema automatizado | Linha de frente | URA (página: "PIS, Benefícios Sociais, FGTS e Cartão Social"; SD pelo FAQ v1; F segundo S-17) | E: autoatendimento eletrônico 24h (TO). I: o C11 descreve uma URA do Seguro-Desemprego que informava "situação das parcelas e pagamentos" (IA, sem número; identidade com o 0207 [INFERÊNCIA]). DTMF, CPF e conteúdo: segundo S-17 | — (artefato da CAIXA) | M (O) | — | AT-01–10, AT-29, AT-34, AT-35 | AF-24, AF-25, AF-30–32, AF-106 (TO; v1; S17; IA) | A | M | B–M |
| AT-29 | Operador de atendimento N1 | Pessoa/papel | Linha de frente | URA | E/I: triagem com "acesso limitado a sistemas"; orienta a "procurar o MTE" (segundo S-17). Vínculo não identificado | Cumprir script e tempo | B (O) | A | AT-28, AT-30, AT-34, AT-43 | AF-33, AF-38 (S17) | M | B | B |
| AT-30 | Analista CAIXA N2 | Pessoa/papel | Bastidores | URA | E: exceções; "dependente de informações externas" (segundo S-17) | Resolver casos complexos | B (O) | M | AT-29, AT-35, AT-36 (H) | AF-33, AF-35 (S17) | B | B | B |
| AT-31 | Supervisão, monitoria, treinamento e WFM | Pessoa/papel | Bastidores | URA | E: funções genéricas em S-17 | Metas operacionais | M (O) | M | AT-27, AT-29, AT-32 | AF-33 (S17) | B | B | B |
| AT-32 | Terceirizada do atendimento humano do 0207 (**não identificada**) | Organização privada | Bastidores | URA | E: o C07 admite subcontratar "atendimento ao público". Histórico na imprensa: Indra (2014) e BS Tecnologia (2019–2021) | Margem; indicadores | M (O) | M | AT-27, AT-29, AT-31 | AF-44, AF-92 (imprensa; IA) | M | B | B |
| AT-33 | Telecom, plataforma de URA, ASR/TTS, CRM, gravação e WFM | Organizações privadas (composto) | Retaguarda | URA | **Não localizados** | Contratos de tecnologia | M (O) | B | AT-27, AT-28, AT-34 | AF-47, AF-49 | B | B | B |
| AT-34 | ACD/PABX da CAIXA | Sistema automatizado | Retaguarda | URA | E: fila e transbordo; **segundo S-17**, registra o abandono | — | M (O) | — | AT-28, AT-29 | AF-37 (S17) | M | B | B |
| AT-35 | SISDE e SIISO (sistemas CAIXA) | Sistema automatizado | Retaguarda | URA | E/I segundo S-17; definição inconsistente na fonte; **nenhuma menção pública localizada** (busca v3) | — | M (O) | — | AT-28, AT-29, AT-30 | AF-34, AF-41 (S17; NL) | B | B | B |
| AT-36 | SD Transacional e BGSD ("sistema seguro-desemprego") | Sistema (composto) | Retaguarda | Prog. (D20) | E com efeito decisório mediado: afere os requisitos "de forma automática" [PROV-R]; emite parcelas e lotes; BGSD restrito a até 50 usuários do MTE (D20, IA) | — | A (O) | — | AT-14, AT-23, AT-26, AT-38, AT-39, AT-40 | AF-06, AF-16 (RNO; IA) | A | M | M–A |
| AT-37 | Análise de Riscos SD | Sistema automatizado | Retaguarda | Prog. (D20) | E: "identificar indícios de fraude" e "integrar os sistemas transacionais para efetuar tempestivamente o bloqueio" (D20, 4.24). **Quem autoriza cada bloqueio: não localizado** | — | A (O) | — | AT-23, AT-36, AT-68 | AF-18 (IA) | A | A | M–A |
| AT-38 | Empregador Web | Sistema automatizado | Retaguarda | F | E: requerimento eletrônico do empregador; duplicidade com o eSocial associada a bloqueios e recursos (TCU) | — | M (O) | — | AT-11, AT-36, AT-40 | AF-22 (TO) | A | A | M–A |
| AT-39 | CNIS | Sistema/base | Retaguarda | Prog. | E: base usada no processamento (TCU, DI) e citada na aferição automática [PROV-R] | — | A (O) | — | AT-22, AT-23, AT-36 | AF-06, AF-19 (DI; RNO) | A | A | M–A |
| AT-40 | eSocial | Sistema | Retaguarda | F, D | E: vínculo e dispensa; "baixo nível de auditabilidade" (TCU) | — | A (O) | — | AT-11, AT-12, AT-23, AT-24 | AF-19, AF-21, AF-22 (DI; TO) | A | A | M–A |
| AT-41 | CTPS Digital, Portal de Serviços, Emprega Brasil e gov.br | Sistemas (composto) | Linha de frente | F, D, P (R: SN) | E/I: requerimento; recurso; notificação digital com anuência [PROV-R] | — | M (O) | — | AT-01, AT-14, AT-23 | AF-06, AF-23, AF-98 (TO; RNO) | A | M | M |
| AT-42 | Canais digitais CAIXA (CAIXA Tem/Poupança Social Digital, app, Portal Cidadão) | Sistemas (composto) | Linha de frente | CAIXA-geral; C07 para a Poupança Social Digital | E/I: recebimento e consulta; credencial CPF + senha no CAIXA Tem (TO); alvo de tomada de conta (PF) | — | M (O) | — | AT-01, AT-26, AT-60, AT-84, AT-90 | AF-56, AF-70, AF-111 (TO) | A | M | B–A |
| AT-43 | Normativos e base do atendente (FP128, FP051, "Chat CAIXA") | Artefato | Bastidores | URA | Roteiros, segundo S-17 | — | M (O) | — | AT-29, AT-30 | AF-39 (S17) | B | B | B |
| AT-44 | Rede física CAIXA (agências, lotéricas, CAIXA Aqui, caixas eletrônicos) | Rede (composto) | Linha de frente | CAIXA-geral; C07 | E: saque e atendimento presencial; troca de telefone e e-mail do CAIXA Tem só em agência (TO); Libras/ICOM declarado (TO) | Volume de transações [INFERÊNCIA] | M (O) | B | AT-01, AT-26, AT-60 | AF-70, AF-111 (TO; v1) | A | M | B–M |
| AT-45 | SAC CAIXA (0800 726 0101) | Canal | Linha de frente | CAIXA-geral | I/E: canal primário de reclamação (Res. CMN 4.860, par. único); Libras/ICOM para o SAC (TO) | Resolubilidade | M (O) | M | AT-01, AT-46, AT-51 | AF-27, AF-53 (TO) | A | A | M–A |
| AT-46 | Ouvidoria CAIXA (0800 725 7474) | Canal | Controle | CAIXA-geral | E: "última instância" **interna** (Res. CMN 4.860, art. 3º, I); 10 dias úteis; integra o SISOUV, que alcança estatais exploradoras de atividade econômica (NT CGU 989, [INFERÊNCIA] direta) | Ranking do BC | M (O) | M | AT-01, AT-45, AT-49, AT-50 | AF-52, AF-53, AF-108 (TO; DI) | A | A | M–A |
| AT-47 | Ouvidoria do MTE e Fala.BR | Canal público | Controle | Prog. | E: manifestações de usuário de serviço público (Lei 13.460, art. 16); seguro-desemprego como 3º assunto [FATO-SN] | Prazo legal | M (O) | M | AT-01, AT-14, AT-49 | AF-52, AF-54 (TO; SN) | A | A | M |
| AT-48 | TCU | Órgão de controle | Controle | F (acórdãos lidos) | D (determinações): 1621/2026; 1114/2025; 135/2024. Nas partes lidas, não trata da URA CAIXA | Regularidade | A (C) | B | AT-13, AT-14, AT-23 | AF-20–22 (DI; TO) | A | A | A (com MTE e Dataprev) |
| AT-49 | CGU | Órgão de controle | Controle | Prog. | Órgão central do SISOUV; NT 989/2025 (DI) sobre fluxos internos de ouvidoria, sem critério para demanda mista | Integridade | M (C; N sobre ouvidorias) | B | AT-46, AT-47 | AF-52, AF-108 (DI) | A | A | B–M |
| AT-50 | Banco Central e CMN | Órgão regulador (composto) | Controle | CAIXA-geral | D (norma de ouvidoria e relacionamento); a reclamação alimenta a supervisão: "não interfere no seu caso individual"; critérios do art. 1º, par. único, I, do Decreto 13.135: **não localizados** | Conduta das instituições | A (N, C) | B | AT-26, AT-46 | AF-53, AF-95 (TO) | A | A | M–A |
| AT-51 | Senacon e Procons | Órgãos de defesa do consumidor (composto) | Controle | Potencial | Fiscalizador **potencial** do SAC; incidência PENDENTE; ação sobre a URA não localizada | Defesa do consumidor | M (C latente) | B | AT-26, AT-45 | AF-50, AF-51 (TO) | A | B | B |
| AT-52 | ANPD | Órgão regulador | Controle | Potencial | Potencial: LGPD, art. 20. **Nenhuma busca específica foi feita** | Proteção de dados | M (C latente) | B | AT-14, AT-26, AT-78, AT-79 | AF-82 (v1) | A | B | B |
| AT-53 | Anatel | Órgão regulador | Controle | Potencial | Numeração; nenhum alerta sobre spoofing do 0207 localizado | Telecom | M (N, C latente) | B | AT-33, AT-58 | AF-83 | A | B | B |
| AT-54 | MPF, MPT e DPU | Órgãos de controle e defesa (composto) | Controle | Prog. | ACP de 2020 (Auxílio Emergencial) como precedente; nenhuma ação sobre a URA localizada | Direitos coletivos | M (C latente) | B | AT-14, AT-23, AT-26 | AF-68 (v1) | A | M | B |
| AT-55 | Poder Judiciário | Poder | Controle | Prog. | D (caso a caso): reemissão por decisão judicial [PROV-R]; bloqueio B5 (segundo S-17); condenações (v1) | — | A (C, V) | B | AT-01, AT-14, AT-26 | AF-35, AF-69, AF-104 (S17; v1; IA) | A | M | B–M |
| AT-56 | Polícia Federal | Órgão público | Ecossistema externo | Contas CAIXA Tem; F (Labor Fictus, imprensa) | E (repressão): Farra Brasil 14, com duas fases lidas (TO), em atuação conjunta com AT-89; recebe comunicação de indícios da CAIXA (C07) | Repressão | A (C) | B | AT-26, AT-59, AT-60, AT-84, AT-89 | AF-12, AF-56, AF-57 (IA; TO; imprensa) | A | A | B–A |
| AT-58 | Engenharia social contra o cidadão (falsa central, spoofing, phishing) | Ator adverso | Ecossistema externo | CAIXA-geral; SD não verificado | Spoofing de 0800 da CAIXA com roteiro "CAIXA Tem bloqueada" (imprensa); nenhum alerta oficial sobre o 0207 | Roubo de conta e de dados | M (O) | M [HIPÓTESE] | AT-01, AT-06, AT-42, AT-45 | AF-58, AF-59 (imprensa; SN) | M | M | B |
| AT-59 | Fraude de habilitação (empresas de fachada, vínculos fictícios) | Ator adverso | Ecossistema externo | F | TCU: "fraudes em contratos de trabalho" (DI); Labor Fictus só na imprensa | Desviar recursos do FAT | M (O) | B | AT-36, AT-38, AT-40, AT-56 | AF-20, AF-57 (DI; imprensa) | A | M | B |
| AT-60 | Empregados da CAIXA e de lotéricas cooptados | Ator adverso | Bastidores | **Contas sociais CAIXA Tem** (benefícios atingidos incluem FGTS e SD, sem proporção nem modalidade) | Viabilizam "o acesso dos criminosos a contas sociais de terceiros"; na 2ª fase, mais de R$ 300 mil a um único funcionário (PF) | Propina | M (O) | B | AT-42, AT-44, AT-56, AT-84 | AF-56 (TO) | A | A | B–A |
| AT-61 | Sites de terceiros e blogs | Ator indireto | Ecossistema externo | Transversal | I (divergente): "0800 substituído pelo 158" | Audiência | B | B | AT-01, AT-58 | AF-26 (relato) | A | M | B |
| AT-62 | Sindicatos (trabalhadores, bancários CAIXA, telemarketing) | Ator indireto (composto) | Ecossistema externo | Transversal | Greve da CAIXA em set/2026 (imprensa) | Direitos da categoria | M (V por greve) | B | AT-26, AT-32 | AF-66, AF-67 (v1; imprensa) | A | M | B |
| AT-63 | Vítima de uso indevido do CPF | Pessoa/papel (vulnerável) | Linha de frente | F | Pode descobrir a fraude ao consultar [INFERÊNCIA] | Reaver o direito | B | M | AT-14, AT-28, AT-59 | AF-79 | M | B | B |
| AT-64 | Advogados e despachantes | Ator indireto | Ecossistema externo | Transversal | **[HIPÓTESE, sem fonte]** | Honorários | B | B | AT-01, AT-55 | AF-84 | B | B | B |
| AT-65 | Plataformas de reclamação | Ator indireto | Ecossistema externo | Transversal | As reclamações encontradas recaem sobre o MTE e ex-empregadores (amostra não sistemática) | Reputação | B | B | AT-01, AT-14 | AF-85 (relato) | A | M | B |
| AT-66 | MJSP (ENCCLA, Aliança contra fraudes bancárias digitais) | Organização pública | Ecossistema externo | CAIXA-geral | Coordenação antifraude; documentos **não lidos** | Reduzir fraude | B | B | AT-50, AT-56 | AF-86 (SN) | M | B | B |
| AT-67 | CCAF | Organização pública | Governança | C07 | Foro de disputas financeiras MTE–CAIXA (leitura v1) | — | B | B | AT-14, AT-26 | AF-15 (v1) | A | M | M |
| AT-68 | MTE – Diretoria de Tecnologia da Informação | Unidade pública | Governança/Retaguarda | Prog. (D20) | E: área gestora da Análise de Riscos (D20, 4.24.3) e do DaaS | Antifraude; infraestrutura | M (O) | B | AT-23, AT-37 | AF-18, AF-100 (IA) | A | A | A |
| AT-70 | Agentes locais do Sine (**PENDENTE**: vínculo) | Pessoa/papel | Linha de frente | F, D | E/I: recurso presencial e orientação; no achado de base de conhecimento do TCU (notícia) | — | B (O) | B | AT-01, AT-20 | AF-22, AF-75 (TO) | A | M | B |
| AT-71 | Ministério da Pesca e Aquicultura | Órgão público | Governança/Retaguarda | P | E (dependência): emite o RGP e "desenvolverá atividades que garantam" ao MTE acesso aos dados | Cadastro da pesca | M (O; V de fato via RGP) | B | AT-14, AT-72 | AF-96 (TO) | A | A | A |
| AT-72 | Registro Geral da Atividade Pesqueira | Sistema/registro | Retaguarda | P | Requisito: registro "devidamente atualizado" há pelo menos 1 ano | — | A (O) | — | AT-04, AT-14, AT-71 | AF-96 (TO) | A | A | A |
| AT-73 | Entidades de pesca habilitadas | Sociedade civil | Ecossistema externo | P | Apoio na revisão de exclusões; voz nas normas; sanção por fraude | Representar pescadores | B (O) | B | AT-04, AT-14 | AF-96 (TO) | A | M | M |
| AT-74 | Fundacentro | Órgão público | Ecossistema externo | P | E: entrevista presencial em cidades selecionadas (página do MTE) | — | B (O) | B | AT-04, AT-14 | AF-96 (TO) | A | M | M |
| AT-75 | MDS / CadÚnico | Órgão e base | Retaguarda | P (outras não verificadas) | Inscrição no CadÚnico exigida (Lei 10.779); recebe comunicações de ocorrências (Lei 15.399) | Integridade do cadastro | M (O) | B | AT-04, AT-14 | AF-96, AF-97 (TO) | A | A | M |
| AT-76 | Bancos recebedores | Organizações (composto) | Ecossistema externo | F (demais não verificadas) | E (condicional): crédito "em conta de banco informado pelo próprio trabalhador"; TED [FATO-SN] | Operar a conta | B (O) | B | AT-01, AT-26 | AF-70 (TO; SN) | A | M | M |
| AT-77 | Central CAIXA para deficiência auditiva e de fala (0800 726 2492) | Canal | Linha de frente | CAIXA-geral; SD **não verificado** | I: "disponível 24 horas por dia, sete dias por semana [...] para prestar informações, atender solicitações" (TO); "produtos e serviços" (TO). Tecnologia, autenticação e cobertura do SD **não informadas**; **equivalência com a URA não demonstrada** | — | B (O) | — | AT-07, AT-26 | AF-27 (TO) | A | M | B |
| AT-78 | Encarregado de dados da CAIXA (e encarregado separado da CAIXA Cartões) | Pessoa/papel | Bastidores | CAIXA-geral | Encarregado nomeado no Aviso de Privacidade (DI), e-mail encarregado.lgpd@caixa.gov.br. Política de gravação e de autenticação na URA: não localizada | Conformidade LGPD | M (O) | B | AT-26, AT-52, AT-79 | AF-94, AF-109 (DI; SN) | A | M | B |
| AT-79 | Encarregado de dados do MTE | Pessoa/papel | Governança | Prog. | Designado pela Portaria MTE 908/2024 [FATO-SN]. O MTE é controlador **só** dos dados do pagamento (C07, 5.3.24.2); papel sobre os dados do atendimento telefônico: **não estabelecido** | Conformidade LGPD | M (O) | B | AT-14, AT-52, AT-78 | AF-93, AF-94 (IA; SN) | M | M | B–M |
| AT-80 | Pessoa com deficiência visual | Pessoa/papel (vulnerável) | Linha de frente | Transversal | — D/E. Sem evidência específica; riscos [HIPÓTESE] | Canal acessível | B | M [HIPÓTESE] | AT-28 | — | M | B | B |
| AT-81 | Pessoa com deficiência cognitiva ou intelectual, ou neurodivergente | Pessoa/papel (vulnerável) | Linha de frente | Transversal | — D/E. Sem evidência específica | Compreender menu e mensagens | B | M [HIPÓTESE] | AT-10, AT-28 | — | M | B | B |
| AT-82 | Pessoa com baixo letramento | Pessoa/papel (vulnerável) | Linha de frente | Transversal | — D/E. Contexto: 20 mi de não usuários com até o fundamental; uso da URA não medido | Ser atendida por voz | B | A [HIPÓTESE] | AT-10, AT-28 | AF-64 (DI) | A (grupo) | B | B |
| AT-83 | Empregador público e regimes de vínculo público | Ator indireto | Ecossistema externo | F (a verificar) | **[HIPÓTESE]**; não pesquisado em fonte primária | Folha e regularidade | B | B | AT-36, AT-39 | AF-20 | B | B | B |
| AT-84 | Fraude bancária e tomada de conta | Ator adverso | Ecossistema externo | Contas CAIXA Tem | Acesso indevido a contas; atinge valores do SD sem proporção divulgada (PF) | Desvio de valores | M (O) | B | AT-01, AT-42, AT-56, AT-60 | AF-56 (TO) | A | A | B–A |
| AT-85 | Agente do Sine cooptado | Ator adverso | Bastidores | F | Operação RedeX: **NÃO VERIFICADO** em fonte primária | Propina | M (O) | B | AT-20, AT-36 | AF-57 (imprensa) | B | B | B |
| AT-86 | Auditoria-Fiscal do Trabalho | Órgão público | Ecossistema externo | R | E: verificação do resgate "quando couber" [PROV-R] | — | M (C) | B | AT-03, AT-14 | AF-105 (RNO) | A | M | B |
| AT-87 | Portal de Demandas (SIRCA) | Sistema | Bastidores | C07 | E: demandas MTE ↔ CAIXA; devolução, contraordem e cancelamento (C07, 5.3.15.1; 5.3.22) | — | M (O) | — | AT-14, AT-26 | AF-15, AF-87 (IA) | A | A | A |
| AT-90 | Prestadores de serviços de autenticação e validação (não nomeados) | Organizações (composto) | Retaguarda | CAIXA-geral (conta/pagamento); **0207 não documentado** | E: destinatários de compartilhamento "para autenticação" no Aviso de Privacidade (DI); a RFB é citada para "validar ou complementar" cadastros. Serpro/Datavalid só tem evidência histórica (2020, SN) | Contratos | M (O) | B | AT-26, AT-42 | AF-111 (DI; SN) | M | B | B |
| AT-91 | Bases biométricas governamentais do Seguro-Defeso (provedores não nomeados) | Sistemas/bases (composto) | Retaguarda | P | E: validação biométrica presencial ou "por meio de bases de dados governamentais" (Lei 15.399, art. 7º, § 1º, I). Registro biométrico nos termos da Lei 15.077 (Lei 10.779, art. 1º, § 10). Menção a TSE/CNH: paráfrase não confirmada | — | M (O) | — | AT-04, AT-14 | AF-97 (TO) | A | M | B |
| AT-92 | MTE – Setor de Suporte à Central de Atendimento Telefônico (estrutura das SRTE) | Unidade pública | Bastidores | F, D (158) | E: acompanha "a central de atendimento telefônico deste Ministério" e atualiza roteiros (Regimento SRTE, art. 30). A identidade com o 158 é [INFERÊNCIA] direta | Qualidade do roteiro | B (O) | B | AT-21 | AF-107 (TO) | A | A | M |

### Quadro de papéis institucionais (sem titular localizado)

| ID | Papel | Base | O que se sabe | O que falta | Tratamento |
|---|---|---|---|---|---|
| **PI-69** (antigo AT-69) | Julgar o recurso administrativo contra indeferimento | Res. 957, art. 28: "em única instância pela Secretaria de Trabalho do Ministério do Trabalho e Previdência" [PROV-R]. Essa unidade não existe no Decreto 12.764/2025 | O Regimento SRTE (TO) atribui "recepcionar e analisar recursos" a unidades regionais (AT-19), sob orientação da Seção de Proteção ao Trabalhador e da SPT. A página gov.br diz que a análise leva "em regra… em torno de 30 dias" | Autoridade que **decide** formalmente; eventual instância superior; delegação; se o art. 28 foi alterado | **Papel abstrato.** O poder de decidir o recurso é alto, mas não é atribuído a ator concreto. Fica fora da matriz 6.6 (B-9) |

### Quadro "Ecossistema CAIXA (vínculo com a URA não demonstrado)"

Estes atores existem e atuam na CAIXA, mas nenhuma fonte os liga ao 0800 726 0207. Ficam fora do mapa da URA, do diagrama e da matriz (B-10).

| ID | Ator | O que é documentado (nível) | Vínculo com a URA | Ex. | Pap. |
|---|---|---|---|---|---|
| AT-57 | ICOM (intérpretes de Libras) | Videochamada de Libras para "o atendimento do SAC CAIXA e também em nossas Agências, Lotéricas e Correspondentes" (TO, [CAIXA](https://www.caixa.gov.br/atendimento/libras/Paginas/default.aspx)) | Nenhuma menção ao 0207 | A | A |
| AT-88 | Speedmais Soluções Ltda | Contrato CAIXA 07692/2026, atendimento "multi-sites" e multimeios sobre "produtos, serviços e sistemas sob gestão da CAIXA"; R$ 122.036.712,24; 24 meses a partir de 20/10/2026 (extrato DOU, TO) | Não demonstrado: o extrato não cita o 0207, benefícios nem lote | A | A |
| AT-89 | CAIXA – Centralizadora Nacional de Segurança e Prevenção à Fraude | Atuou em conjunto com a PF na 2ª fase da Farra Brasil 14 (TO, [PF](https://www.gov.br/pf/pt-br/assuntos/noticias/2025/09/pf-deflagra-a-2a-fase-da-operacao-farra-brasil-14-na-regiao-metropolitana-do-rio-de-janeiro)) | Não demonstrado | A | M |

**Lacunas do inventário.** Nenhuma contagem de atores implica completude. Faltam:
- contratada do atendimento humano do 0207 (AT-32);
- telecom e plataformas (AT-33);
- operador e horário do 158;
- autoridade decisória do recurso (PI-69);
- vínculo dos agentes do Sine (AT-70);
- encarregado da Dataprev;
- fiscal do C07 do lado da CAIXA;
- cadeia de autenticação do 0207 (C-1);
- provedores das bases biométricas do Defeso (AT-91).

### Matriz modalidade × canal

Status de evidência em 16/11/2026. "Não verificado" = nenhuma fonte encontrada nem descartada. Entre parênteses, o nível de leitura.

| Modalidade | Base legal | Onde requer | Quem habilita | Recurso | Pagamento | 0800 726 0207 em fonte oficial | Central 158 | Notificação digital |
|---|---|---|---|---|---|---|---|---|
| **Formal** | Lei 7.998 (DI); Res. 957 [PROV-R] | Portal de Serviços, CTPS Digital, presencial via Facilita (gov.br, TO) | MTE (aferição automática [PROV-R]) | gov.br/CTPS Digital, SRTE (análise pelo Regimento, TO), SINE; 120 dias (gov.br, TO) | CAIXA (C07, IA): conta indicada em qualquer banco, poupança CAIXA, Poupança Social Digital, cartão; "não é admitida conta salário ou conjunta" (gov.br, TO) | FAQ CAIXA indica o 0207 para consultar a parcela (**v1**); página atual do 0207 diz "Benefícios Sociais", sem nomear o SD (TO); C11 descreve URA do SD sem número (IA) | Orientação e agendamento (TO) | "Poderão" ser exclusivamente digitais, com anuência [PROV-R] |
| **Formal com BQ** | Lei 7.998, art. 2º-A (não reaberta) | Não verificado | Não verificado | Não verificado | CAIXA: "Formal com Bolsa Qualificação" (C07, IA) | Não localizado | Não verificado | Não verificado |
| **Doméstico** | LC 150/2015 (não reaberta); Res. 957 [PROV-R] | Serviço gov.br próprio (HTTP 404; SN) | MTE | gov.br/CTPS ("Formal ou trabalhador Doméstico", TO) | CAIXA (C07, IA) | **Não verificado** | Não verificado | Idem formal [PROV-R]; prática não verificada |
| **Resgatado** | Lei 7.998, art. 2º-C (secundário); Res. 1.043/2026 [PROV-R/imprensa] | gov.br/CTPS [FATO-SN] | MTE; resgate comprovado pela fiscalização [PROV-R] | Não verificado | CAIXA (C07, IA) | Listado no FAQ CAIXA (**SN**); função não clara | Não verificado | Não verificado |
| **Pescador artesanal** | Lei 10.779 (red. Leis 15.265/2025 e 15.399/2026; TO); Res. 1.027/2025 (**NL**) | CTPS Digital, Emprega Brasil, posto do MTE (página MTE, TO) | MTE (defesos desde 1º/11/2025); INSS (até 31/10/2025, inclusive pendentes) (TO) | **Não verificado** (Res. 1.027 NL; legado não tratado pela lei) | CAIXA (C07, IA), a partir da 2ª terça-feira após o lote | **Não localizado** | Não consta da página do MTE | Não verificado |

[INFERÊNCIA]: a única modalidade com evidência de uso da URA é o **formal**, e essa evidência é de fonte única (S-17) somada ao FAQ lido na v1. O pagamento pela CAIXA das modalidades do C07 tem base contratual (IA). O atendimento pela URA das demais **não tem fonte**.

---

## 6.3 Fichas dos atores principais

Salvo indicação, as fichas descrevem o arranjo do **trabalhador formal**.

### AT-16 CODEFAT: titular normativo que não toca o cidadão

O conselho tripartite "gere o FAT e delibera" (Lei 7.998, art. 19, caput, DI) (AF-03).

- **DECIDE:**
  - prazos de "processamento e envio ao trabalhador da requisição", com "objetivo" de 30 dias (art. 19, XIV). O "segundo XIV" do Planalto é inciso vetado, erro de numeração do XVI, e não altera esse ponto;
  - instruções de devolução de parcelas (art. 19, X);
  - normas operacionais do programa: Res. 957/2022 e alterações [PROV-R] (AF-05);
  - norma do pescador: Res. 1.027/2025, **não localizada em fonte oficial** (AF-113);
  - normas de transição do Defeso, que a Lei 15.399, art. 3º, lhe atribui (AF-97).
- **EXECUTA:** nada diretamente. A Secretaria-Executiva é exercida pela SPT e executada pelo DGF (Decreto 12.764, arts. 24, VI, e 26, II) (AF-02).
- **INFORMA:** nada ao cidadão.
- **Risco que gera:** norma que não acompanha a estrutura do ministério. O art. 28 da Res. 957 atribui o recurso a unidade extinta [PROV-R] (AF-07).
- **Fontes:** S-01, S-02, S-03, S-87.

### AT-14 MTE (SPT/DGB): coordena, responde e pede bloqueios

O DGB tem competência para "coordenar as ações relacionadas à habilitação, à concessão e ao pagamento" (Decreto 12.764/2025, Anexo I, art. 25, II; TO) (AF-01). A linha é composta: SPT, DGB e CG. Por isso o papel tem confiança M.

- **DECIDE [INFERÊNCIA]:** os atos do benefício são imputados ao órgão, inclusive o resultado da aferição automática. Também:
  - suspensão e cancelamento;
  - cautelares "sem a prévia manifestação do interessado" (Res. 957, art. 23, § 4º [PROV-R]). Quem pratica a cautelar: **não localizado**;
  - pedidos de bloqueio e desbloqueio à CAIXA, com "total responsabilidade" pelos bloqueios que pede (C07, 5.3.23.8; IA) (AF-12).
- **EXECUTA:**
  - área gestora do SD Transacional e do BGSD (D20) (AF-16);
  - gestão do C07 (lotes, SIRCA);
  - o Secretário da SPT é instância de recurso da CAIXA contra glosa (C07, 7.39) (AF-102).
- **INFORMA:** gov.br, CTPS Digital, 158 (orientação e agendamento) e Ouvidoria.
- **LGPD:** controlador dos dados **do pagamento** (C07, 5.3.24.2). Papel sobre os dados do atendimento telefônico da CAIXA: não estabelecido (AF-93).
- **Dores (TCU, notícia oficial):** duplicidade Empregador Web × eSocial associada a bloqueios e recursos; recursos "demorada e imprevisível"; integração ao eSocial em 180 dias (AF-22).
- **Fontes:** S-01, S-03, S-04, S-05, S-08, S-11, S-12.

### PI-69 e AT-19: o recurso é analisado nas regionais; quem decide formalmente não foi localizado

**O que a Res. 957 diz [PROV-R].** O recurso é interposto em até 120 dias (art. 27, § 2º) e julgado "em única instância pela Secretaria de Trabalho do Ministério do Trabalho e Previdência" (art. 28). Essa unidade não existe no Decreto 12.764/2025 (AF-07).

**O que o Regimento Interno das SRTE diz (TO).** O Regimento (Portaria MTE 1.107, de 27/06/2025, alterada pelas Portarias 1.249/2025 e 1.748/2025, em compilação no gov.br) atribui a análise a unidades regionais (AF-107):
- **Setores e Núcleos de Identificação do Trabalhador, Registro Profissional e Benefícios:** "analisar recursos contra indeferimento da concessão do benefício do seguro-desemprego e do abono salarial" (art. 27, VIII);
- **Gerências Regionais:** "recepcionar e analisar recursos", "respeitando as orientações da Seção de Proteção ao Trabalhador" (arts. 32, XV, e 33, XIV);
- **Agências Regionais:** mesma redação (art. 36, XII);
- **Núcleos e setores de atendimento:** "cadastrar recursos administrativos no sistema operacional do seguro-desemprego" (arts. 7º, XI, e 8º, XVIII).

**Leitura prudente.** O regimento atribui às unidades regionais (AT-19) a **análise**. Não localizamos:
- se "analisar" equivale a "decidir";
- se há instância superior na SPT;
- se o art. 28 da 957 foi alterado ou convive com essa distribuição.

Por isso, o "julgamento do recurso" é **PI-69, papel institucional abstrato**. Tem poder alto como função, mas não é atribuído a ator concreto. Busca de portaria de delegação sem resultado: ver Anexo.

**DECIDE.** O que se sabe sobre o conteúdo da decisão também é provisório [PROV-R]: o recurso corrige registro e supera óbices dentro das bases (art. 4º, § 2º; art. 27, § 5º), e não reconhece fato não registrado nas bases (art. 27, § 6º) (AF-06).

**Fontes:** S-03, S-12, S-87, S-98.

### AT-23 Dataprev: executora contratada, com efeito decisório mediado por sistema [INTERPRETAÇÃO]

Empresa pública contratada pelo MTE (Contrato 20/2024, R$ 816.572.163,41, de 06/09/2024 a 06/09/2027; IA) (AF-16).

- **Base jurídica:**
  - nas normas examinadas (Lei 7.998, Lei 6.125/1974 e Decreto 12.764/2025), **não localizamos atribuição específica** à Dataprev no Seguro-Desemprego;
  - a Lei 6.125 dá finalidade genérica de "processamento de dados através de computação eletrônica";
  - o TCU a descreve como "empresa estatal contratada para a execução dos processamentos dos requerimentos" (snippet de S-07);
  - o Estatuto Social vigente **não foi localizado**, e as normas de CNIS e eSocial não foram examinadas (AF-04). Logo, a v3 não afirma que a atuação seja "apenas" contratual.
- **DECIDE:** nada, em sentido jurídico.
- **[INTERPRETAÇÃO]:** o sistema que ela opera afere requisitos "de forma automática" [PROV-R]. O efeito decisório de fato é mediado por sistema, e o ato é imputado ao MTE [INFERÊNCIA].
- **EXECUTA:**
  - SD Transacional, BGSD, Análise de Riscos, CTPS Digital e Plataforma de Atendimento (esta é SaaS para o MTE, não para a CAIXA);
  - lotes semanais à CAIXA "até as 06:00 horas da manhã de domingo" (D20, 14.1);
  - recebimento do movimento diário liquidado (AF-11, AF-88).
- **Incentivos:** SLA de 98% em regime 15x6, com glosa (AF-17, leitura v1, teto M).
- **Fontes:** S-05, S-07, S-67, S-110.

### AT-26 CAIXA: paga as modalidades do C07, informa e bloqueia por indício

**Base jurídica:**
- agente pagador **designado** pela Res. 957, art. 64, § 1º [PROV-R], e contratado pelo Contrato 07/2026 (inexigibilidade 05/2026; IA). A lei atribui o pagamento aos "Bancos Oficiais Federais" (art. 15) (AF-03, AF-08, AF-10);
- **escopo contratual:** as quatro modalidades expressamente cobertas pelo C07 (Formal com Bolsa Qualificação, Pescador, Doméstico, Resgatado). O C07 não prova que conta digital, rede, bloqueio e atendimento sejam idênticos entre as modalidades.

**Poder sobre a execução, não sobre o direito:**
- **único poder contratual de bloqueio individual por indício:** bloqueio preventivo, comunicado ao MTE, que "poderá, a qualquer tempo, solicitar o não bloqueio ou desbloqueio" (5.3.23.1-3);
- **suspensão sistêmica** dos pagamentos se não houver repasse, "observando o disposto no Decreto nº 8.535" (5.8). Atinge todos os beneficiários afetados pela falta de recursos, e não um caso individual;
- nenhum dos dois decide elegibilidade (AF-12).

**EXECUTA:**
- crédito e saque; Poupança Social Digital;
- batimento CPF, quando o faz ("poderá") (AF-87);
- fechamento de lotes e devolução de não pagos (AF-91);
- movimento diário liquidado (AF-88);
- comunicação de indícios à PF (AF-12);
- **atendimento dos bloqueados** (5.3.23.5; idem C11, 7.1.23.5).

**LGPD (B-11):**
- "OPERADOR" **só** para a "operacionalização de pagamentos" (5.3.24.2) (AF-93);
- o mesmo C07 (cl. 10.3) permite tratar dados dos beneficiários "para fins de ofertas de serviços e produtos adequados aos beneficiários [...] e no seu papel enquanto instituição financeira", finalidade própria típica de controlador [INFERÊNCIA] (AF-110; T-12).

**INFORMA:** 0207, apps e rede física. O uso do 0207 tem fonte para o formal (S-17; FAQ v1) e não está verificado para as demais modalidades.

**Incentivos:**
- até 05/04/2026, recebia por atendimento eletrônico na URA (C11; AF-89, AF-106);
- desde 16/04/2026, recebe só por parcela paga;
- a Selic do saldo positivo é do FAT (AF-90);
- tem ressarcimento se for incluída indevidamente no polo passivo (AF-104);
- **possível interesse comercial** na base de beneficiários (cl. 10.3) [INFERÊNCIA].

**Fontes:** S-03, S-04, S-06, S-77, S-97.

### AT-27 e AT-28 Telesserviços CAIXA e URA do 0800 726 0207: o canal existe; a rubrica antiga era só eletrônica; o miolo é fonte única

**O que é documentado:**
- **Página oficial da CAIXA**, lida em 16/11/2026 (TO): o 0800 726 0207 atende "PIS, Benefícios Sociais, FGTS e Cartão Social". Atendimento eletrônico 24h por dia, 7 dias por semana; humano de segunda a sexta, 8h–21h, e aos sábados, 10h–16h. **A página não nomeia o seguro-desemprego.** Em 2012, o lançamento do número citava expressamente "seguro-desemprego" (AF-24, AF-28).
- **FAQ da CAIXA**, lido só na v1: indica o número para consultar a liberação da parcela (AF-25).
- **Contrato 11/2021**, Projeto Básico, 7.1.8.20 (IA): "a CONTRATADA realiza o atendimento por meio de Canal de Telesserviços, exclusivamente por meio do atendimento eletrônico via URA - Unidade de Resposta Audível, que disponibiliza informações sobre a situação das parcelas e pagamentos do Programa Seguro-Desemprego". A comprovação mensal era um "relatório analítico das ligações recebidas" (7.1.8.21). O leiaute (Anexo V, "Atendimento Telesserviços URA") não está no PDF publicado. O texto não traz "0800", "telefone" nem "chamada" (AF-106).

**[INFERÊNCIA]:**
- a URA do C11 é provavelmente a do 0207, mas o vínculo **não está documentado**;
- a unidade de medida provável era a "ligação recebida";
- o atendimento humano do 0207 não era remunerado por essa rubrica.

**Segundo S-17** (painel corporativo URA, 01/10–29/12/2025, extraído em 21/04/2026; sem confirmação independente):
- menu DTMF linear, mensagens pré-gravadas e CPF digitado;
- transbordo para N1 e N2;
- 670.685 chamadas, com pico de 46.826 em 15/10/2025;
- duração média de 49,4 s (AF-30, AF-32).

**Conteúdo da resposta.** S-17 se contradiz. O C11 apoia a leitura "situação das parcelas e pagamentos". [INFERÊNCIA]: a URA informa a situação da parcela, e não o motivo do bloqueio ou do indeferimento. Não há transcrição.

**Papéis:**
- **DECIDE:** nada.
- **EXECUTA:** roteamento e autosserviço.
- **AT-27:** a unidade dona do canal é [INFERÊNCIA]. Os nomes das unidades vêm de fontes secundárias (AF-46).

**Fontes:** S-13, S-15, S-17, S-97, S-102.

### AT-29 e AT-30 Operadores N1 e analistas N2: papéis só de fonte única

**Segundo S-17:**
- o N1 faz triagem com "acesso limitado a sistemas";
- o N2 é "dependente de informações externas (MTE/Dataprev)";
- a CAIXA "não possui autonomia" para os bloqueios B5 e B6 (AF-33, AF-35).

**O que os contratos dizem:** nenhum dá à CAIXA acesso ao SD ou ao BGSD, que é restrito a até 50 usuários designados pelo MTE (D20, 4.2.1). A "consulta indireta" é [HIPÓTESE].

**Papéis:**
- **DECIDE:** nada.
- **INFORMA:** sim. Segundo S-17, orienta a "procurar o MTE" (AF-38).

**Fontes:** S-17, S-05.

### AT-32 Terceirizada não identificada; Speedmais fora do mapa da URA

- **Histórico (imprensa):** Indra (2014) e BS Tecnologia (2019–2021) (AF-44).
- **PE 013/5688-2024:** vencedor não localizado (AF-45).
- **C07:** admite subcontratar "atendimento ao público" como serviço acessório, que "não integra o objeto do contrato" (AF-92).
- **Speedmais (AT-88):** saiu do mapa da URA e está no quadro de ecossistema CAIXA. O contrato é genérico, e não há vínculo demonstrado com o 0207 (AF-42, AF-43).
- **DECIDE:** nada sobre o direito.
- **Fontes:** S-26, S-27, S-79, S-80.

### AT-36 e AT-37 SD Transacional/BGSD e Análise de Riscos: aferição automática [PROV-R] e bloqueio com autorização não documentada

- **AT-36:** afere os requisitos "de forma automática pelo sistema seguro-desemprego", com dados do CNIS, do FGTS, da GFIP, do eSocial ou de documento judicial (Res. 957, art. 4º, § 1º) [PROV-R] (AF-06).
- **AT-37:** contratado para "identificar indícios de fraude, visando evitar a concessão indevida de benefícios e efetuar o bloqueio de pagamentos irregulares" e para "integrar os sistemas transacionais para efetuar tempestivamente o bloqueio" (D20, 4.24.1-2; IA). Área gestora: DTI (AT-68) (AF-18).
- **Não localizado:**
  - quem autoriza cada bloqueio, e se ele é automático ou validado por pessoa;
  - a Res. CODEFAT/MTE 1.029/2025, sobre gestão de riscos nas políticas do FAT, é pista conhecida só por snippet (AF-112).
- **Quem responde:** juridicamente, o MTE [INFERÊNCIA].
- **Riscos [HIPÓTESE]:** bloqueio que a URA não explica; LGPD, art. 20.
- **Fontes:** S-03, S-05, S-107.

### AT-01 Trabalhador formal: maior público documentado; "mediador" é interpretação

- **Volume:** ~580 a 672 mil **requerimentos** por mês em 2025, base BGSD, via IJSN (AF-62). Não é comparável às chamadas de S-17.
- **EXECUTA:** requer no gov.br, na CTPS Digital ou presencialmente, e não pelo 158. Recorre no gov.br, na CTPS Digital, nas SRTE ou no SINE (AF-23, AF-75).
- **[INTERPRETAÇÃO, corpus S-17 e relatos]:** "ping-pong" entre CAIXA e MTE. Duas das três URLs de relatos citadas por S-17 não se referem à CAIXA (AF-38).
- **Recontato:** 12,11% das chamadas no mesmo dia, segundo S-17 (AF-32).
- **Notificação:** pode ser exclusivamente digital com anuência [PROV-R]. Não é regra universal (AF-06).
- **Fontes:** S-11, S-12, S-17, S-51.

### AT-07, AT-77 e AT-57 Pessoas surdas ou com deficiência auditiva ou de fala: a central existe; a equivalência com a URA não está demonstrada

A CAIXA publica (TO; páginas obtidas por cliente HTTP comum):
- **Central 0800 726 2492:** "Central de Atendimento a Clientes portadores de deficiência auditiva e de fala (0800 726 2492) disponível 24 horas por dia, sete dias por semana, com abrangência nacional, para prestar informações, atender solicitações e possibilitar outros atendimentos" ([CAIXA, Acessibilidade](https://www.caixa.gov.br/acessibilidade/Paginas/default.aspx)). Na página de Libras, aparece sob "Atendimento por telefone", para "produtos e serviços, suporte tecnológico, informações, reclamações".
- **Libras por videochamada (ICOM, AT-57):** para "o atendimento do SAC CAIXA e também em nossas Agências, Lotéricas e Correspondentes".

**Não informados:**
- a tecnologia da central (TTY, texto, outra);
- a autenticação;
- a cobertura de consultas de Seguro-Desemprego;
- qualquer rota de Libras para o 0207.

**Conclusão:** **não há evidência de rota acessível equivalente à URA do 0207** (AF-27; T-13). A barreira do menu falado é [HIPÓTESE]. Se o Decreto 13.135 incidir (PENDENTE), o art. 10 exige acessibilidade "de forma ampla", mas o regulador é que define as regras (AF-101). DECIDE e EXECUTA: nada.

**Fontes:** S-16, S-85, S-86, S-99.

### AT-11 Empregador: dispara a jornada e condiciona a aferição

- **EXECUTA:** comunica a dispensa no Empregador Web, com certificado ICP-Brasil (Res. 957, art. 40 [PROV-R]), e no eSocial.
- **TCU (notícia oficial, TO):** a duplicidade obriga o empregador a lançar os mesmos dados duas vezes e está **associada** a "bloqueios no benefício, indeferimentos de solicitações e necessidade de recursos administrativos". O TCU não quantifica a fração dos bloqueios.
- **[HIPÓTESE]:** um erro do empregador aparece ao cidadão, na URA, como bloqueio sem explicação.
- **Fontes:** S-08, S-03.

### AT-48 TCU: nas partes lidas, audita o MTE e o canal digital

| Acórdão | Objeto | Achados e determinações | Nível de leitura |
|---|---|---|---|
| **135/2024** (TC 006.464/2022-0) | Controles internos do formal, 2018–jun/2022 | **Indícios** em mais de 300 mil solicitações | Notícia oficial (TO); inteiro teor **NL** (WAF) |
| **1114/2025** | Eixo eSocial | DataLake em **10 dias** (9.1); ciência do dever de fiscalizar o contrato Dataprev (9.2) | Inteiro teor (DI) |
| **1621/2026** (TC 015.553/2025-6) | Serviço **digital** do formal | Integração ao eSocial em 180 dias | Notícia oficial (TO); inteiro teor **NL** (WAF) |

**Limite da leitura:** as afirmações de que os acórdãos "não citam a CAIXA, o 0800 ou o 158" valem **só para as partes lidas**.

**Fontes:** S-07, S-08, S-09.

### AT-04 e as dependências do defeso (AT-22, AT-71 a AT-75, AT-91): o critério legal é o período; os casos-limite não estão na lei

**Competência** (Lei 15.399/2026, TO):
- **INSS:** recebe, processa, habilita e apura irregularidades dos defesos até 31/10/2025, "inclusive os pendentes" (art. 2º);
- **MTE:** defesos a partir de 1º/11/2025 (Lei 10.779, art. 2º, red. Lei 15.265/2025);
- **CODEFAT:** define "normas de transição", procedimentos, prazos e critérios de validação (art. 3º, I);
- **pagamento excepcional:** de defesos anteriores a 2026, em até 60 dias após a "plena regularidade", fora dos limites do art. 5º da Lei 10.779 (art. 10).

**Casos-limite (B-13), com a cobertura de cada fonte:**

| Situação | Lei 15.399 | Fonte que resolveria | Status |
|---|---|---|---|
| Defeso que atravessa 31/10–01/11/2025 | Não trata | Res. 1.027/2025 (NL) | **PENDENTE** |
| Pedido protocolado depois de 31/10/2025 para defeso anterior | Não trata (o art. 10 cuida só de pagamento excepcional) | Res. 1.027; Res. 1.035/2026 (RNO/notícia) | **PENDENTE** |
| Recurso, reemissão ou revisão do legado | Não trata | Página do INSS; Res. 1.027 | **PENDENTE** |
| Pedido do legado já pendente em 31/10/2025 | INSS ("inclusive os pendentes") | — | Coberto (TO) |

**Autenticação (art. 7º):**
- para defesos iniciados entre 1º/11/2025 e 31/10/2026, vale regime de transição;
- a autenticação pode ser substituída por validação biométrica presencial ou "por meio de bases de dados governamentais", ou por outros mecanismos do regulamento do MTE (§ 1º, I e III; o II foi vetado);
- a falta temporária de autenticação não impede protocolo, processamento ou pagamento, se a identidade for validada a tempo (§ 2º);
- **inconsistência não resolvida:** a ferramenta relatou "um fator" no caput e "2 (dois) fatores" no § 2º. É preciso conferir no DOU de 05/05/2026;
- **em 16/11/2026, a transição já terminou** para defesos iniciados depois de 31/10/2026.

**Dependências sem poder de decidir:**
- MPA (RGP);
- entidades de pesca;
- Fundacentro;
- MDS/CadÚnico;
- bases biométricas governamentais (AT-91, provedores não nomeados).

**Pagamento e URA:** o pagamento pela CAIXA consta do C07. **Nenhuma fonte liga o pescador ao 0207.**

**Fontes:** S-68, S-69, S-70, S-72, S-73, S-109.

### AT-58, AT-59, AT-60 e AT-84 Adversos: quatro tipologias com evidência desigual

| Tipologia | Ator | Evidência (nível) | Momento da jornada | Relação com a URA |
|---|---|---|---|---|
| Fraude de habilitação | AT-59 | TCU, voto do 1114/2025 (DI); Labor Fictus **só imprensa** | Antes do pagamento | [INFERÊNCIA]: o bloqueio ou o indeferimento são consultados depois (AT-63) |
| Fraude bancária e tomada de conta | AT-84 | PF, Farra Brasil 14 (TO) | Depois do crédito | [INFERÊNCIA]: o desvio é percebido ao consultar o saldo |
| Cooptação de agentes | AT-60 (CAIXA e lotéricas: PF, TO, duas fases; unidade CAIXA parceira AT-89); AT-85 (Sine, RedeX: **não verificado**) | ver colunas anteriores | Antes ou depois | **Nenhuma demonstrada.** Escopo: contas CAIXA Tem; o seguro-desemprego é "também" atingido, sem proporção nem modalidade |
| Engenharia social | AT-58 | Spoofing de 0800 da CAIXA: **só imprensa**; sem alerta oficial sobre o 0207 | — | Ver buscas no Anexo |

A tese "a multiplicidade de números facilita a engenharia social" é **[HIPÓTESE]**.

**Fontes:** S-81, S-82, S-46, S-48.

### AT-78, AT-79 e AT-90 Privacidade e identidade: documentadas para conta e pagamento, não para o 0207

**Aviso de Privacidade da CAIXA** (DI, atualizado em 23/09/2024). Aplica-se ao Conglomerado CAIXA. As finalidades incluem:
- "realizar atendimento nos sites, aplicativos, centrais telefônicas ou pessoalmente";
- "verificar identidade e transações realizadas para prevenir atividades ilegais [...] e combater fraudes";
- "realizar atendimento a benefícios e Políticas Públicas como o Programa Bolsa Família, o Seguro-Desemprego e o FGTS".

O Aviso também:
- prevê compartilhamento com "empresas prestadoras de serviços de [...] autenticação" (AT-90, não nomeadas);
- prevê obtenção de dados da Receita Federal para "validar ou complementar" cadastros;
- fixa a retenção por "prazo de guarda específico, que pode variar de acordo com o produto ou serviço";
- lista o 0207 entre os telefones;
- nomeia o encarregado (AT-78);
- **não contém** "grava" nem "gravação" (AF-109).

**Cadeia de identidade documentada:**
- **CAIXA Tem:** usuário = CPF + senha; código por SMS/WhatsApp e e-mail; "em alguns casos", documento e selfie, com análise de até 48h; troca de telefone e e-mail só em agência (TO).
- **Pagamento (C07, 5.3.8.12):** cartão e senha; biometria cadastrada; documentos na agência; plataformas digitais; saque por chave (AF-111).
- **gov.br:** não é documentado como requisito do CAIXA Tem. Em decisão sobre pedido LAI, a CMRI registrou que a CEF "não está obrigada a adotar os procedimentos de autenticação da conta Gov.BR" (TO, contexto de LAI).
- **Serpro/Datavalid:** evidência só histórica (2020, SN).

**URA 0207:** autenticação **não localizada**. Não se infere a partir do CAIXA Tem.

**Fontes:** S-88, S-103, S-104, S-105, S-04, S-97.

---

## 6.4 Jornada × atores (trabalhador formal)

**Escopo:** trabalhador formal. Para as outras modalidades, ver a matriz em 6.2.

**Confiança da etapa:** A = fonte de tipo 1–3 em DI, TO ou IA; M = reprodução, snippet oficial ou leitura v1; B = S-17 ou inferência.

| Etapa | Atores ativos | Sistemas | Pontos de falha conhecidos (rótulo, fonte, nível) | Evidência | Conf. |
|---|---|---|---|---|---|
| **1. Gatilho (demissão)** | AT-11, AT-01, AT-59 | AT-38, AT-40 | Duplicidade Empregador Web × eSocial **associada** pelo TCU a bloqueios e recursos [FATO, TO]. Retenção de documentos pelo ex-empregador [RELATO-FONTE] | AF-22, AF-85 | A/B |
| **1b. Requerimento e decisão** (fora da URA) | AT-01, AT-14, AT-19 (análise de recurso), AT-20, AT-21 (só orientação), PI-69 | AT-36, AT-37, AT-39, AT-40, AT-41 | Aferição automática [PROV-R]. Notificação que "poderá" ser só digital, com anuência [PROV-R]. Recurso que não reconhece fato fora das bases, mas corrige inconsistência [PROV-R]. Análise do recurso nas unidades regionais [FATO, TO]; decisão formal não localizada. Bloqueio por Análise de Riscos com autorização não localizada [AUSÊNCIA] | AF-06, AF-07, AF-18, AF-107 | M |
| **2. Descoberta do canal** | AT-01, AT-10, AT-58, AT-61 | Busca na web | O gov.br do MTE lista o 158 e não o 0207 [FATO, TO]. A página da CAIXA lista o 0207 para "PIS, Benefícios Sociais, FGTS e Cartão Social", **sem nomear o SD** [FATO, TO]. O FAQ o indica para a parcela [v1]. Um blog diz que o 0207 "foi substituído" pelo 158 [RELATO-FONTE, contradito] | AF-23–26 | M |
| **3. Ligação** | AT-01, AT-28, AT-33 (não identificado) | AT-34 | Pico de 46.826 chamadas em 15/10/2025, segundo S-17. Spoofing de 0800 da CAIXA [imprensa] | AF-32, AF-58 | B |
| **4. Menu da URA** | AT-28 | AT-28 | DTMF linear, segundo S-17. Rótulos, níveis e opção humana **não localizados**. Conformidade com o art. 16 do Decreto 13.135: não verificável, e a incidência está PENDENTE | AF-30, AF-50 | B |
| **5. Autenticação** | AT-28, AT-01, AT-10 | AT-35 | CPF (S-17) × "opção 5" com NIS (blog) [em conflito]. Autenticação do 0207: **não localizada**. A do CAIXA Tem está documentada, mas não se transfere ao 0207. Aviso de gravação: não localizado | AF-31, AF-80, AF-109, AF-111 | B |
| **6. Autosserviço** | AT-28 | AT-35; lotes de AT-23 | O C11 descreve uma URA que informava "situação das parcelas e pagamentos" [FATO, IA; vínculo com o 0207 por INFERÊNCIA]. S-17 é contraditório. Integração em tempo real não documentada, e a API é alegação de S-17 não verificada. Fora do horário humano, só atendimento eletrônico [FATO, TO] | AF-24, AF-30, AF-41, AF-106 | M/B |
| **7. Transbordo** | AT-28, AT-34 | ACD/PABX | Espera de "30-180 segundos" é coluna de elaboração própria de S-17. "Ausência de callback" é listada sem método. O abandono é registrado pelo ACD **segundo S-17** | AF-37 | B |
| **8. Atendimento humano** | AT-29, AT-30, AT-31, AT-32, AT-43 | AT-35; meio de acesso a sistemas do MTE: [HIPÓTESE] | Consulta manual sequencial, segundo S-17. Horário humano: segunda a sexta, 8h–21h; sábado, 10h–16h [FATO, TO]. Não era remunerado pela rubrica URA do C11 [INFERÊNCIA de "exclusivamente eletrônico"] | AF-24, AF-33, AF-34, AF-106 | B (S-17) / A (horário) |
| **9. Resolução ou encaminhamento** | AT-14, AT-18, AT-26, AT-44, AT-55 | AT-87 (SIRCA) | B6 → "procure o MTE"; B5 → Judiciário, segundo S-17. Recontato: 81.244 chamadas (12,11%), segundo S-17. Atendimento a bloqueados é obrigação contratual da CAIXA [FATO, IA]. **[INTERPRETAÇÃO]:** é onde a fronteira decisória aparece ao cidadão | AF-12, AF-32, AF-35, AF-38 | B / A (base contratual) |
| **10. Pós-atendimento** | AT-19, AT-45, AT-46, AT-47, AT-50, AT-51 (potencial), AT-55, AT-65 | AT-41 | Canais paralelos: SAC; Ouvidoria CAIXA (última instância **interna**); BC, que não decide o caso; Ouvidoria MTE (Lei 13.460); recurso ao MTE em 120 dias, com análise "em torno de 30 dias" (gov.br). O regime de cada demanda é **hipótese de enquadramento** | AF-52, AF-53, AF-75, AF-95, AF-108 | A/M |

**Ressalva.** As etapas 3 a 9 dependem de S-17 em tudo o que vai além de três pontos documentados:
- a existência do número;
- o horário e o escopo publicados;
- a descrição contratual (C11) de uma URA que informava parcelas e pagamentos.

A v3 não acrescentou observação direta do canal (ligação de teste, gravação, transcrição).

---

## 6.5 Relações e fluxos

**Contratuais:**
- **MTE–CAIXA:**
  - Contrato 07/2026, desde 16/04/2026, item único por parcela (AF-10);
  - Contrato 11/2021 (05/04/2021–05/04/2026), com o item "Atendimento em Canal Telesserviços (URA)": R$ 0,53 → R$ 0,68 → R$ 0,71 (AF-89, AF-106);
  - disputas financeiras na CCAF (v1); glosa ao Secretário da SPT (AF-102).
- **MTE–Dataprev:** Contrato 20/2024 (AF-16).
- **CAIXA–terceirizada do 0207:** não identificada. O C07 admite subcontratar "atendimento ao público" (AF-92).

**Dados:**
- eSocial (Serpro), CNIS, FGTS e GFIP alimentam a aferição automática [PROV-R; TCU DI para CNIS e eSocial];
- lotes semanais Dataprev → CAIXA, até domingo às 6h;
- arquivo cadastral semanal do MTE;
- movimento diário liquidado CAIXA → Dataprev ("DATAPREV/SEPRT"), com destinatário jurídico no MTE;
- batimento de CPF com a RFB como possibilidade ("poderá");
- SIRCA entre MTE e CAIXA;
- integração em tempo real MTE/Dataprev → CAIXA **não documentada**. A API citada por S-17 é **alegação não verificada** (AF-41);
- **pescador:** MPA → MTE (RGP).
- **LGPD:** o papel operador/controlador vale **só** para o pagamento (AF-93).

**Dinheiro:**
- FAT → contas suprimento, 3 dias úteis antes de cada período (C07, 5.7);
- Selic do saldo positivo = receita do FAT [PROV-R + C07];
- prazos de devolução em **dois dispositivos com marcos distintos**: Res. 957, 67 dias da disponibilização [PROV-R]; C07, 60 dias "após o vencimento das parcelas". A relação entre os marcos não está explicitada (AF-91);
- tarifa por parcela com dotação de fonte 1000 (AF-103).

**Prestação de contas:**
- o MTE responde ao TCU, à CGU e ao Congresso;
- a CAIXA presta contas ao MTE (extratos; IMR, cujo leiaute não foi publicado) e ao BC como banco;
- até 04/2026, a URA era comprovada por relatório mensal de ligações recebidas (C11, 7.1.8.21; leiaute não publicado).

**Reclamação** (canais **paralelos**, não sequenciais):
- SAC;
- Ouvidoria CAIXA;
- BC (não decide o caso);
- Procon (incidência PENDENTE);
- Ouvidoria do MTE;
- **recurso administrativo**, a única via sobre o direito ao benefício.

**Repressão:**
- a CAIXA comunica indícios à PF (C07);
- PF e Centralizadora Nacional de Segurança e Prevenção à Fraude da CAIXA (AT-89) agiram juntas na Farra Brasil 14, 2ª fase.

### Diagrama (certeza por aresta)

**Legenda.** Toda aresta tem prefixo:
- **DOC** (linha sólida): documentada em fonte de tipo 1–3 em DI, TO ou IA. Conf. A.
- **PROV** (tracejada): apoiada em reprodução não oficial ou em leitura v1 não reaberta. Conf. M.
- **INF** (tracejada): inferida. Conf. M ou B.
- **S17** (tracejada): fonte única. Conf. B.
- **H** (tracejada): hipótese. Conf. B.

Atores do quadro "Ecossistema CAIXA" (AT-57, AT-88, AT-89) e o papel PI-69 não têm aresta de poder.

```mermaid
graph LR
  AT13[AT-13 Congresso] -->|DOC: Lei 7.998; Lei 15.399| AT16[AT-16 CODEFAT]
  AT16 -.->|PROV: Res. 957 - reproducao| AT14[AT-14 MTE SPT/DGB]
  AT16 -->|DOC: gere FAT - art. 19| AT17[AT-17 FAT/DGF]
  AT15[AT-15 MTE SE + DLOC] -->|DOC: assina C07| AT26[AT-26 CAIXA agente pagador]
  AT15 -->|DOC: assina D20| AT23[AT-23 Dataprev]
  AT14 -->|DOC: gestora SD/BGSD - D20| AT36[AT-36 SD/BGSD]
  AT14 -->|DOC: demandas e bloqueios - C07| AT87[AT-87 SIRCA]
  AT87 -->|DOC: C07 5.3.22| AT26
  AT68[AT-68 MTE DTI] -->|DOC: gestora - D20 4.24.3| AT37[AT-37 Analise de Riscos]
  AT23 -->|DOC: opera - D20| AT36
  AT23 -->|DOC: opera - D20| AT37
  AT37 -.->|INF: integracao p/ bloqueio; autorizacao nao localizada| AT36
  AT39[AT-39 CNIS] -.->|PROV: afericao - Res. 957| AT36
  AT40[AT-40 eSocial] -.->|PROV: afericao - Res. 957| AT36
  AT24[AT-24 Serpro] -->|DOC: data lake eSocial - TCU| AT23
  AT11[AT-11 Empregador] -->|DOC: comunica dispensa - TCU| AT38[AT-38 Empregador Web]
  AT38 -.->|INF: alimenta afericao| AT36
  AT23 -->|DOC: lotes semanais - D20 14.1| AT26
  AT26 -->|DOC: movimento diario liquidado - C07| AT23
  AT36 -.->|H: API ou consulta online - alegacao S-17 nao verificada| AT35[AT-35 SISDE/SIISO]
  AT25[AT-25 RFB base CPF] -.->|INF: batimento - podera| AT26
  AT17 -->|DOC: recursos p/ contas suprimento - C07 5.7| AT26
  AT26 -->|DOC: Selic e nao pagos - C07| AT17
  AT14 -->|DOC: tarifa R$ 2,25/parcela - C07| AT26
  AT26 -->|DOC: paga - C07: F+BQ, P, D, R| AT01[AT-01 Trabalhador formal]
  AT26 -->|DOC: credito em conta indicada - gov.br| AT76[AT-76 Banco recebedor]
  AT76 -->|DOC: credita| AT01
  AT26 -.->|INF: rubrica URA do C11 ate 04/2026| AT27[AT-27 Telesservicos CAIXA]
  AT27 -.->|H: contratacao| AT32[AT-32 Terceirizada ?]
  AT01 -.->|PROV: liga 0800 726 0207 - FAQ v1| AT28[AT-28 URA 0207]
  AT28 -.->|S17: consulta| AT35
  AT28 -.->|S17: transbordo| AT29[AT-29 Operador N1]
  AT29 -.->|S17: N2| AT30[AT-30 Analista N2]
  AT30 -.->|H: consulta indireta| AT36
  AT29 -.->|S17: procure o MTE| AT14
  AT01 -->|DOC: requer/recorre - gov.br| AT41[AT-41 CTPS Digital/gov.br]
  AT41 -.->|INF: integra| AT36
  AT01 -->|DOC: recurso presencial - gov.br| AT19[AT-19 SRTE e regionais]
  AT19 -.->|H: exerce PI-69? decisao formal nao localizada| PI69([PI-69 papel: julgar recurso])
  AT01 -->|DOC: orientacao/agendamento| AT21[AT-21 Central 158]
  AT21 -->|DOC: agenda presencial - gov.br| AT19
  AT92[AT-92 Suporte Central Telefonica MTE] -.->|INF: acompanha central - 158?| AT21
  AT01 -->|DOC: reclama| AT45[AT-45 SAC CAIXA]
  AT01 -->|DOC: reclama| AT46[AT-46 Ouvidoria CAIXA]
  AT01 -->|DOC: registra - nao decide| AT50[AT-50 BC]
  AT01 -->|DOC: manifesta - Lei 13.460| AT47[AT-47 Ouvidoria MTE]
  AT01 -.->|H: se relacao de consumo| AT51[AT-51 Senacon/Procons]
  AT07[AT-07 Surdos/def. auditiva ou fala] -->|DOC: central publicada - escopo generico| AT77[AT-77 Central 0800 726 2492]
  AT48[AT-48 TCU] -->|DOC: 1621 eSocial 180 d| AT14
  AT48 -->|DOC: 1114 DataLake 10 d| AT23
  AT26 -->|DOC: comunica indicios - C07| AT56[AT-56 PF]
  AT55[AT-55 Judiciario] -.->|S17: bloqueio B5| AT26
  AT71[AT-71 MPA] -->|DOC: acesso RGP - Lei 10.779| AT14
  AT22[AT-22 INSS] -->|DOC: defesos ate 31/10/2025 - Lei 15.399| AT04[AT-04 Pescador]
  AT91[AT-91 Bases biometricas] -->|DOC: validacao na transicao - Lei 15.399 art. 7| AT14
  AT60[AT-60 Cooptados CAIXA/lotericas] -->|DOC: PF - acesso a contas sociais| AT42[AT-42 CAIXA Tem]
  AT84[AT-84 Tomada de conta] -->|DOC: PF| AT42
  AT90[AT-90 Prestadores de autenticacao] -.->|INF: autenticacao - Aviso de Privacidade| AT42
  AT58[AT-58 Engenharia social] -.->|INF: imprensa - spoofing 0800 CAIXA| AT01
  AT59[AT-59 Fraude de habilitacao] -.->|INF: imprensa - vinculos ficticios| AT38
```

### Tabela de arestas (fonte, escopo, nível de leitura, confiança)

| Aresta | Status | Fonte | Escopo | Nível | Conf. | Observação |
|---|---|---|---|---|---|---|
| AT-13 → AT-16 | DOC | Lei 7.998 (S-02); Lei 15.399 (S-68) | Prog.; P | DI; TO | A | — |
| AT-16 ⇢ AT-14 | PROV | Res. 957 (S-03, S-87) | Prog. | RNO | M | A coordenação do DGB é DOC pelo decreto (S-01, TO) |
| AT-16 → AT-17 | DOC | Lei 7.998, art. 19 | Prog. | DI | A | — |
| AT-15 → AT-26; AT-15 → AT-23 | DOC | C07 (S-04); D20 (S-05) | C07; D20 | IA | A | Signatários por subdelegação |
| AT-14 → AT-36; AT-68 → AT-37 | DOC | D20, 4.1.2, 4.2.2, 4.24.3 | D20 | IA | A | — |
| AT-23 → AT-36/AT-37 | DOC | D20 | D20 | IA | A | — |
| AT-37 ⇢ AT-36 | INF | D20, 4.24.1-2 | D20 | IA | M | A capacidade é DOC; a autorização de cada bloqueio está NL |
| AT-39/AT-40 ⇢ AT-36 | PROV | Res. 957, art. 4º, § 1º; TCU (DI) para uso do CNIS e do eSocial | Prog. | RNO; DI | M | — |
| AT-24 → AT-23 | DOC | TCU 1114 (S-07) | F | DI | A | — |
| AT-11 → AT-38 | DOC | TCU 1621, notícia (S-08) | F | TO | A | — |
| AT-38 ⇢ AT-36 | INF | Res. 957 [PROV-R]; TCU | F | RNO; TO | M | — |
| AT-23 → AT-26 lotes | DOC | D20, 14.1; C07, 5.3.6.2 | C07 | IA | A | Arquivo semanal |
| AT-26 → AT-23 movimento | DOC | C07, 5.3.8.17 | C07 | IA | A | Destinatário jurídico: MTE |
| AT-36 ⇢ AT-35 API | **H** | S-17 (alegação); busca sem corroboração; C07/C11 só descrevem arquivos | URA | S17; NL | B | B-12 |
| AT-25 ⇢ AT-26 | INF | C07, 5.3.5.1 ("poderá") | C07 | IA | M | Forma de acesso NL |
| AT-17 ↔ AT-26 | DOC | C07, 5.7–5.12; Res. 957, art. 64 [PROV-R] | C07 | IA; RNO | A (C07) / M (Res.) | — |
| AT-14 → AT-26 tarifa | DOC | C07, 1.1 e 11.2 | C07 | IA | A | Fonte 1000 |
| AT-26 → AT-01 paga | DOC | C07 | **C07 (F+BQ, P, D, R)**; desenhada só para o F | IA | A | A mesma relação vale para AT-02 a AT-05 (não desenhadas) |
| AT-26 → AT-76 → AT-01 | DOC (crédito) / SN (TED) | gov.br (S-11); FAQ (S-15) | F | TO; SN | A / M | Pix não localizado |
| AT-26 ⇢ AT-27 | INF | C11 (S-97); AP7, AP8 | URA | IA; DI | M | O C11 não nomeia a unidade nem o número |
| AT-27 ⇢ AT-32 | H | Imprensa; C07, 4.6.1.1 | URA | imprensa; IA | B | — |
| AT-01 ⇢ AT-28 | PROV | FAQ CAIXA (S-15, v1); página do 0207 (S-13, TO, sem nomear o SD) | F (S-17) | v1; TO | M | Rebaixada de "documentada" (v2) |
| AT-28 ⇢ AT-35; AT-28 ⇢ AT-29 ⇢ AT-30; AT-29 ⇢ AT-14 | S17 | S-17 | URA/F | S17 | B | — |
| AT-30 ⇢ AT-36 | H | S-17; D20, 4.2.1 (acesso restrito) | URA | S17; IA | B | — |
| AT-01 → AT-41; AT-01 → AT-19; AT-21 → AT-19 | DOC | gov.br (S-11, S-12) | F, D | TO | A | — |
| AT-41 ⇢ AT-36 | INF | — | F, D | — | M | — |
| AT-19 ⇢ PI-69 | H | Regimento SRTE (S-98, TO) atribui análise; Res. 957, art. 28 [PROV-R] | F, D | TO; RNO | B | "Analisar" ≠ "decidir" até prova em contrário |
| AT-92 ⇢ AT-21 | INF | Regimento SRTE, art. 30 | F, D | TO | M | A central "deste Ministério" é presumida igual ao 158 |
| AT-01 → AT-45/46/50/47 | DOC (canais paralelos) | Res. CMN 4.860; gov.br/BC; Lei 13.460 | Conta, cartão / benefício | TO | A | Não é cadeia obrigatória |
| AT-01 ⇢ AT-51 | H | Decreto 13.135, art. 1º (S-99) | Potencial | TO | B | Incidência PENDENTE |
| AT-07 → AT-77 | DOC | Páginas CAIXA (S-85, S-16) | CAIXA-geral | TO | A | Cobertura do SD e equivalência **não demonstradas** |
| AT-48 → AT-14/AT-23 | DOC | S-07 (DI); S-08 (TO) | F | DI; TO | A | — |
| AT-26 → AT-56 | DOC | C07, 5.3.23 | C07 | IA | A | — |
| AT-55 ⇢ AT-26 B5 | S17 | S-17 | URA | S17 | B | A reemissão judicial é [PROV-R] |
| AT-71 → AT-14; AT-22 → AT-04; AT-91 → AT-14 | DOC | Leis 10.779, 15.399 (S-69, S-68) | P | TO | A | Provedores biométricos não nomeados |
| AT-60 → AT-42; AT-84 → AT-42 | DOC | PF, 1ª e 2ª fases (S-81, S-82) | Contas CAIXA Tem | TO | A | Sem relação com a URA |
| AT-90 ⇢ AT-42 | INF | Aviso de Privacidade (S-88) | CAIXA-geral | DI | M | O Aviso cita prestadores de autenticação em geral, não o CAIXA Tem |
| AT-58 ⇢ AT-01; AT-59 ⇢ AT-38 | INF | Imprensa (S-48, S-46) | CAIXA-geral; F | imprensa | B | Sem fonte primária |

---

## 6.6 Matriz poder × interesse (avaliação preliminar dos pesquisadores)

**Natureza.** Esta matriz é **juízo de modelagem**, não resultado empírico. Nenhuma fonte mede poder ou interesse.

**Dimensões:**
- poder **N** (normativo), **O** (operacional), **C** (coercitivo ou sancionador) e **V** (veto);
- **interesse** = interesse **no atendimento pela URA**.

**Regra única de quadrante (nova na v3, A-26):**
- **poder alto** = A; **baixo** = M ou B;
- **interesse alto** = A ou M; **baixo** = B.

A posição decorre mecanicamente das colunas Poder e Int. URA do inventário. A v2 punha atores de poder M em "manter satisfeito", o que contradizia a própria definição. A v3 corrigiu isso.

**Fora da matriz:**
- **PI-69**, papel institucional sem titular (B-9);
- **AT-57, AT-88 e AT-89**, atores do ecossistema CAIXA sem vínculo demonstrado com a URA (B-10).

| Quadrante | Atores (poder; interesse) | Justificativa |
|---|---|---|
| **Gerenciar de perto** (poder A; interesse A/M) | AT-26 CAIXA agente pagador (A: O, V parcial; A); AT-14 MTE SPT/DGB (A: N, O, V; M) | A CAIXA tem a obrigação contratual de atender os bloqueados (5.3.23.5) e o único poder contratual de bloqueio individual por indício. O MTE detém a coordenação e os atos que geram a demanda. O interesse do MTE é M porque a URA não é canal dele |
| **Manter satisfeito** (poder A; interesse B) | AT-13 Congresso (N, V); AT-16 CODEFAT (N); AT-23 Dataprev (O); AT-48 TCU (C); AT-50 BC/CMN (N, C); AT-55 Judiciário (C, V); AT-56 PF (C) | Condicionam o resultado sem acompanhar a URA. Nas partes lidas, nenhum ato do TCU ou da PF trata do canal |
| **Manter informado** (poder M/B; interesse A/M) | AT-27 Telesserviços CAIXA (M; A); AT-01 (B; A); AT-02, AT-03 (B; M); AT-06, AT-07, AT-82 (B; A [HIPÓTESE]); AT-08, AT-10, AT-63 (B; M); AT-09, AT-80, AT-81 (B; M [HIPÓTESE]); AT-29 N1 (B; A); AT-30 N2 (B; M); AT-31 supervisão e AT-32 terceirizada (M; M); AT-45 SAC, AT-46 Ouvidoria CAIXA e AT-47 Ouvidoria MTE (M; M) | Interesse alto e pouco poder sobre o direito. AT-27 fica no limite superior porque é dono provável do canal [INFERÊNCIA] |
| **Monitorar** (poder M/B; interesse B) | AT-04 pescador e AT-05 BQ (B; B, sem vínculo com a URA em fonte); AT-11 empregador (M); AT-12; AT-15 signatários (M); AT-17 FAT/DGF (M); AT-18 (M); AT-19 SRTE e regionais (M); AT-20 SINE (M); AT-21 158; AT-22 INSS (M); AT-24 Serpro (M); AT-25 RFB (M); AT-33 fornecedores (M); AT-61; AT-62 sindicatos (M); AT-64; AT-65; AT-66; AT-67; AT-68 DTI (M); AT-70; AT-71 MPA (M); AT-73; AT-74; AT-75 (M); AT-76; AT-78 e AT-79 encarregados (M); AT-83; AT-86 (M); AT-90 (M); AT-92 | **Mudança em relação à v2:** AT-11, AT-15, AT-17, AT-19, AT-20, AT-22, AT-24, AT-25, AT-33, AT-62, AT-68, AT-71, AT-75, AT-78, AT-79 e AT-86 estavam em "manter satisfeito" com poder M. Pela regra única, ficam aqui. O poder deles é real, mas fica fora da URA ou é indireto. AT-19 analisa recursos, mas sem decisão formal localizada |
| **Monitorar, com poder latente** | AT-49 CGU; AT-51 Senacon/Procons; AT-52 ANPD; AT-53 Anatel; AT-54 MPF, MPT e DPU | Poder C ou N **latente**: nenhuma ação sobre este serviço foi localizada (Senacon, MP) ou pesquisada (ANPD). Para Senacon e Procons, depende da incidência do Decreto 13.135 (PENDENTE) |
| **Adversos** (sinal invertido) | AT-58 engenharia social (M; M [HIPÓTESE]); AT-59 fraude de habilitação (M; B); AT-60 e AT-85 cooptados (M; B); AT-84 tomada de conta (M; B) | Têm poder operacional para desviar o fluxo. Só a engenharia social poderia ter interesse no canal telefônico [HIPÓTESE, imprensa]. Nenhum uso da URA como vetor foi demonstrado |
| **Sistemas e canais sem eixo de interesse** | Poder O alto: AT-36, AT-37, AT-39, AT-40, AT-72. Poder O médio: AT-28, AT-34, AT-35, AT-38, AT-41, AT-42, AT-43, AT-87, AT-91. Poder O baixo: AT-77 | O interesse é atributo de quem os opera ou governa (AT-14, AT-23, AT-26, AT-68). AT-36 e AT-37 têm efeito decisório mediado [PROV-R; D20] |

---

## 6.7 Registro de afirmações

**Coluna "v3":**
- **=** mantida;
- **C** corrigida;
- **R** rebaixada;
- **P** promovida (o nível de leitura subiu);
- **N** nova;
- **X** retirada como fato.

**Nível de leitura:** DI, TO, IA, RNO, SN, NL (ver Convenções). Também aparecem: "imprensa" e "S17", para tipo de fonte lida integralmente; e "v1", para leitura não reaberta.

**Classes:** FATO, PROV-R, FATO-SN, RELATO-FONTE, INFERÊNCIA, HIPÓTESE, INTERPRETAÇÃO, AUSÊNCIA.

| ID | Afirmação | Classe | Fonte (data) | Nível | Escopo | Conf. | Como poderia ser refutada | v3 |
|---|---|---|---|---|---|---|---|---|
| AF-01 | Decreto 12.764/2025, Anexo I, art. 25, II: o DGB/SPT tem competência para "coordenar as ações relacionadas à habilitação, à concessão e ao pagamento de benefícios do Programa do Seguro-Desemprego" | FATO | S-01 (DOU 01/12/2025) | TO | Prog. | A | Decreto posterior | = |
| AF-02 | A SPT exerce a Secretaria-Executiva do CODEFAT (art. 24, VI); o DGF tem a competência de "coordenar e executar as atividades de Secretaria-Executiva" (art. 26, II) | FATO | S-01 | TO | Prog. | A | Texto do decreto | = |
| AF-03 | Lei 7.998: art. 19, "Compete ao Codefat gerir o FAT e deliberar"; art. 15, "Compete aos Bancos Oficiais Federais o pagamento". Art. 19, XIV: "fixar prazos para processamento e envio ao trabalhador da requisição do benefício do seguro-desemprego"…, com "objetivo o prazo de 30 (trinta) dias". A página tem dois "XIV": o segundo é "(Vetado)", fica entre o XV e o XVII e é provável erro de numeração do XVI. Nenhum inciso tem nota de alteração [INFERÊNCIA: redação original] | FATO + INFERÊNCIA | S-02 (consulta em 16/11/2026) | DI (compilação do Planalto; DOU de 1990 não conferido) | Prog. | A | DOU de 12/01/1990; lei alteradora | C (A-7) |
| AF-04 | Nas normas examinadas (Lei 7.998; Decreto 12.764/2025; Lei 6.125/1974), **não localizamos atribuição específica** à Dataprev no Seguro-Desemprego; a Lei 6.125, art. 2º, dá finalidade genérica. O TCU a descreve como "empresa estatal contratada para a execução dos processamentos dos requerimentos". **Não examinados:** Estatuto Social vigente (NL; o Decreto 7.151/2010 consta como revogado em agregador) e normas de CNIS e eSocial | FATO + AUSÊNCIA | S-01, S-02, S-67; S-07 (trecho por SN); S-110 | TO/DI; SN; NL | Prog. | A (normas examinadas) / B (demais normas) | Estatuto, decreto ou delegação com atribuição específica | C (B-7) |
| AF-05 | A Res. CODEFAT 957/2022 recebeu alterações das Res. 987/2023 (art. 54; art. 59-A), 1.027/2025 (revogou arts. 3º § 5º, 12 V e 14 par. único, segundo a reprodução), 1.031/2025 (art. 51, resgatado), 1.036/2026 (não verificada) e 1.043/2026 (art. 50). Um snippet da LegisWeb marca "Revogado pela Resolução CODEFAT/MTE Nº 1027" sem indicar o dispositivo. [INFERÊNCIA]: segue vigente, com revogações pontuais. **A vigência não está certificada** | PROV-R | S-03, S-87, S-108 | RNO; SN | Modalidades da Res. 957 | M | DOU; compilação oficial | C (B-14) |
| AF-06 | Res. 957: art. 4º, § 1º, requisitos "aferidos de forma automática pelo sistema seguro-desemprego"; art. 8º, notificações "poderão ser realizadas exclusivamente por meio digital, mediante anuência do segurado"; art. 27, § 5º, razões "restritas aos requisitos analisados"; art. 27, § 6º, "Não será analisado o mérito" quando o provimento exigir "o reconhecimento de situações de fato não registradas nas bases"; art. 4º, § 2º, direito de revisão em caso de inconsistência; art. 28, § 1º, o indeferimento indica providências. **Conclusão provisória baseada em reprodução** | PROV-R | S-03, S-87 (2022) | RNO | F, D, R, BQ; P não verificado | M | DOU; alteração posterior | C (A-6, B-14) |
| AF-07 | Recurso em até 120 dias (art. 27, § 2º), julgado "em única instância pela Secretaria de Trabalho do Ministério do Trabalho e Previdência" (art. 28) [PROV-R]; a unidade não existe no Decreto 12.764. O Regimento SRTE atribui a unidades regionais "recepcionar e analisar recursos" (AF-107). **A autoridade decisória formal e a delegação não foram localizadas** | PROV-R + FATO + AUSÊNCIA | S-03, S-01, S-12, S-98 | RNO; TO | F, D | M (norma) / A (análise regional) / — (decisão) | Portaria de delegação; Regimento da SPT | C (B-9, C-2) |
| AF-08 | Res. 957, art. 64: recursos "transferidos pelo FAT ao agente pagador"; § 1º, "A Caixa Econômica Federal é o agente pagador das modalidades"; § 2º, a Selic é "receita do FAT". Art. 21: a parcela fica disponível por 67 dias "a contar de sua disponibilização para saque". Art. 66, par. único: a tarifa é apurada pelos documentos pagos. Transcrições no caderno v2 (contratos_fluxos_fonte_unica.md), não reabertas na v3 | PROV-R | S-03 | RNO | Modalidades da Res. 957 | M | DOU; alteração | = (rótulo) |
| AF-09 | Art. 23, § 4º: cautelares "sem a prévia manifestação do interessado", por ato fundamentado [PROV-R; caderno v2 juridico_normativo.md]. Quem pratica a cautelar: **NL**. Compensação de indevidos (art. 25; Lei 7.998, art. 25-A) vem da leitura v1 | PROV-R / FATO (v1) | S-03, S-02 | RNO; v1 | Prog. | M | Texto oficial | = (rótulo) |
| AF-10 | C07: inexigibilidade 05/2026; **item único** "Pagamento de Parcelas", R$ 2,25; 170.366.759 parcelas; R$ 383.325.207,75; de 16/04/2026 a 16/04/2031. Modalidades: Formal com Bolsa Qualificação, Pescador, Doméstico e Resgatado. Signatários: Secretário-Executivo e Diretor de Logística, Orçamento e Contabilidade (subdelegação da Portaria MTE 635/2023); pela CAIXA, o Superintendente Nacional Benefícios Sociais | FATO | S-04 (16/04/2026) | IA | C07 | A | Termo aditivo | = |
| AF-11 | C07: parcelas transmitidas por arquivo (5.3.4.1); "semanalmente, arquivo com lotes" (5.3.6.2); arquivo cadastral semanal; retornos; anexos são leiautes. "API", "webservice" e "tempo real" não aparecem. D20, 14.1: lotes "até as 06:00 horas da manhã de domingo". C11, 7.1.8.17–19: mesmo desenho. A abertura automática da Poupança Social Digital vem da leitura v1 | FATO | S-04, S-05, S-97 | IA; v1 (Poupança) | C07 | A / M (Poupança) | Acordo técnico ou leiaute com API | C (inclui C11) |
| AF-12 | C07, 5.3.23: bloqueio preventivo pela CAIXA, comunicado ao MTE, que "poderá, a qualquer tempo, solicitar o não bloqueio ou desbloqueio"; 5.3.23.5, "se responsabilizará pelo atendimento a beneficiários que tenham seus benefícios eventualmente bloqueados" (igual ao C11, 7.1.23.5); 5.3.23.8, "total responsabilidade" do MTE pelos bloqueios que pede; comunicação de indícios à PF. **Em separado**, C07, 5.8: suspensão dos pagamentos se não houver repasse, "observando o disposto no Decreto nº 8.535" | FATO | S-04, S-97 | IA | C07 | A | Aditivo | C (B-5) |
| AF-13 | A CAIXA não responde por pagamento indevido ou atrasado que decorra de inconsistência nas informações do MTE (5.3.6.8) | FATO | S-04 | v1 | C07 | M | Texto contratual | R (leitura v1) |
| AF-14 | O C07 não tem item nem SLA de atendimento; "URA" e "Telesserviços" não aparecem. Os Anexos I–V do TR não integram o PDF publicado. O Anexo V é o "Leiaute do Arquivo Instrumento de Medição de Resultado (IMR)". Conclusões sobre IMR: **não demonstradas** | FATO + AUSÊNCIA | S-04 | IA | C07 | A | Anexos via SEI 19965.202436/2025-28 ou LAI | = |
| AF-15 | Demandas MTE ↔ CAIXA pelo Portal de Demandas (SIRCA) (5.3.22). Os prazos de 15 dias corridos ou 30 dias úteis e o foro na CCAF vêm da leitura v1 | FATO | S-04 | IA; v1 | C07 | A / M | Texto contratual | R (em parte) |
| AF-16 | D20: R$ 816.572.163,41; de 06/09/2024 a 06/09/2027; cobre SD Transacional, BGSD (até 50 usuários designados pelo MTE), Análise de Riscos, Plataforma de Atendimento e CTPS Digital. Área gestora: SPT/DGB/CG do Seguro-Desemprego | FATO | S-05 | IA | D20 | A | Aditivo | = |
| AF-17 | SLA de 98% para SD e BGSD em regime 15x6, TMRI de 2h, com glosa | FATO | S-05 | v1 | D20 | M | ANS revisado | R (leitura v1) |
| AF-18 | D20, 4.24.1: a Análise de Riscos permite "identificar indícios de fraude [...] e efetuar o bloqueio de pagamentos irregulares"; 4.24.2, "integrar os sistemas transacionais para efetuar tempestivamente o bloqueio"; 4.24.3, área gestora SE/DTI. **Quem autoriza cada bloqueio: NL** | FATO + AUSÊNCIA | S-05 | IA | D20 | A (capacidade) / B (fluxo) | Nota técnica SPT/DTI | = |
| AF-19 | TCU (relatório do 1114/2025): processamento contínuo com bases da Dataprev, encerrado no envio de lotes à CEF; CNIS usado; data lake do eSocial mantido pelo Serpro e transformado em "eSocial Negócio" | FATO | S-07 (21/05/2025) | DI (v2) | F | A | Manifestação da Dataprev | = |
| AF-20 | Acórdão 135/2024: **indícios** em mais de 300 mil solicitações (R$ 147 mi; R$ 544 mil). Voto do 1114/2025: "pagamentos indevidos que ultrapassavam R$ 1 bilhão". A imprensa soma ~R$ 1,9 bi, sem demonstração de que seja o mesmo conceito do TCU. Não há conflito demonstrado | FATO + RELATO-FONTE | S-09, S-07, S-10 | TO; DI; imprensa | F | A (indícios) / B (R$ 1,9 bi) | Inteiro teor do 135/2024 | C (A-21) |
| AF-21 | Acórdão 1114/2025: item 9.1, acesso do TCU ao DataLake "no prazo de dez dias"; item 9.2, ciência do dever de fiscalizar o contrato Dataprev | FATO | S-07 | DI | F | A | Monitoramento | = |
| AF-22 | Acórdão 1621/2026 (TC 015.553/2025-6; 24/06/2026): serviço **digital** do formal. Duplicidade Empregador Web × eSocial **associada** a bloqueios, indeferimentos e recursos; recursos "demorada e imprevisível"; falta base de conhecimento aos atendentes, "incluindo os da rede Sine"; integração ao eSocial em 180 dias. **Na notícia lida** não há menção à CAIXA, ao 158 nem ao "31,6%" | FATO | S-08 (02/07/2026) | TO (inteiro teor NL) | F (canal digital do MTE) | A (notícia) | Inteiro teor | C (A-3) |
| AF-23 | gov.br "Solicitar": serviço "do Ministério do Trabalho e Emprego"; canais Portal de Serviços, CTPS Digital e presencial; o 158 é "teleatendimento" para "dúvidas, reclamações ou sugestões"; o 0800 726 0207 não aparece | FATO | S-11 (25/09/2026) | TO | F | A | Atualização | = |
| AF-24 | Página "Atendimento" da CAIXA (lida em 16/11/2026): 0800 726 0207, "Atendimento referente a PIS, Benefícios Sociais, FGTS e Cartão Social. O atendimento eletrônico está disponível 24 horas por dia, 7 dias por semana. O atendimento humano ocorre de segunda a sexta-feira, das 8h às 21h, e aos sábados, das 10h às 16h". **O bloco não nomeia o seguro-desemprego** | FATO | S-13 (16/11/2026) | TO (cliente HTTP comum) | CAIXA-geral | A | Nova leitura; ligação de teste | P/C |
| AF-25 | O FAQ da CAIXA indica o 0800 726 0207 para consultar a liberação da parcela, remete concessão e valor ao MTE e qualifica a CAIXA como "Agente Pagador" | FATO / FATO-SN | S-15 (14/11/2026) | v1; SN (v2) | F | M | Reabrir o FAQ | = |
| AF-26 | Um blog afirma que o 0207 "foi utilizado no passado" e que o atendimento passou ao 158; contradito por AF-24 | RELATO-FONTE | S-18 | relato | — | B | — | = |
| AF-27 | Números da CAIXA: Alô CAIXA, SAC 0800 726 0101, Ouvidoria 0800 725 7474, Denúncias, 111 (v1). **Central 0800 726 2492:** "Central de Atendimento a Clientes portadores de deficiência auditiva e de fala [...] disponível 24 horas por dia, sete dias por semana, com abrangência nacional, para prestar informações, atender solicitações e possibilitar outros atendimentos"; na página Libras, "Para esclarecer suas dúvidas sobre produtos e serviços, suporte tecnológico, informações, reclamações". **Libras/ICOM**: "atendimento do SAC CAIXA e também em nossas Agências, Lotéricas e Correspondentes". Tecnologia, autenticação e cobertura do SD do 2492: **não informadas**. Números divergentes em agregadores (0800 882 2492; 0800 726 2592) são erro de transcrição | FATO + AUSÊNCIA | S-13, S-16, S-85, S-86 | TO (v3); v1 (demais números) | CAIXA-geral | A (texto) / B (equivalência) | TTY de teste; LAI | P/C (A-16, B-16) |
| AF-28 | Em 02/10/2012, a CAIXA lançou o Atendimento CAIXA ao Cidadão (0800 726 0207) para "PIS, seguro-desemprego" e outros; "A expectativa do banco é receber 250 mil ligações por dia" (expectativa de **demanda** para o canal inteiro); humano de segunda a sexta, 8h–22h, e sábado, 10h–16h, em 2012. S-17 reapresenta o número como "dimensionado para suportar", sem fonte. **Não há fonte oficial atual sobre capacidade** | RELATO-FONTE (reprodução secundária da Agência Brasil) + INFERÊNCIA | S-102 (04/10/2012); S-22, S-23; S-17 | DI (reprodução secundária); imprensa | CAIXA-geral | M | Original da Agência Brasil; dados de capacidade da CAIXA | C (C-8) |
| AF-29 | O 158 é canal de **orientação** e de **agendamento** do presencial ("deverá ser feito pela central 158"). Nenhuma fonte oficial diz que ele protocola requerimento ou recurso. Horário e operador: NL | FATO + AUSÊNCIA | S-11, S-12 | TO | F, D | A (função) / B (horário) | Página oficial do 158 | = |
| AF-30 | Segundo S-17: URA DTMF linear, mensagens pré-gravadas, CPF digitado; conteúdo contraditório ("status do benefício, pendências e orientações" × "sem detalhamento de status, motivo ou ação"). Nenhuma transcrição | RELATO-FONTE | S-17 | S17 | URA/F | B | Gravação ou transcrição datada | = |
| AF-31 | Conflito de identificação: CPF (S-17) × "opção 5" com NIS (blog de data incerta) | RELATO-FONTE | S-17, S-19 | S17; relato | URA | B | Ligação de teste | = |
| AF-32 | Segundo S-17 (painel 01/10–29/12/2025): 670.685 **chamadas**; pico de 46.826 em 15/10/2025; duração média de 49,4 s; 81.244 repetidas pelo mesmo CPF no mesmo dia (12,11%, taxa derivada); custo de R$ 0,0414. Chamadas não são comparáveis a requerimentos nem a atendimentos projetados | RELATO-FONTE + INFERÊNCIA | S-17 | S17 | URA/F | B | Dados oficiais via LAI | = |
| AF-33 | Segundo S-17: N1, N2, back-office do MTE, Ouvidoria "reativa", treinamento e monitoria | RELATO-FONTE | S-17 | S17 | URA/F | B | TR do contrato de atendimento | = |
| AF-34 | Segundo S-17: sequência SISDE → SIISO → sistemas do MTE → CNIS; SISDE com definição inconsistente | RELATO-FONTE | S-17 | S17 | URA | B | Documentação da CAIXA | = |
| AF-35 | Segundo S-17: códigos B1 (CAIXA), B5 (Judiciário), B6 (MTE); a CAIXA "não possui autonomia" para B5 e B6 | RELATO-FONTE | S-17 | S17 | URA | B | Normativos FP128/FP051 | = |
| AF-36 | B1 corresponde ao bloqueio preventivo do 5.3.23, e B6 ao bloqueio pedido pelo MTE | HIPÓTESE | S-17, S-04 | — | URA | B | Tabela oficial de códigos | = |
| AF-37 | Segundo S-17: "ausência de callback" sem método; espera "30-180 segundos" de elaboração própria; abandono "registrado continuamente pelo ACD [...] mas não é hoje extraído"; FCR proxy de 87,89%. S-17 não relata ligação de teste | RELATO-FONTE | S-17 | S17 | URA | B | Relatórios de ACD | = (A-28) |
| AF-38 | Segundo S-17: "atendentes orientam o cidadão a buscar o MTE; o MTE redireciona o cidadão à Caixa"; 2 de 3 URLs de relatos não se referem à CAIXA. "Ping-pong" é [INTERPRETAÇÃO] | RELATO-FONTE + INTERPRETAÇÃO | S-17 | S17 | URA/F | B | Pesquisa com usuários | = |
| AF-39 | Segundo S-17: normativos FP128 e FP051 e repositório "Chat CAIXA" | RELATO-FONTE | S-17 | S17 | URA | B | Confirmação da CAIXA | = |
| AF-40 | Segundo S-17: 7 de 12 dados violam o princípio once-only | RELATO-FONTE | S-17 | S17 | URA | B | Observação | = |
| AF-41 | O mecanismo pelo qual a URA lê a situação da parcela (base interna alimentada por lotes ou consulta online) **não está descrito** em C07, C11 nem D20. S-17 afirma, sem documentação anexa, que a CAIXA "já consome APIs internas e externas no canal URA" (caso SIISO → SISDE): **alegação de fonte única não verificada**. Busca sem corroboração: "SIISO Caixa sistema SISDE integração", "SIISO Caixa", "SISDE Caixa" (só SISDEPEN, sem relação); catálogo Conecta gov.br sem API de Seguro-Desemprego (snippet) | RELATO-FONTE + AUSÊNCIA + HIPÓTESE | S-04, S-05, S-97, S-17, S-106 | IA; S17; SN; NL | URA | B | Documentação técnica; ACT; LAI | C (A-11, B-12) |
| AF-42 | DOU de 28/08/2026: contrato CAIXA 07692/2026 com a Speedmais (CNPJ 22.148.707/0001-82); atendimento "multi-sites", multimeios, sobre "produtos, serviços e sistemas sob gestão da CAIXA"; R$ 122.036.712,24; 24 meses a partir de 20/10/2026 | FATO | S-79 | TO | CAIXA-geral | A | Retificação | = |
| AF-43 | O contrato da Speedmais cobre o 0800 726 0207 | HIPÓTESE (sem evidência) | S-79 | — | — | B | Edital ou TR da Licitação 0328/2024 | = (fora do mapa, B-10) |
| AF-44 | Histórico: Indra (2014, SP); BS Tecnologia (Brasília, 2019–2021) | RELATO-FONTE | S-26, S-27 | imprensa | CAIXA | M | Extratos no DOU | = |
| AF-45 | PE 013/5688-2024: avisos no DOU (12/01 e 02/02/2024); vencedor NL | FATO + AUSÊNCIA | S-80 | TO | CAIXA-geral | A (aviso) | Portal de licitações da CAIXA | = |
| AF-46 | Unidades CAIXA: Centralizadora Nacional de Atendimento em Telesserviços, centralizadora de SP, CERATs | RELATO-FONTE | S-26, S-27 | imprensa | CAIXA | M / B (dono do 0207) | Organograma oficial | = |
| AF-47 | Em 2024 a CAIXA "estava contratando" contact center SaaS com IA; fornecedor NL | RELATO-FONTE | S-29 | imprensa | CAIXA-geral | M | Contrato | = |
| AF-48 | Não há evidência pública de voicebot ou IA na URA do SD até 11/2026 | INFERÊNCIA + AUSÊNCIA | S-17, S-30, S-31 | imprensa | URA | M | Anúncio oficial | = |
| AF-49 | Telecom, plataforma de URA, ASR/TTS, CRM, gravação e WFM: NL (imprensa, alertalicitacao, Atlas Público; 14/11/2026). PNCP e licitacoes.caixa.gov.br não pesquisados | AUSÊNCIA | notas v1 | NL | URA | — | Portal da CAIXA | = |
| AF-50 | Decreto 13.135/2026 (09/10/2026; DOU de 13/10/2026; vigência em 20 dias, ~02/11/2026): espera de "até vinte segundos para, no mínimo, 80%" e "até trezentos segundos para as demais" (art. 15, I); humano "das oito às vinte horas [...] sete dias por semana" (art. 14, § 1º); retorno em até 300 s na interrupção (art. 14, § 3º); "cinco níveis de atendimento" no máximo (art. 16) | FATO | S-66 (Planalto), S-99 (MJSP) | TO (trechos curtos; DOU via in.gov.br NL) | Potencial | A (texto) | Divergência com o DOU | C (nível: TO, não "integral") |
| AF-51 | Âmbito do decreto: SAC "nas relações de consumo" (art. 1º); par. único, sujeitos: I, fornecedores "de produtos e serviços regulados pelo Poder Executivo federal que se enquadrem nos critérios estabelecidos pela agência ou pelo órgão regulador competente"; II, os que "ofertem ou prestem, por meio de plataformas ou outros meios digitais, serviços financeiros [...] e que estejam sujeitos à regulação ou à supervisão do Banco Central". Art. 3º: SAC é atendimento "por canais telefônicos ou [...] eletrônicos". O decreto não define "fornecedor" e não usa "serviço público" nem "benefício". **Incidência sobre o 0207: PENDENTE.** Critérios do regulador e manifestação da Senacon ou do BC: NL ou não pesquisados | FATO + AUSÊNCIA | S-99, S-66 | TO | — | A (texto) / B (incidência) | Manifestação da Senacon ou do BC; precedente | C (A-1) |
| AF-52 | Lei 13.460: aplica-se à administração direta e indireta; protege o "usuário" de "serviço público"; "decisão administrativa final" em 30 dias (art. 16); "não afasta" o CDC "quando caracterizada relação de consumo" (art. 1º, § 2º, II). Decreto 9.492, art. 2º, II, alcança empresas públicas "incluídas aquelas que explorem atividade econômica". A matriz "benefício × conta" é **hipótese de enquadramento** | FATO + HIPÓTESE | S-37, S-74, S-93 | TO; DI (NT) | Prog. | A (textos) / B (enquadramento) | Orientação da CGU; precedente | C (A-15, B-15) |
| AF-53 | Res. CMN 4.860/2020: a ouvidoria atua "em última instância" (art. 3º, I); o SAC é canal primário; "excepcionalmente" trata demanda que não passou por ele; 10 dias úteis. Res. CMN 4.949/2021 só em reprodução | FATO / PROV-R | S-75, S-39 | TO; RNO | CAIXA-geral | A / M | Versão consolidada | = |
| AF-54 | Ouvidoria do MTE, 2º semestre de 2025: o SD foi o 3º assunto, com 3.444 manifestações | FATO-SN | S-42 | SN | Prog. | M | Leitura do PDF | = |
| AF-55 | Ranking do BC, 2º tri/2025: CAIXA em 11º, segundo agregador; índice não confirmado | RELATO-FONTE | S-43 | agregador | CAIXA-geral | B | Painel do BCB | = |
| AF-56 | Farra Brasil 14 (PF). **1ª fase** (15/04/2025): 23 mandados, 7 municípios do RJ; a organização "cooptava funcionários da Caixa Econômica e de Lotéricas" para acessar contas sociais no CAIXA Tem; as fraudes "também atingem o FGTS e o Seguro Desemprego de trabalhadores, todos geridos por meio do aplicativo"; como contexto, ressarcimento de "cerca de 2 bilhões" em ~749 mil contestações desde abr/2020. **2ª fase** (19/09/2025): 6 prisões preventivas; mais de R$ 300 mil a um único funcionário cooptado; atuação conjunta com a "**Centralizadora Nacional de Segurança e Prevenção à Fraude**" da CAIXA. **Nenhuma proporção, modalidade ou menção a 0800, URA ou telefone** | FATO + AUSÊNCIA | S-81, S-82 | TO (2ª fase promovida de SN) | Contas CAIXA Tem | A | — | P/C (A-22, C-9) |
| AF-57 | Labor Fictus (06/05/2026): só imprensa (a página do MTE exige login; release da PF NL). RedeX: NÃO VERIFICADO | RELATO-FONTE | S-46, S-83, S-47 | imprensa | F | M / B | Release oficial | = |
| AF-58 | Spoofing de 0800 da CAIXA com roteiro "conta CAIXA Tem bloqueada" (imprensa 2024–2026). Nenhum alerta oficial nem caso verificável que cite o 0207 em golpe ligado ao SD (buscas de 16/11/2026, no Anexo) | RELATO-FONTE + AUSÊNCIA | S-48, S-15, S-84 | imprensa; SN | CAIXA-geral | M / B | Alerta oficial | = |
| AF-59 | Phishing que usa "seguro-desemprego" (secundário); alerta oficial do eSocial (06/06/2025) | RELATO-FONTE + FATO | S-49, S-64 | imprensa; TO | F | M | Alerta do MTE | = |
| AF-60 | **Defesos até 31/10/2025:** compete ao INSS "receber e processar os requerimentos, habilitar os beneficiários e apurar irregularidades", inclusive os pendentes (Lei 15.399, art. 2º). **Defesos a partir de 1º/11/2025:** MTE (Lei 10.779, art. 2º, red. Lei 15.265). **A lei não trata** de defeso que atravessa a data, de pedido tardio nem de recurso, reemissão ou revisão do legado; o art. 3º remete as "normas de transição" ao CODEFAT. Os 998.706 requerimentos vêm da imprensa | FATO + AUSÊNCIA + RELATO-FONTE | S-68, S-69, S-70, S-50 | TO; imprensa | P | A (competência) / — (casos-limite) / M (volume) | Res. 1.027; página do INSS | C (B-13) |
| AF-61 | Pescador: validade "a partir da segunda terça-feira" após o lote (C07); R$ 874,5 mi retroativos a 149 mil pescadores (imprensa) | FATO + RELATO-FONTE | S-04, S-50 | IA; imprensa | P | A / M | Dados do MTE | = |
| AF-62 | Formal: ~580 a 672 mil **requerimentos** por mês em 2025, base BGSD, via IJSN | RELATO-FONTE (técnica) | S-51 | DI (v1/v2) | F | M | Painel do MTE | = |
| AF-63 | 2.772 resgatados em 2025 (Agência Gov); Res. 1.043/2026 alterou o art. 50 da 957 [PROV-R]; ampliação para até 6 parcelas (imprensa) | FATO + PROV-R + RELATO-FONTE | S-52, S-53, S-03 | TO; RNO; imprensa | R | A / M | Texto da Res. 1.043 | = |
| AF-64 | TIC Domicílios 2025 (10 anos ou mais; coleta presencial de mar a set/2025): ~28 mi de não usuários (16 mi com 60+; 20 mi com até o fundamental; 47% sem habilidade). **Indicador C16A** ("Usuários de Internet, por acesso exclusivo ou simultâneo por telefone celular e computador"; base: total de usuários de Internet): "apenas telefone celular" = 65 no total, 62 na área urbana e **83 na área rural**. Não confundir com o C16B (47% rural, snippet). 39% dos usuários pelo celular "viram seu pacote de dados esgotar"; 18% e 12% (gov.br para ou por outra pessoa). **Contexto populacional; não mede uso da URA** | FATO | S-54, S-100, S-101 | DI (resumo e tabela); SN (C16B) | Transversal | A (números) / B (como evidência de ator) | Microdados | C (A-17) |
| AF-65 | O empregador transmite pelo Empregador Web com ICP-Brasil (Res. 957, art. 40) [PROV-R, v1]; o doméstico informa o CPF do empregador [FATO-SN; página com HTTP 404] | PROV-R + FATO-SN | S-03; snippet | RNO; SN | F; D | M / B | — | = |
| AF-66 | A homologação sindical deixou de ser obrigatória (Lei 13.467/2017) | FATO | S-57 | v1 | F | M | CLT vigente | = |
| AF-67 | Greve dos empregados da CAIXA desde 10/09/2026; TST fixou 60% de efetivo mínimo | RELATO-FONTE | S-58 | imprensa | CAIXA-geral | M | Decisão do TST | = |
| AF-68 | Em 2020, MPF, MPT e DPU ajuizaram ACP contra União, Dataprev e CAIXA (Auxílio Emergencial) | FATO | S-44 | v1 | Outro programa | M | — | R (leitura v1) |
| AF-69 | Condenações da União (fraude no saque) e da CAIXA (PIS vinculado a outra pessoa). Datas pendentes | FATO (datas não confirmadas) | S-41, S-40 | v1 | F | M | Inteiro teor | = |
| AF-70 | Pagamento: "Depósito em conta de banco informado pelo próprio trabalhador"; poupança CAIXA; Poupança Social Digital; cartão; "não é admitida conta salário ou conjunta". TED [FATO-SN]. Pix NL. Rede física (v1) | FATO + FATO-SN + AUSÊNCIA | S-11, S-14, S-15 | TO; SN; v1 | F | A / M | Atualização | = |
| AF-71 | O SAC da CAIXA usa CSAT; resposta em 7 dias (2024) | RELATO-FONTE | S-29 | imprensa | CAIXA-geral | M-B | Relatório da CAIXA | = |
| AF-72 | Nomenclatura legada: "Ministério do Trabalho e Previdência" (Res. 957); "DATAPREV/SEPRT" (C07 de 2026) | INFERÊNCIA | S-03, S-04 | RNO; IA | Prog. | A (C07) / M (Res.) | — | = |
| AF-73 | Personas de S-17 (ilustrativas) | HIPÓTESE | S-17 | S17 | URA | B | Pesquisa com usuários | = |
| AF-74 | A BS Tecnologia estaria "em recuperação judicial" | RELATO-FONTE | S-28, S-60 | SN | — | B | Consulta processual | = |
| AF-75 | Recurso "no portal de serviços ou no aplicativo da Carteira de Trabalho Digital" ou presencialmente nas SRTE (e no SINE); "120 dias contados da data da notificação"; análise "em regra… em torno de 30 dias"; agendamento "pela central 158" | FATO | S-12 (25/09/2026) | TO | F, D | A | Atualização | = |
| AF-76 | Fora do horário humano publicado, o 0207 oferece só atendimento eletrônico; callback ou fila fora do horário não verificados | FATO (horário, AF-24) + INFERÊNCIA | S-13 | TO | URA | A (horário) / M (só eletrônico) | Ligação de teste fora do horário | P |
| AF-77 | A CGU teria apontado R$ 149 mi em possíveis pagamentos irregulares (2018) | RELATO-FONTE | S-63 | agregador | F | B | Relatório da CGU | = |
| AF-78 | *(reservado, não usado)* | — | — | — | — | — | — | — |
| AF-79 | A pessoa cujo CPF foi usado em fraude pode descobrir isso ao consultar a URA ou o app | INFERÊNCIA | S-46 | — | F | B | Casos documentados | = |
| AF-80 | Familiares ligam no lugar do beneficiário, digitando o CPF dele | HIPÓTESE | S-54 (contexto) | — | URA | B | Regra da CAIXA para terceiros | = |
| AF-81 | Refugiados podem trabalhar formalmente; barreiras na URA são hipótese | FATO + HIPÓTESE | S-56 | v1 | F | M / B | Relatos | = |
| AF-82 | LGPD, art. 20 (revisão de decisão automatizada; texto não reverificado). Ação da ANPD: **busca nunca feita** | FATO + AUSÊNCIA (busca não feita) | S-37b | v1 | Prog. | M / — | Busca em anpd.gov.br | = |
| AF-83 | Anatel liberou o código 111 para a CAIXA (2020, imprensa); nenhuma ação sobre spoofing do 0207 localizada | RELATO-FONTE + AUSÊNCIA | S-27b | imprensa | CAIXA-geral | M / B | Ato da Anatel | = |
| AF-84 | Advogados e despachantes atuam em contestações e casos B5 | HIPÓTESE (**sem fonte**) | — | — | — | B | Busca em tribunais | = |
| AF-85 | No Reclame Aqui, as reclamações encontradas recaem sobre o MTE e ex-empregadores (amostra não sistemática) | RELATO-FONTE | S-59 | relato | F | B | Busca sistemática | = |
| AF-86 | ENCCLA 2025 e Aliança contra Fraudes Bancárias Digitais: documentos não lidos | RELATO-FONTE | S-65 | SN | — | B | Leitura dos produtos | = |
| AF-87 | C07, 5.3.5.1: o sistema da CAIXA "poderá executar batimentos" com a base CPF da RFB; havendo incompatibilidade, as parcelas são "devolvidas ao Ministério"; devolução automática ou pelo Portal de Demandas | FATO | S-04 | IA | C07 | A | Convênio RFB/Serpro–CAIXA | = |
| AF-88 | C07, 5.3.8.17: "Diariamente, em dias úteis, a CONTRATADA enviará à DATAPREV/SEPRT arquivos de movimento diário liquidado"; o MTE devolve relatórios sintético e analítico | FATO | S-04 | IA | C07 | A | Leiaute | = |
| AF-89 | Contrato 11/2021 (05/04/2021–05/04/2026, 60 meses "sem a possibilidade de prorrogação"): item "Atendimento em Canal Telesserviços (URA)", **R$ 0,53** na assinatura (cl. 3.1, f); R$ 0,68 × 48.974.350 = R$ 33.302.558,00 (AP7, 4º reajuste, 08/07/2025); R$ 34.771.788,50 = R$ 0,71 por unidade a partir de 16/12/2025 (AP8, 26/02/2026). 48,97 mi é **projeção** para 60 meses. Valores contratuais "meramente estimativos", pagos pelos "quantitativos de serviços efetivamente prestados" (cl. 3.3). **Quantidades executadas e valores pagos: NL.** O item **não consta do C07** examinado. O vínculo com o 0207 é provável, **não documentado** | FATO + AUSÊNCIA + INFERÊNCIA | S-97, S-06, S-77 | IA; DI | URA (SD) | A (textos) / M (vínculo com o 0207) | Relatórios do 7.1.8.21; faturas; LAI | C (A-13, B-6) |
| AF-90 | Contas suprimento remuneradas pela Selic, repassada ao contratante (C07, 5.11); Selic como "receita do FAT" [PROV-R]; Selic sobre saldo negativo quando a CAIXA adianta recursos (5.18); repasse "com 3 (três) dias úteis de antecedência" (5.7) | FATO + PROV-R | S-04, S-03 | IA; RNO | C07 | A / M | — | = |
| AF-91 | C07, 5.3.17.1: lote fechado "até 60 (sessenta) dias após o vencimento das parcelas"; recursos devolvidos "até dia 10 do mês posterior". Res. 957, art. 65, § 1º: fechamento em até 67 dias da disponibilização [PROV-R]. **A relação entre os marcos não é explicitada, e "vencimento" não está definido nos textos lidos** (os leiautes não foram publicados). **[HIPÓTESE], não risco calculado:** se "vencimento" fosse o fim da validade de 67 dias, o fechamento contratual poderia chegar a ~127 dias da disponibilização | FATO + PROV-R + HIPÓTESE | S-04, S-03 | IA; RNO | C07 | A (textos) / B (hipótese) | Definição de "vencimento" nos leiautes | C (A-12) |
| AF-92 | C07, 4.6.1.1: subcontratação "limitada aos serviços acessórios como exemplo, serviços jurídicos, cobrança, atendimento ao público, serviços de tecnologia da informação", que "não integram o objeto" (4.6.1.2) | FATO | S-04 | IA | C07 | A | — | = |
| AF-93 | C07, 5.3.24.2: "O OPERADOR/CAIXA se compromete a, quando tratar os dados obtidos pelo CONTROLADOR/CONTRATANTE, fazê-lo apenas para a finalidade pretendida, qual seja a operacionalização de pagamentos de benefícios do Programa Seguro-Desemprego"; 5.3.24.3, tratamento "somente para executar as suas obrigações contratuais". C11, 15.2: redação idêntica. **O papel operador/controlador vale para o pagamento; não se transfere ao atendimento telefônico**, cujo papel LGPD não está em documento | FATO + AUSÊNCIA | S-04, S-97 | IA | C07 (pagamento) | A (pagamento) / — (URA) | Cláusula ou RIPD sobre o atendimento | C (B-11) |
| AF-94 | Encarregados LGPD: CAIXA nomeia encarregado no Aviso de Privacidade, com e-mail encarregado.lgpd@caixa.gov.br (DI); a CAIXA Cartões tem encarregado separado [FATO-SN]. MTE: Subsecretário de Análise Técnica, Portaria MTE 908/2024 [FATO-SN]. Política de gravação, base legal por finalidade e autenticação na URA: **NL** | FATO + FATO-SN + AUSÊNCIA | S-88, S-89, S-90 | DI; SN | CAIXA-geral; Prog. | A (CAIXA) / M (MTE) | LAI aos encarregados | P/C |
| AF-95 | Serviço do BC: "O Banco Central não interfere no seu caso individual"; "A resposta à reclamação é dada pelos bancos"; prazo de 10 dias úteis (com divergência interna) | FATO | S-76 (30/01/2026) | TO | CAIXA-geral | A | Atualização | = |
| AF-96 | Pescador: RGP "devidamente atualizado" há pelo menos 1 ano; notas de venda ou contribuição; biometria e CadÚnico; apoio das entidades de pesca habilitadas; o MPA garante ao MTE acesso ao RGP; entrevista da Fundacentro (página do MTE) | FATO | S-69, S-70, S-73 | TO | P | A | — | = |
| AF-97 | Lei 15.399/2026: art. 3º, o CODEFAT define "normas de transição" e a validação para defesos desde 1º/11/2025, admitida validação remota ou presencial; art. 7º, transição de autenticação para defesos iniciados de 1º/11/2025 a 31/10/2026, substituível por validação biométrica presencial ou "por meio de bases de dados governamentais" (§ 1º, I) ou por mecanismos do regulamento do MTE (III; o II foi vetado); a falta temporária de autenticação não impede protocolo, processamento ou pagamento (§ 2º); "um fator" × "2 fatores" no texto lido pela ferramenta, **inconsistência não resolvida**; art. 8º vetado; art. 10, pagamento excepcional de defesos anteriores a 2026, em até 60 dias da "plena regularidade", fora do art. 5º da Lei 10.779; art. 11, vigência na publicação (DOU de 05/05/2026). Provedores das bases não nomeados; menção a TSE/CNH (Lei 10.779, art. 1º, § 10) só por paráfrase da ferramenta. A lei não menciona a CAIXA | FATO + AUSÊNCIA | S-68, S-69 | TO | P | A (texto) / B (TSE/CNH) | DOU de 05/05/2026; Mensagem de veto | C (B-13, C-7) |
| AF-98 | gov.br "Cadastrar recurso": modalidades "Formal ou trabalhador Doméstico"; a página do doméstico deu HTTP 404 | FATO + AUSÊNCIA | S-12 | TO | F, D | A | — | = |
| AF-99 | Metadados de S-17: painel 01/10–29/12/2025, extraído em 21/04/2026, "Dataset anexo" **não publicado**; personas baseadas em ouvidoria e Reclame Aqui; 81.244 rotulado "ping-pong" | RELATO-FONTE (sobre a fonte) | S-17 | S17 | URA | A (o que a fonte diz) | — | = |
| AF-100 | D20: item "DaaS (API) - Dados como Serviço" (18 mi de requisições; R$ 215.050,00), "via tecnologia de Web Services", sob gestão da DTI. **Consumidor não identificado; a CAIXA não é mencionada** | FATO + AUSÊNCIA | S-05 | IA | D20 | A | Ordem de serviço da DTI | = |
| AF-101 | Decreto 13.135: "É obrigatória a acessibilidade, de forma ampla, aos canais do SAC mantidos pelos fornecedores de que trata este Decreto, para uso da pessoa com deficiência" (art. 10); "Caberá à agência ou ao órgão regulador competente dispor sobre a acessibilidade nos canais do SAC" (par. único); IA na triagem com opção humana (art. 3º, § 3º); sete dias corridos (art. 21); canal eletrônico 24h (art. 12). Não menciona Libras | FATO | S-99, S-66 | TO | Potencial | A (texto) | DOU | C (par. único) |
| AF-102 | C07, 7.39: contra glosa improcedente, a CAIXA "poderá recorrer ao Secretário de Proteção ao Trabalhador" em 30 dias | FATO | S-04 | IA | C07 | A | — | = |
| AF-103 | Dotação do C07: fonte 1000, ação 00M4 (11.2); C11: UGR 400045, PTRES 89287. A fonte 1000 não é identificada como fonte do FAT | FATO + INFERÊNCIA | S-04, S-78 | IA; DI | C07 | A / M | Tesouro Gerencial | = |
| AF-104 | C07, 5.3.13.3: "ressarcimento administrativo integral" se a CAIXA for incluída indevidamente no polo passivo | FATO | S-04 | IA | C07 | A | — | = |
| AF-105 | Resgatado: verificação "quando couber" pela Auditoria-Fiscal (Res. CODEFAT 467/2005, reprodução; SINAIT) | PROV-R + RELATO-FONTE | S-96 | RNO | R | M | Norma vigente | = (rótulo) |
| **AF-106** | Contrato 11/2021 (SEI 14803432; Processo 19965.126175/2020-28; assinado em 05/04/2021). Projeto Básico (SEI 14767695), 7.1.8.20: "Dentre os canais de atendimento ao trabalhador, a CONTRATADA realiza o atendimento por meio de Canal de Telesserviços, exclusivamente por meio do atendimento eletrônico via URA - Unidade de Resposta Audível, que disponibiliza informações sobre a situação das parcelas e pagamentos do Programa Seguro-Desemprego"; 7.1.8.21, "relatório analítico das ligações recebidas, conforme leiaute definido entre as partes"; 7.1.23.5, atendimento a beneficiários bloqueados. Anexo V, "Leiaute do Arquivo analítico mensal de Atendimento Telesserviços URA", listado mas **não publicado**. "0800", "telef" e "chamada" não ocorrem no texto extraído. A tabela de quantidades (10.1.1) não aparece no texto extraído. **[INFERÊNCIA]:** o atendimento humano não era remunerado por esse item; a unidade provável era a "ligação recebida" | FATO + AUSÊNCIA + INFERÊNCIA | S-97 | IA (PDF de 30 p., texto extraído) | URA (SD) | A (texto) / M (inferências) | Anexo V; relatórios mensais | N |
| **AF-107** | Regimento Interno das SRTE (Portaria MTE 1.107/2025, alterada pelas Portarias 1.249/2025 e 1.748/2025; compilação no gov.br): art. 26, I, Seções de Proteção ao Trabalhador coordenam as atividades de seguro-desemprego; art. 27, VIII, "analisar recursos contra indeferimento da concessão do benefício do seguro-desemprego e do abono salarial"; art. 27, XI, subsidiar a fiscalização de empresas com indícios; arts. 32, XV, 33, XIV, e 36, XII, "recepcionar e analisar recursos contra indeferimento"; arts. 32, XIV, e 7º, XII, habilitação; arts. 7º, XI, e 8º, XVIII, "cadastrar recursos administrativos no sistema operacional do seguro-desemprego"; art. 30, "Setor de Suporte à Central de Atendimento Telefônico", que acompanha "a central de atendimento telefônico deste Ministério". **Não diz quem decide formalmente** | FATO + AUSÊNCIA | S-98 | TO (PDF baixado; busca por termos; não conferido no DOU) | F, D | A (análise) / — (decisão) | Regimento da SPT; portaria de delegação | N |
| **AF-108** | NT CGU 989/2025 (processo 00190.103127/2025-56): monitoramento de fluxos internos de ouvidoria; item 4.3, o SISOUV "abrange [...] empresas estatais, sejam prestadoras de serviço público ou exploradoras de atividade econômica"; item 4.26, encaminhamento de manifestação sobre "assunto alheio às competências" (Decreto 9.492, art. 16, §§ 3º–4º). Busca no texto por "consum", "banc", "financeir", "CAIXA", "misto" e "híbrid": **nenhuma ocorrência** sobre CDC, bancos, CAIXA ou demanda mista | FATO + AUSÊNCIA | S-93 | DI (PDF extraído) | Prog. | A | Outra orientação da CGU | N |
| **AF-109** | Aviso de Privacidade CAIXA (atualizado em 23/09/2024; Conglomerado): finalidades incluem atendimento em "centrais telefônicas", verificação de identidade contra fraude e "atendimento a benefícios e Políticas Públicas como [...] o Seguro-Desemprego"; compartilhamento com prestadores de "autenticação"; RFB para "validar ou complementar"; retenção por "prazo de guarda específico, que pode variar"; lista o 0207; encarregado nomeado. **"Grava"/"gravação" não ocorrem**; não há base legal por finalidade | FATO + AUSÊNCIA | S-88 | DI (HTML baixado) | CAIXA-geral | A | Política de gravação; LAI | N |
| **AF-110** | C07, Cláusula Décima: 10.2, os dados "somente poderão ser utilizados para as finalidades que justificaram seu acesso"; **10.3, "A CONTRATADA poderá tratar os dados pessoais dos beneficiários para fins de ofertas de serviços e produtos adequados aos beneficiários, visando integrá-los e reforçar a política pública e no seu papel enquanto instituição financeira"**; 10.11, registro rastreável de tratamentos (LGPD, art. 37). **[INFERÊNCIA]:** a 10.3 descreve finalidade própria, típica de controlador, em tensão com o papel de operador (5.3.24.2) | FATO + INFERÊNCIA | S-04 | IA | C07 | A (texto) / M (tensão) | Parecer do encarregado; ANPD | N |
| **AF-111** | Identidade documentada para conta e pagamento: CAIXA Tem, "O usuário é o seu CPF" e senha; cadastro com CPF, nome, telefone, nascimento, CEP e e-mail; "Em alguns casos", documento e selfie, "até 48 horas"; troca de e-mail ou telefone só em agência (TO). C07, 5.3.8.12: cartão e senha, biometria cadastrada, documentos na agência, plataformas digitais, saque por chave (IA). CMRI, Decisão 144/2023: a CEF "não está obrigada a adotar os procedimentos de autenticação da conta Gov.BR" (contexto de LAI; TO). Serpro: Datavalid usado pela CAIXA em 2020 no Auxílio Emergencial (SN). **Autenticação na URA 0207: NL** | FATO + FATO-SN + AUSÊNCIA | S-103, S-04, S-104, S-105 | TO; IA; SN; NL | CAIXA-geral; C07 | A (CAIXA Tem; pagamento) / — (0207) | Ligação de teste; LAI | N |
| **AF-112** | Res. CODEFAT/MTE 1.029, de 04/11/2025, "dispõe sobre a aplicação do processo de Gestão de Riscos do Ministério do Trabalho e Emprego nas políticas públicas do FAT". É pista para a "Análise de Riscos", **não verificada** | FATO-SN (agregador) | S-107 | SN | Prog. | B | Texto oficial | N |
| **AF-113** | Res. CODEFAT/MTE 1.027/2025 (pescador): ementa em reprodução, com data divergente (04/11 ou 10/11/2025) e DOU indicado em 24/11/2025; alterada pela Res. 1.035, de 25/02/2026 (prazo de requerimento até o último dia do defeso para defesos iniciados até 30/06/2026; reprodução e notícia) e, segundo **fonte única não oficial**, pela Res. 1.045 (DOU extra de 08/10/2026). PDL 569/2026 pretende sustar partes. **Texto oficial NL** (in.gov.br "socket hang up"). Nada sobre notificação, recurso ou biometria do pescador é afirmado | AUSÊNCIA + RELATO-FONTE | S-109, S-92 | NL; RNO; SN | P | B | DOU | N |

---

## 6.8 Lacunas, tensões e decisões em aberto

> **Prioridade da próxima verificação.** Quatro pontos sustentam conclusões centrais sem confirmação:
> - o conteúdo e a autenticação da URA (AF-30 a AF-41), que vêm de S-17;
> - a autoridade que decide o recurso (PI-69);
> - o texto oficial da Res. 957 e da Res. 1.027 (B-14);
> - a incidência do Decreto 13.135 (AF-51).
>
> Coluna "Como obter": **LAI** = pedido via Lei de Acesso à Informação; **Navegador** = leitura humana em navegador, porque as ferramentas automáticas foram bloqueadas; **Chamada de teste** = ligação documentada, com data, hora e transcrição; **Busca** = pesquisa ainda não feita.

### Lacunas de informação

| # | Lacuna | Onde provavelmente está a resposta | Como obter | Status v3 |
|---|---|---|---|---|
| L-01 | Árvore real da URA (teclas, rótulos, níveis, opção humana, autenticação CPF × NIS, mensagens) | Ligação de teste; normativos FP128/FP051; roteiro da URA | Chamada de teste; LAI à CAIXA | Aberta. O C11 descreve a função (parcelas e pagamentos) |
| L-02 | Volumes, recontato, abandono (ACD), FCR; dataset de S-17 | Painel URA da CAIXA; relatórios do 7.1.8.21 do C11 | LAI à CAIXA e ao MTE | Aberta. Origem do "250 mil" esclarecida |
| L-03 | Contratada do atendimento humano do 0207; lotes da Licitação 0328/2024 | Edital e TR em licitacoes.caixa.gov.br | Navegador; LAI | Aberta |
| L-04 | Telecom, plataforma de URA, ASR/TTS, CRM, gravação, WFM | Portal de licitações da CAIXA; DOU; PNCP | Busca; LAI | Aberta |
| L-05 | **ETP 2/2026** (o custo da URA está nos R$ 2,25?) e **Anexos I–V do C07** | SEI 19965.202436/2025-28 | LAI ao MTE | Aberta |
| L-06 | API MTE/Dataprev → CAIXA; consumidor do DaaS; base da alegação SIISO → SISDE | ACT MTE–CAIXA (plano de trabalho não aberto); ordem de serviço da DTI | LAI ao MTE e à CAIXA | Aberta. Sem corroboração (busca v3) |
| L-07 | Autoridade que **decide** o recurso; delegação; instância superior | Regimento da SPT; Portaria MTE consolidada nº 1/2025 (não lida); portarias SPT | Leitura pendente; LAI | **Parcial:** análise regional documentada (AF-107) |
| L-08 | Incidência do Decreto 13.135; critérios do BC/CMN (par. único, I); norma do regulador sobre acessibilidade (art. 10) | DOU; Senacon; BC; nota do MJSP | Navegador (DOU); LAI | Aberta. Texto lido em TO |
| L-09 | URA para pescador, doméstico, resgatado e BQ; notificação e recurso do pescador; casos-limite do Defeso | Res. 1.027, 1.035 e 1.045 no DOU; página do INSS sobre o legado | Navegador; LAI ao MTE e ao INSS | Aberta |
| L-10 | Operador e horário oficial do 158 | gov.br (exigiu login); Setor de Suporte à Central (AT-92) | Navegador; LAI | Parcial: unidade de acompanhamento identificada |
| L-11 | Tabela oficial dos códigos B1, B5 e B6; autorização dos bloqueios da Análise de Riscos; autor da cautelar do art. 23, § 4º | Normativo CAIXA; nota técnica SPT/DTI; Res. 1.029/2025 | LAI | Aberta |
| L-12 | Inteiro teor dos Acórdãos 1621/2026 e 135/2024 | pesquisa.apps.tcu.gov.br | Navegador (WAF) | Aberta |
| L-13 | Regras para atendimento telefônico a terceiros e procuradores | Normativos da CAIXA | LAI | Aberta |
| L-14 | Ações de Senacon, ANPD, Anatel, MPF, DPU e Procons sobre a URA | Sites dos órgãos | Busca (a ANPD nunca foi pesquisada) | Aberta |
| L-15 | **Texto oficial da Res. 957/2022** (DOU de 23/09/2022) e das alteradoras | DOU; Portal FAT (HTTP 404) | Navegador; LAI ao CODEFAT | Aberta |
| L-16 | Ranking do BC; MP 1.323; Mensagem de veto da Lei 15.399 | Painel do BCB; Planalto | Leitura pendente | Aberta |
| L-17 | Política de gravação e retenção de chamadas; aviso de gravação no 0207; autenticação na URA; RIPD do MTE; encarregado da Dataprev | Encarregado CAIXA; mensagem inicial da URA | LAI; chamada de teste | Parcial: Aviso de Privacidade lido (silente sobre gravação) |
| L-18 | Quantidades executadas e valores pagos do item URA do C11; Anexo V (leiaute) | Relatórios do 7.1.8.21; faturas; Processo SEI 19965.126175/2020-28 | LAI ao MTE | Parcial: **texto do C11 localizado** (AF-106) |
| L-19 | Forma de acesso da CAIXA à base CPF | Convênio RFB/Serpro–CAIXA | LAI | Aberta |
| L-20 | Releases oficiais das operações Labor Fictus, Seguro Fake, Sala Azul e RedeX; proporção do SD na Farra Brasil 14 | gov.br/pf | Busca; LAI à PF | Aberta |
| L-21 | Empregador público: cobertura de celetistas de estatais | Lei 7.998 e correlatas | Busca | Aberta |
| L-22 | Vínculo e treinamento dos agentes locais do Sine | Convênios MTE–estados e municípios | Busca | Aberta |
| **L-23** | **Tecnologia (TTY, texto), autenticação e cobertura do SD na central 0800 726 2492**; rota de Libras para o 0207 | CAIXA; contratos de contact center | Chamada de teste com TTY; LAI | Nova |

### Tensões e conflitos entre atores

**T-01. CAIXA × MTE: quem responde ao cidadão.** A CAIXA atende os bloqueados (5.3.23.5), e o MTE responde pelos bloqueios que pede (5.3.23.8). Segundo S-17, a CAIXA "não possui autonomia" para B5 e B6. [INTERPRETAÇÃO], limitada ao corpus contratual e a S-17: a obrigação de atender não vem com o poder de resolver.

**T-02. Remuneração × atendimento (pergunta, não tensão comprovada).** Até 04/2026, o atendimento **eletrônico** da URA tinha tarifa própria. Desde 16/04/2026, a tarifa é só por parcela. O atendimento humano não aparece remunerado em nenhum dos dois instrumentos examinados. Se o custo foi incorporado aos R$ 2,25 depende do ETP 2/2026 (L-05). "Atendimento como custo sem receita" é [HIPÓTESE].

**T-03. Antifraude × acesso.** As cautelares sem manifestação prévia [PROV-R] e os bloqueios integrados da Análise de Riscos protegem o FAT. [HIPÓTESE]: geram demanda que a URA não explica.

**T-04. Autosserviço digital × inclusão.** A notificação "poderá" ser só digital, com anuência [PROV-R], e o contexto é de ~28 mi de não usuários de internet. Isso não prova dependência da URA.

**T-05. Novo SAC × natureza de serviço público.** Se o Decreto 13.135 incidir, o horário do 0207 (sem humano aos domingos; sábado das 10h às 16h) seria cotejado com a regra das 8h às 20h todos os dias. A incidência está **PENDENTE**, e nenhuma desconformidade é afirmada.

**T-06. Dataprev × MTE: governança contratual.** O TCU registrou bases divergentes, alteração de dados sem registro e o dever de fiscalizar o contrato.

**T-07. Norma × estrutura.** A Res. 957 [PROV-R] atribui o recurso, "em única instância", a uma unidade extinta. O Regimento SRTE (TO) distribui a análise entre unidades regionais. O C07 de 2026 ainda fala em "DATAPREV/SEPRT".

**T-08. CAIXA × empregados e terceirizados.** Greve em set/2026 e passivo da ex-contratada.

**T-09. Confiança no canal × engenharia social.** O spoofing de 0800 da CAIXA aparece só na imprensa, sem caso oficial ligado ao 0207.

**T-10. Fontes oficiais × blogs.** O blog que diz "substituído pelo 158" é contradito pela página da CAIXA.

**T-11. Prazos de devolução: Res. 957 × C07.** São 67 dias da disponibilização [PROV-R] contra 60 dias do "vencimento" (indefinido). Os ~127 dias são [HIPÓTESE].

**T-12 (nova). LGPD: operadora no pagamento × finalidade própria de ofertas.** O C07 qualifica a CAIXA como operadora, "apenas" para a operacionalização de pagamentos (5.3.24.2). A cl. 10.3 do mesmo contrato a autoriza a tratar dados dos beneficiários "para fins de ofertas de serviços e produtos", finalidade típica de controlador. O Aviso de Privacidade da CAIXA trata o atendimento a benefícios como finalidade própria. [INFERÊNCIA]: o papel LGPD da CAIXA sobre esses dados não é uniforme, e nenhum documento trata do canal telefônico. Não se sabe se a URA ou o atendimento humano do 0207 é usado para ofertas (nenhuma fonte).

**T-13 (nova). Acessibilidade publicada × equivalência não demonstrada.** A CAIXA publica a central 0800 726 2492 e Libras/ICOM para o SAC e a rede física. Nenhuma fonte diz que essas rotas dão acesso às informações que a URA do 0207 fornece.

**T-14 (nova). Escopo publicado × uso documentado.** A página atual do 0207 lista "PIS, Benefícios Sociais, FGTS e Cartão Social", sem nomear o seguro-desemprego. O FAQ (v1), o C11 (URA do SD, sem número) e S-17 sustentam o uso para o SD. A divergência é de documentação, e não prova mudança de escopo.

### Decisões de modelagem em aberto

| # | Pergunta | Opções | Escolha da v3 |
|---|---|---|---|
| D-01 | Sistemas automatizados: atores ou artefatos? | (a) atores; (b) artefatos; (c) híbrido | **(c)**: no inventário e na matriz, só com poder operacional, sem eixo de interesse |
| D-02 | Adversos: quantas tipologias? | (a) quatro; (b) um ator "fraude"; (c) registro de riscos | **(a)**: separa PF (TO) de imprensa |
| D-03 | Fronteira do serviço? | (a) só a URA; (b) jornada inteira do formal; (c) todas as modalidades | **(b)**. A opção (c) exige fechar L-09 |
| D-04 | Operador terceirizado e operador próprio são o mesmo ator? | (a) um "N1"; (b) dois atores | **(a)**, com AT-32 separado como contratante não identificado |
| D-05 | A CAIXA é um ator ou vários? | (a) um; (b) vários | **(b)**: AT-26, AT-27, AT-42, AT-44 a AT-46, AT-77, AT-78; no ecossistema, AT-89 |
| D-06 | O MTE é um ator ou vários? | (a) um; (b) vários | **(b)**: inclui AT-19 (regionais), AT-92 e o papel PI-69 |
| D-07 | Dados de S-17: base ou hipótese? | (a) base; (b) hipótese; (c) "segundo S-17" com teto B | **(c)** |
| D-08 | Vulneráveis por condição ou por barreira? | (a) condição; (b) barreira | **(a)** |
| D-09 | Modalidades como atores distintos? | (a) sim; (b) um beneficiário com atributos | **(a)**: a BQ é "F+BQ" |
| D-10 | Regime normativo do atendimento? | (a) SAC/CDC; (b) Lei 13.460; (c) misto por demanda; (d) **sobreposição possível de regimes numa mesma ligação** | **Nenhuma adotada como fato.** (c) e (d) são **hipóteses de enquadramento**. A NT CGU 989 é silente, e a Lei 13.460, art. 1º, § 2º, II, admite coexistência com o CDC. Ver B-15 |
| D-11 | O FAT é ator ou recurso? | (a) ator; (b) recurso | **(a)**. Atenção: a tarifa sai da fonte 1000 |
| D-12 | Órgãos sem ação encontrada entram no mapa? | (a) sim, como poder latente; (b) só os que agiram | **(a)**: a ANPD nunca foi pesquisada |
| D-13 | Eventos datados entram no mapa? | (a) sim; (b) não | **(a)**: fim do item URA em 04/2026; Speedmais desde 20/10/2026; fim da transição do Defeso em 31/10/2026 |
| D-14 | Empregador: em que quadrante? | (a) "manter satisfeito"; (b) "monitorar" | **(b)**, pela regra única: poder M (O) |
| D-15 | Como representar a Dataprev? | (a) só executa; (b) executora com efeito decisório mediado | **(b)** como [INTERPRETAÇÃO] apoiada em [PROV-R] |
| D-16 | Normas em reprodução? | (a) fato com teto M; (b) pendente até o DOU; (c) **conclusão provisória [PROV-R]** | **(c)** |
| D-17 | Atores sem evidência específica entram? | (a) sim, como HIPÓTESE; (b) não | **(a)** |
| D-18 | A URA mede chamadas, CPFs ou demandas? | (a) chamadas (S-17); (b) "ligações recebidas" (C11, provável); (c) requerimentos (BGSD) | Nenhuma conversão entre unidades |
| **D-19** (nova) | Função normativa sem titular localizado: ator ou papel? | (a) ator com poder presumido; (b) **papel institucional abstrato** | **(b)**: PI-69 |
| **D-20** (nova) | Atores da CAIXA sem vínculo demonstrado com a URA? | (a) no mapa, com condicional; (b) **quadro de ecossistema, fora da matriz** | **(b)**: AT-57, AT-88, AT-89 |

---

## 6.9 Fontes consultadas

**Tipos de fonte** (ver Método):
1. oficial primária;
2. controle;
3. compras;
4. acadêmica/técnica;
5. imprensa;
6. relato, blog ou agregador.

**Níveis de leitura:** DI, TO, IA, RNO, SN, NL; "v1" = leitura de 14/11/2026 não reaberta.

Datas de acesso: 14/11/2026 (v1) ou 16/11/2026 (v2 e v3).

| ID | Fonte | URL | Data | Tipo | Nível (v3) |
|---|---|---|---|---|---|
| S-01 | Decreto 12.764/2025 (estrutura do MTE), Planalto | https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2025/Decreto/D12764.htm | DOU 01/12/2025 | 1 | TO |
| S-02 | Lei 7.998/1990 (compilada), Planalto | https://www.planalto.gov.br/ccivil_03/leis/l7998.htm | consulta em 16/11/2026 | 1 | **DI** |
| S-03 | Res. CODEFAT 957/2022 e alterações, LegisWeb | https://www.legisweb.com.br/legislacao/?id=436595 | 2022–2026 | 1 (conteúdo) | **RNO**; DOU NL |
| S-04 | Contrato 07/2026 MTE–CAIXA (TR 1/2026); ficha PNCP | https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/072026completo.pdf ; https://pncp.gov.br/app/contratos/23612685000122/2026/000012 | 16/04/2026 | 3 | **IA** (Anexos I–V NL) |
| S-04b | Plano de trabalho do ACT MTE–CAIXA | https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/acordos-de-cooperacao-tecnica/caixa_plano_de_trabalho.pdf | — | 3 | NL (não aberto) |
| S-05 | Contrato 20/2024 MTE–Dataprev (TR 40/2024) | https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/pdf/202024completo.pdf | 06/09/2024 | 3 | IA (ANS só na v1) |
| S-06 | 7º Apostilamento ao Contrato 11/2021 (AP7) | https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/SEI_5967939_Termo_de_Apostilamento.pdf | 08/07/2025 | 3 | DI |
| S-07 | Acórdão 1114/2025-Plenário (inteiro teor) | https://portal.tcu.gov.br/data/files/F4/F3/05/69/EB4F6910E5B0C269F18818A8/008.443-2024-6-BD%20-%20Auditoria_abono%20salarial_seguro%20desemprego%20_1_ | 21/05/2025 | 2 | DI (v2); trecho "CGGB... Dataprev" por SN (v3) |
| S-08 | Notícia TCU, Acórdão 1621/2026 | https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais | 02/07/2026 | 2 | TO; inteiro teor NL (WAF) |
| S-09 | Notícia TCU, Acórdão 135/2024 | https://portal.tcu.gov.br/imprensa/noticias/inconsistencias-no-seguro-desemprego-causaram-prejuizo-a-administracao-publica | 2024 | 2 | TO; inteiro teor NL |
| S-10 | Folha PE / O Globo, "R$ 1,9 bilhão" | https://www.folhape.com.br/economia/seguro-desemprego-tcu-encontra-irregularidades-em-r-19-bilhao-pago/314709/ | 01/02/2024 | 5 | imprensa |
| S-11 | gov.br, Solicitar o Seguro-Desemprego | https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego | 25/09/2026 | 1 | TO |
| S-12 | gov.br, Cadastrar recurso | https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego | 25/09/2026 | 1 | TO |
| S-13 | CAIXA, Atendimento (telefones e horários) | https://www.caixa.gov.br/atendimento/Paginas/default.aspx | 16/11/2026 | 1 | **TO** (v3, cliente HTTP) |
| S-14 | CAIXA, Seguro-Desemprego | https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/Paginas/default.aspx | 14/11/2026 | 1 | v1 / SN |
| S-15 | CAIXA, Seguro-Desemprego: perguntas frequentes | https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx | 14/11/2026 | 1 | v1 / SN (não reaberto) |
| S-16 | CAIXA, Libras – Atendimento | https://www.caixa.gov.br/atendimento/libras/Paginas/default.aspx | 16/11/2026 | 1 | **TO** (v3) |
| S-17 | "Diagnóstico e Redesenho do Serviço de Atendimento do Seguro-Desemprego via URA da Caixa" (trabalho final de disciplina de mestrado) | https://alexlopespereira.github.io/idp_governodigital/trabalho_final/seguro-desemprego-ura-caixa.pdf | 2026/1 | 4 (fonte única; sem revisão por pares; dataset não publicado) | DI |
| S-18 | Cidesp (blog) | https://cidesp.com.br/conteudo/0800-do-seguro-desemprego-como-falar-com-o-inss | s.d. | 6 | relato |
| S-19 | Jornal Contábil (blog) | https://jornalcontabil.com.br/noticia/consulta-seguro-desemprego-saiba-como-fazer/ | incerta | 6 | relato |
| S-20 | meutudo (blog) | https://meutudo.com.br/blog/consulta-seguro-desemprego/ | 03/11/2023 | 6 | relato |
| S-21 | Serasa (blog) | https://www.serasa.com.br/blog/cartao-cidadao/ | incerta | 6 | relato |
| S-22 | Infonet, lançamento do 0207 | https://infonet.com.br/noticias/economia/0800-726-0207-e-o-novo-atendimento-da-caixa-ao-cidadao/ | 18/10/2012 | 5 | imprensa |
| S-23 | STIMEPA / Gazeta Online | https://stimepa.org.br/caixa-cria-0800-para-tirar-duvidas-sobre-beneficios-como-pis-e-fgts/ | 02/10/2012 | 5 | imprensa |
| S-24 | Atlas Público (substituído por S-79) | https://atlaspublico.com.br/noticias/caixa-assina-contratos-para-servicos-de-atendimento-e-83212 | 28/08/2026 | 6 | agregador |
| S-25 | alertalicitacao (primária: S-80) | https://alertalicitacao.com.br/!licitacao/DOU-ddfeb6ac986f6066be89 | 01/2024 | 6 | agregador |
| S-26 | IT Forum, Indra | https://itforum.com.br/caixa-economica-federal-fecha-contrato-de-outsourcing-de-r-71-milhoes-com-indra/ | 29/12/2014 | 5 | imprensa |
| S-27 | Metrópoles (S-27b: DCI) | https://www.metropoles.com/brasil/covid-19-call-center-que-atende-caixa-adota-medidas-de-seguranca ; https://www.dci.com.br/economia/telefone-do-auxilio-emergencial/127973/ | 2020 | 5 | imprensa |
| S-28 | Senado, licitação 54522 | https://www6g.senado.leg.br/transparencia/licitacoes-e-contratos/licitacoes/54522/detalhamento/56465 | incerta | 3 | SN |
| S-29 | Consumidor Moderno | https://consumidormoderno.com.br/revista/caixa-economica-federal-dados-retroalimentando-processos/ | 24/04/2024 | 5 | imprensa |
| S-30 | Consumidor Moderno (Genesys, IA) | https://consumidormoderno.com.br/caixa-genesys-ia-orquestracao-gerente-cliente/ | 28/09/2026 | 5 | imprensa |
| S-31 | Correio Braziliense | https://edicao.correiobraziliense.com.br/correiobraziliense/2026/01/12/171068/pdf/A07-ECO-1201-DIG.pdf | 12/01/2026 | 5 | SN |
| S-32 | Decreto 11.034/2022 (revogado) | https://www.planalto.gov.br/ccivil_03/_Ato2019-2022/2022/Decreto/D11034.htm | 2022 | 1 | v1 |
| S-33 | Atlas Público, Decreto 13.135 (substituído); Mattos Filho | https://atlaspublico.com.br/regulacao/dou/decreto-n-13-135-de-9-de-outubro-de-2026-843116 ; https://www.mattosfilho.com.br/unico/novo-decreto-sac/ | 2026 | 6; 5 | agregador |
| S-34 | Brasil de Fato | https://www.brasildefato.com.br/2026/11/02/novas-regras-do-sac-entram-em-vigor-com-exigencia-de-atendimento-humano/ | 02/11/2026 | 5 | imprensa |
| S-35 | Teletime | https://teletime.com.br/13/10/2026/decreto-atendimento/ | 13/10/2026 | 5 | imprensa |
| S-36 | Migalhas | https://www.migalhas.com.br/depeso/466876/novo-decreto-do-sac-automacao-admitida-e-atendimento-humano | 2026 | 5 | imprensa |
| S-37 | Lei 13.460/2017 (S-37b: LGPD) | https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2017/lei/l13460.htm ; https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm | 2017; 2018 | 1 | TO; LGPD v1 |
| S-38 | Res. CMN 4.860 e 5.182 em reprodução | https://www.compliasset.com/?p=10689 ; https://www.legisweb.com.br/legislacao/?id=467879 | 2020–2024 | 6 | RNO |
| S-39 | Res. CMN 4.949/2021, Legismap | https://legismap.com.br/leis-e-normas/resolucao-cmn-n-4-949-de-30-09-2021 | 2021 | 6 | RNO |
| S-40 | TRF3; Sedep (CDC e agente operador) | https://web.trf3.jus.br/acordaos/Acordao/BuscarDocumentoPje/362846590 ; https://www.sedep.com.br/?p=123260 | — | 2; 6 | v1 |
| S-41 | TRF3, indenização por fraude no saque | https://web.trf3.jus.br/noticias/Noticiar/ExibirNoticia/422970-uniao-deve-indenizar-vitima-de-fraude-no-saque-de | incerta | 2 | v1 |
| S-42 | Relatório semestral da Ouvidoria do MTE | https://www.gov.br/trabalho-e-emprego/pt-br/canais_atendimento/ouvidoria/relatorios/relatorio-semestral_atualizado.pdf | 2025 | 1 | SN |
| S-43 | Ranking de reclamações (agregador) | https://passageirodeprimeira.com/ranking-bancos-mais-reclamacoes-2o-trimestre-2025/ | 2025 | 6 | SN |
| S-44 | ACP do Auxílio Emergencial (JFSE) | https://www.enfam.jus.br/wp-content/uploads/backup_covid/2020/06/Previd.-e-outros-A%c3%a7%c3%a3o-Civil-P%c3%bablica.-Corre%c3%a7%c3%a3o-crit%c3%a9rios-de-concess%c3%a3o-e-modos-de-solicita%c3%a7%c3%a3o-do-aux%c3%adlio-emergencial.-Deferimento-parcial.-JFSE.pdf | 2020 | 2 | v1 |
| S-45 | Farra Brasil 14 na imprensa (primária: S-81) | https://www.portaltela.com/noticias/politica/2025/04/22/policia-federal-desmantela-esquema-de-fraude-bilionaria-envolvendo-fgts-e-caixa-economica-federal/ | 22/04/2025 | 5 | imprensa |
| S-46 | Labor Fictus (SBT News; Portal Tela) | https://sbtnews.sbt.com.br/noticia/brasil/operacao-da-pf-mira-fraude-milionaria-no-seguro-desemprego-em-sao-paulo-e-parana | 06/05/2026 | 5 | imprensa |
| S-47 | Seguro Fake, Sala Azul, RedeX | https://dol.com.br/noticias/brasil/noticia-407767-operacao-investiga-fraudes-no-seguro-desemprego.html ; https://blogs.correiobraziliense.com.br/servidor/seguro-desemprego-fraudes-em-dois-estados/amp/ | incertas | 5 | imprensa |
| S-48 | Falsa central e spoofing (Diário do Comércio; Canaltech; Diário do Litoral; Olhar Digital) | https://canaltech.com.br/seguranca/golpistas-enganam-usuarios-do-caixa-tem-com-ligacoes-falsas-de-bloqueio-da-conta/ ; https://olhardigital.com.br/2024/03/17/seguranca/golpe-do-0800-como-funciona-fraude-da-falsa-central/ | 2024–2026 | 5 | imprensa |
| S-49 | Monitor do Mercado | https://monitordomercado.com.br/noticias/265595-golpe-do-seguro-desemprego-se-espalha-e-preocupa-beneficiarios-no-brasil/ | 2025–2026 | 5 | imprensa |
| S-50 | Seguro-defeso na imprensa (COAD; Canal Rural) | https://coad.com.br/home/noticias-detalhe/136213/seguro-defeso-tera-prazos-ampliados-para-requerimento-ate-junho-de-2026 ; https://www.canalrural.com.br/politica/seguro-defeso-retroativo-comeca-a-ser-pago-a-pescadores-artesanais/ | 2025–2026 | 5 | imprensa |
| S-51 | IJSN-ES, boletim do seguro-desemprego | https://ijsn.es.gov.br/Media/IJSN/PublicacoesAnexos/boletins/Seguro_desemprego/Seguro%20Desemprego%20-%20Setembro%20de%202025.pdf | 2025 | 4 | DI (v1/v2) |
| S-52 | Agência Gov, 2.772 resgatados | https://agenciagov.ebc.com.br/noticias/202601/governo-do-brasil-resgata-2-772-trabalhadores-em-acoes-de-combate-ao-trabalho-analogo-a-escravidao-em-2025 | jan/2026 | 1 | TO |
| S-53 | Contábeis, resgatado com até 6 parcelas | https://www.contabeis.com.br/noticias/79185/seguro-desemprego-de-trabalhador-resgatado-passa-a-ter-ate-6-parcelas/ | 2026 | 5 | imprensa |
| S-54 | TIC Domicílios 2025, Resumo Executivo | https://www.cetic.br/media/docs/publicacoes/2/pt-br/20260511173151/tic_domicilios_2025_resumoexecutivo%20pt.pdf | 2026 | 4 | DI |
| S-55 | TIC Domicílios na imprensa (substituída) | https://convergenciadigital.com.br/mercado/tic-domicilios-desigualdade-no-acesso-a-internet-cai-mas-lacunas-entre-as-classes-e-gritante/ | dez/2025 | 5 | imprensa |
| S-56 | ACNUR, trabalho e renda | https://help.unhcr.org/brazil/trabalho-e-renda/perguntas-frequentes-sobre-trabalho-e-renda/ | s.d. | 1 | v1 |
| S-57 | Lei 13.467/2017 | https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2017/lei/l13467.htm | 2017 | 1 | v1 |
| S-58 | Greve na CAIXA (O Povo; SBT News) | https://www.opovo.com.br/noticias/economia/2026/09/15/funcionarios-da-caixa-estao-em-greve-saiba-como-ser-atendido.html | 09/2026 | 5 | imprensa |
| S-59 | Reclame Aqui | https://www.reclameaqui.com.br/ministerio-do-trabalho-e-emprego/divergencia-cadastro-emprega-brasil_108227746/ | 2025–2026 | 6 | relato |
| S-60 | Escavador, BS Tecnologia | https://www.escavador.com/nomes/bs-tecnologia-e-servicos-ltda-2cacfc596a | 2026 | 6 | SN |
| S-61 | Resposta da Speedmais (BHRRC) | https://media.business-humanrights.org/media/documents/files/documents/Speedmais_response.pdf | 06/2020 | 6 | relato |
| S-62 | Agência Brasil, como pedir o seguro | https://agenciabrasil.ebc.com.br/economia/noticia/2020-11/agencia-brasil-explica-como-pedir-o-seguro-desemprego | 16/11/2020 | 5 | imprensa |
| S-63 | EuQueroInvestir, CGU R$ 149 mi | https://euqueroinvestir.com/educacao-financeira/cgu-diz-que-r-149-milhoes-em-seguro-desemprego-podem-ter-sido-pagos-de-forma-irregular | ~2019 | 6 | agregador |
| S-64 | eSocial, alerta de golpe | https://www.gov.br/esocial/pt-br/noticias/alerta-de-golpe | 06/06/2025 | 1 | TO |
| S-65 | ENCCLA 2025, Ação 1, Produto 1 | https://www.gov.br/mj/pt-br/assuntos/sua-protecao/lavagem-de-dinheiro/enccla/acoes-enccla/arquivos-enccla-2025/e2025a01-acao-1-enccla-2025-produto-1.pdf | 2025 | 1 | NL (não lido) |
| S-66 | Decreto 13.135/2026, Planalto | https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2026/Decreto/D13135.htm | 09/10/2026 | 1 | TO (DOU via in.gov.br NL) |
| S-67 | Lei 6.125/1974 (Dataprev) | https://www.planalto.gov.br/ccivil_03/leis/l6125.htm | 1974 | 1 | TO |
| S-68 | Lei 15.399/2026 | https://planalto.gov.br/ccivil_03/_ato2023-2026/2026/lei/L15399.htm | 04/05/2026 | 1 | **TO** |
| S-69 | Lei 10.779/2003 (consolidada) | https://www.planalto.gov.br/ccivil_03/leis/2003/l10.779.htm | — | 1 | TO |
| S-70 | Lei 15.265/2025 | https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2025/lei/L15265.htm | 21/11/2025 | 1 | TO |
| S-71 | MP 1.323/2025, tramitação | https://www.congressonacional.leg.br/web/atividade/materias/-/materia/171467 | 2026 | 1 | TO |
| S-72 | INSS, Seguro-Defeso | https://www.gov.br/inss/pt-br/servicos/seguro-defeso | s.d. | 1 | TO (parcial) |
| S-73 | MTE, Seguro-Desemprego do Pescador Artesanal | https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/acoes-e-programas/programas-projetos-acoes-obras-e-atividades/seguro-desemprego-do-pescador-artesanal | s.d. | 1 | TO |
| S-74 | Decreto 9.492/2018 | https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/decreto/D9492.htm | — | 1 | TO |
| S-75 | Res. CMN 4.860/2020, BCB | https://www.bcb.gov.br/api/conteudo/app/normativos/exibenormativo?p1=Resolu%C3%A7%C3%A3o%20CMN&p2=4860 | 2020–2024 | 1 | TO |
| S-76 | gov.br, reclamação contra instituição supervisionada pelo BC | https://www.gov.br/pt-br/servicos/registrar-reclamacao-contra-instituicao-supervisionada-pelo-banco-central | 30/01/2026 | 1 | TO |
| S-77 | 8º Apostilamento ao Contrato 11/2021 (AP8) | https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/8Termo_de_Apostilamento.pdf | 26/02/2026 | 3 | DI |
| S-78 | 5º Apostilamento ao Contrato 11/2021 (AP5) | https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/SEI_4730488_Termo_de_Apostilamento.pdf | 2025 | 3 | DI (v2) |
| S-79 | DOU, extrato CAIXA–Speedmais | https://www.in.gov.br/web/dou/-/extratos-de-contratos-728405991 | 28/08/2026 | 3 | TO |
| S-80 | DOU, avisos do PE 013/5688-2024 | https://www.in.gov.br/web/dou/-/avisos-de-licitacoes-537138461 ; https://www.in.gov.br/web/dou/-/avisos-de-licitacoes-541049427 | 01–02/2024 | 3 | TO |
| S-81 | PF, Farra Brasil 14, 1ª fase | https://www.gov.br/pf/pt-br/assuntos/noticias/2025/04/pf-deflagra-contra-fraudes-no-aplicativo-caixa-tem-no-rj | 15/04/2025 | 2 | TO |
| S-82 | PF, Farra Brasil 14, 2ª fase | https://www.gov.br/pf/pt-br/assuntos/noticias/2025/09/pf-deflagra-a-2a-fase-da-operacao-farra-brasil-14-na-regiao-metropolitana-do-rio-de-janeiro | 19/09/2025 (atual. 27/10/2026) | 2 | **TO** (promovida de SN) |
| S-83 | MTE, força-tarefa (Labor Fictus) | https://www.gov.br/trabalho-e-emprego/pt-br/noticias-e-conteudo/2026/maio/forca-tarefa-desarticula-organizacao-criminosa-que-fraudava-o-seguro-desemprego | 05/2026 | 1 | NL (exige login) |
| S-84 | CAIXA Notícias, alerta Bolsa Família | https://caixanoticias.caixa.gov.br/Paginas/Not%C3%ADcias/2024/09-SETEMBRO/CAIXA-alerta-para-golpes-por-SMS-e-redes-sociais-envolvendo-Bolsa-Familia.aspx | 09/2024 | 1 | TO (v2) |
| S-85 | CAIXA e Acessibilidade | https://www.caixa.gov.br/acessibilidade/Paginas/default.aspx | 16/11/2026 | 1 | **TO** (v3, promovida de SN). Divergente: Mobills (agregador) |
| S-86 | Contrato da CAIXA publicado pelo Senado (lista o 0800 726 2492) | https://www6g.senado.gov.br/transparencia/licitacoes-e-contratos/contratos/download/100004417201931 | — | 3 | TO (v2); SN (v3) |
| S-87 | Res. CODEFAT 957/2022, Normas Legais | https://www.normaslegais.com.br/legislacao/resolucao-codefat-957-2022.htm | 2022 | 1 (conteúdo) | **RNO** |
| S-88 | CAIXA, Aviso de Privacidade | https://www.caixa.gov.br/privacidade/aviso-de-privacidade/Paginas/default.aspx | atual. 23/09/2024 | 1 | **DI** (v3, promovida de SN) |
| S-89 | MTE, tratamento de dados pessoais | https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/tratamento-de-dados-pessoais | — | 1 | SN |
| S-90 | CAIXA Cartões, privacy statement | https://www.caixacartoes.caixa.gov.br/en/privacy-statement/ | — | 1 | SN |
| S-91 | Portaria MTE consolidada nº 1/2025 | https://www.gov.br/trabalho-e-emprego/pt-br/assuntos/legislacao/portarias-1/portarias-vigentes-3/PDFPortariaMTEConsolidadan1de17dedezembrode2025compiladaem20.01.2026.pdf | 20/01/2026 | 1 | NL (não lida) |
| S-92 | PDL 569/2026 | https://www.congressonacional.leg.br/materias/materias-bicamerais/-/ver/pdl-569-2026 | 2026 | 1 | SN |
| S-93 | NT CGU nº 989/2025/CGOUV/DOUV/OGU | https://www.gov.br/ouvidorias/pt-br/ouvidorias/sisouv/avaliacao-das-ouvidorias/monitoramento-das-recomendacoes/fluxos-internos/nota-tecnica-no-989.pdf/@@display-file/file | 06/06/2025 | 1 | **DI** (v3, promovida de SN). Portaria Normativa CGU 116/2024: NL |
| S-94 | STJ, casos análogos (Súmulas 608 e 297; AgInt no AREsp 2.427.658/RS) | https://scon.stj.jus.br/SCON/sumstj/doc.jsp?sumula=608 | — | 2 | TO; Súmula 297 NL (HTTP 403) |
| S-95 | Aviso 50/GP-TCU à Câmara | https://www2.camara.leg.br/atividade-legislativa/comissoes/comissoes-permanentes/cssf/arquivos/12-02-2024-aviso-50-gp-tcu | 12/02/2024 | 2 | SN |
| S-96 | Res. CODEFAT 467/2005 (LegisWeb); SINAIT | https://www.legisweb.com.br/legislacao/?id=102087 ; https://sinait.org.br/acervo/artigos/o-beneficio-do-seguro-desemprego-para-o-trabalhador-resgatado-da-condicao-analoga-a-de-escravo/download | 2005 | 1 (conteúdo); 4 | RNO; DI |
| **S-97** | **Contrato 11/2021 MTE–CAIXA, integral, com Projeto Básico** (SEI 14803432; 14767695) | https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/pdf/11_2021.pdf | 05/04/2021 | 3 | **IA** (PDF de 30 p. extraído; Anexo V e tabela 10.1.1 ausentes do texto) |
| **S-98** | **Regimento Interno das SRTE** (Portaria MTE 1.107/2025, alterada pelas Portarias 1.249/2025 e 1.748/2025), compilação MTE | https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/institucional/regimento-interno/00_ri-das-srte_alterado-pela-portaria-1748-de-13-de-outubro-de-2025_atual.pdf | 13/10/2025 (compilação) | 1 | **TO** (PDF extraído, busca por termos; DOU não conferido) |
| **S-99** | **Decreto 13.135/2026**, Biblioteca Digital do MJSP (reprodução do DOU) | https://bibliotecadigital.mj.gov.br/bitstream/1/17722/1/DEC_PR_2026_13135.html | DOU 13/10/2026 | 1 | **TO** (codificação com defeito; acentos restaurados) |
| **S-100** | Cetic.br, TIC Domicílios 2025, indicador C16A | https://cetic.br/pt/tics/domicilios/2025/individuos/C16A/ | 2026 | 4 | **DI** (tabela) |
| **S-101** | Cetic.br, TIC Domicílios 2025, indicador C16B | https://cetic.br/en/tics/domicilios/2025/individuos/C16B/ | 2026 | 4 | SN |
| **S-102** | JurisWay, reprodução da Agência Brasil: "Caixa lança serviço telefônico de atendimento ao cidadão" | https://jurisway.org.br/noticias/31476 | 04/10/2012 | 6 (reproduz 5) | DI (reprodução secundária; original não aberto) |
| **S-103** | CAIXA, Acesso ao CAIXA Tem e ao DPVAT | https://www.caixa.gov.br/atendimento/canais-digitais/acesso-caixa-tem-dpvat/Paginas/default.aspx | 16/11/2026 | 1 | TO (cliente HTTP) |
| **S-104** | CMRI, Decisão 144/2023 (pedido LAI à CEF) | https://www.gov.br/casacivil/pt-br/assuntos/colegiados/comissao-mista-de-reavaliacao-de-informacoes-cmri/decisoes-de-recurso-de-4a-instancia/sistema-deliberacoes/2023/decisao-144-2023-nup-18840-000238-2023-11.pdf | 2023 | 2 | TO |
| **S-105** | Serpro, biometria no Auxílio Emergencial (Datavalid) | https://www.serpro.gov.br/menu/noticias/noticias-2020/tecnologia-biometria-programa-auxilio-emergencial | 2020 | 1 (fornecedor) | SN |
| **S-106** | Conecta gov.br, catálogo de APIs | https://www.gov.br/conecta/catalogo/ ; https://www.gov.br/conecta/catalogo/apis/api-beneficios-previdenciarios | — | 1 | SN |
| **S-107** | Res. CODEFAT/MTE 1.029/2025 (gestão de riscos no FAT), Okai | https://okai.com.br/documento/2025-12-05/resolucao-codefat-mte-nº-1-029-de-4-de-novembro-de-2025 | 04/11/2025 | 6 | SN |
| **S-108** | Res. 1.031/2025 (LegisWeb; COAD) e Res. 987/2023 (Lex) | https://www.legisweb.com.br/legislacao/?id=488145 ; https://www.coad.com.br/home/noticias-detalhe/135249/codefat-atualiza-disposicoes-para-habilitacao-do-seguro-desemprego-do-trabalhador-resgatado ; https://www.lex.com.br/resolucao-codefat-no-987-de-21-de-novembro-de-2023/ | 2023–2025 | 6; 5 | RNO; imprensa |
| **S-109** | Res. 1.027/2025 e alteradoras (LegisWeb; NormasBrasil; Okai 1.035; COAD 1.035; Atlas Público 1.045) | https://www.legisweb.com.br/legislacao/?id=486736 ; https://www.normasbrasil.com.br/norma/resolucao-1027-2025_486736.html ; https://okai.com.br/documento/2026-03-03/resolucao-codefat-mte-nº-1-035-de-25-de-fevereiro-de-2026 ; https://atlaspublico.com.br/noticias/codefat-permite-prazo-adicional-a-pescadores-artesanais-com-97829 | 2025–2026 | 6; 5 | SN/RNO; texto oficial **NL** |
| **S-110** | Decreto 7.151/2010 (Estatuto da Dataprev; Planalto) e LegJur | https://www.planalto.gov.br/ccivil_03/_ato2007-2010/2010/Decreto/D7151.htm ; https://www.legjur.com/legislacao/htm/dec_00071512010 | 2010 | 1; 6 | SN; Estatuto vigente **NL** |
| **S-111** | Serpro, aviso de privacidade da Central de Serviços (comparativo: declara gravação por 18 meses) | https://www.serpro.gov.br/menu/suporte/aviso-de-privacidade-css-2024.pdf | 2024 | 1 | SN |
| **S-112** | Espelho do DOU no TSE, Res. 957 (índice) | https://sintse.tse.jus.br/documentos/2022/Set/23/diario-oficial-da-uniao-secao-1/resolucao-no-957-de-21-de-setembro-de-2022-dispoe-sobre-normas-relativas-a-concessao-processamento-e | 23/09/2022 | 1 | NL (HTTP 403; só o título visto em SN) |

---

### Checklist (com ressalvas)

**Itens atendidos:**
- [x] **Cada ator tem evidência ou está marcado como HIPÓTESE ou PENDENTE.**
  - AT-64 e AT-83 são HIPÓTESE.
  - AT-70 é PENDENTE.
  - PI-69 é papel sem titular.
  - AT-80 e AT-81 não têm evidência específica, e isso está declarado.
- [x] **Fronteira decisória explícita** (6.1, 6.3): titularidade normativa, coordenação, aferição automática [PROV-R], análise regional do recurso e decisão formal não localizada; poder contratual da CAIXA separado em bloqueio individual e suspensão sistêmica.
- [x] **Níveis de leitura** em todas as fontes (6.9) e AF (6.7). Confiança recalibrada relação por relação.
- [x] **Atores invisíveis cobertos:** sistemas, fornecedores, terceirizadas, controle, adversos, privacidade e identidade. Vários estão **não identificados por nome** (AT-32, AT-33, AT-90, AT-91).
- [x] **Nada inventado:** nenhum nome de empresa, contrato, telefone ou sistema. Toda busca sem resultado está no Anexo, com termos, sites e data. Quando a busca não foi feita, isso está dito.
- [x] **Nenhuma solução ou redesenho proposto.** A proposta de S-17 não integra o mapa.

**Item não atendido:**
- [ ] **Suficiência da evidência: NÃO declarada.** Conteúdo da URA, contratada do canal, autoridade decisória do recurso, texto oficial das Res. 957 e 1.027 e incidência do novo SAC seguem dependentes de L-01, L-03, L-07, L-08, L-09, L-12 e L-15.

---

## Conclusão

A v3 mostra que o mapa não ficou mais fraco ao ser auditado. Ficou mais **assimétrico**. O lado do dinheiro e dos arquivos está documentado por contratos lidos por inteiro, e agora inclui a peça que faltava: o C11 diz, com todas as letras, que o MTE pagava à CAIXA uma URA **exclusivamente eletrônica** para informar "a situação das parcelas e pagamentos". Isso desfaz parte da contradição de S-17 a favor de "status da parcela" e deixa claro que o atendimento humano nunca teve rubrica própria nos instrumentos examinados. Ao mesmo tempo, expõe três deslocamentos que nenhuma fonte explica:
- o preço da URA sumiu do contrato vigente;
- a página oficial do 0207 deixou de nomear o seguro-desemprego;
- o mesmo contrato que trata a CAIXA como mera operadora de dados do pagamento a autoriza a usar os dados dos beneficiários para ofertar produtos.

Do lado decisório, o achado do Regimento das SRTE desloca a pergunta "quem julga?" para outra, mais precisa: "quem **assina** a decisão que as regionais analisam?". Enquanto a resposta não aparecer, o mapa trata o julgamento como função, e não como ator.

O ganho de confiança daqui em diante depende menos de busca e mais de quatro atos humanos:
- **ligar para o 0207 e transcrever**, inclusive com TTY pela central 2492;
- **pedir via LAI** os relatórios mensais de "ligações recebidas" do C11, o ETP 2/2026, os anexos do C07 e a portaria ou o despacho que define a autoridade decisória do recurso;
- **ler no navegador** o DOU da Res. 957 e da Res. 1.027;
- **ler no navegador** o inteiro teor dos Acórdãos 1621/2026 e 135/2024.

Enquanto esses atos não ocorrerem, toda conclusão sobre notificação, recurso, prazos e agente pagador continua **provisória**, porque se apoia em reprodução. E toda conclusão sobre o miolo da URA continua **de fonte única**.

---

## Anexo de rastreabilidade

### A. Cadernos de notas (caminhos e dependências)

Todos os caminhos são relativos a `C:/Users/t319647/claude/research_notes/`.

| Versão | Arquivo | Conteúdo principal | AF que dependem dele | Seções e atores |
|---|---|---|---|---|
| v1 (14/11/2026) | `Atores URA Seguro Desemprego CAIXA/governanca_sistemas.md` | Governança MTE/CODEFAT/FAT; divisão de responsabilidades; contratos; sistemas; decisão automatizada | AF-01 a AF-19 (base v1), AF-72; prazos de AF-15; ANS de AF-17 | 6.3 (AT-14, AT-16, AT-23, AT-26, AT-36/37); 6.5 |
| v1 | `Atores URA Seguro Desemprego CAIXA/canais_jornada.md` | Telefones e canais; árvore da URA; jornada; mudanças 2020–2026 | AF-23 a AF-31, AF-48, AF-76 | 6.4; AT-21, AT-28, AT-41, AT-42, AT-45 |
| v1 | `Atores URA Seguro Desemprego CAIXA/contact_center_fornecedores.md` | Terceirização; tecnologias; papéis operacionais; KPIs | AF-42 a AF-49, AF-71, AF-74 | AT-27, AT-29 a AT-34, AT-43 |
| v1 | `Atores URA Seguro Desemprego CAIXA/cidadaos_vulneraveis_adversos.md` | Perfis de beneficiários; vulneráveis; indiretos; adversos; reclamações | AF-56 a AF-65 (base v1), AF-73, AF-79 a AF-81, AF-84, AF-85 | AT-01 a AT-12, AT-58 a AT-66 |
| v1 | `Atores URA Seguro Desemprego CAIXA/regulacao_controle.md` | Normas aplicáveis; órgãos de controle; fraudes | AF-20 a AF-22 (base v1), AF-50 a AF-55 (base v1), AF-66 a AF-69, AF-77, AF-82, AF-83, AF-86 | AT-45 a AT-56 |
| v2 (16/11/2026) | `Atores URA Seguro Desemprego CAIXA v2/juridico_normativo.md` | Falhas 1, 2, 4, 5, 6, 7, 14, 15, 25 (LGPD), 31; transcrições da Res. 957 (incl. art. 23, § 4º) | AF-01 a AF-09, AF-50 a AF-53, AF-93 a AF-95, AF-101 | 6.1 §1–2; AT-13 a AT-17, AT-23, AT-26, AT-46 a AT-51, PI-69, AT-78, AT-79 |
| v2 | `Atores URA Seguro Desemprego CAIXA v2/contratos_fluxos_fonte_unica.md` | Falhas 11, 12, 13, 18, 23, 24, 28, 29, 32; transcrições da Res. 957, arts. 21 e 65; apostilamentos; Speedmais; metodologia de S-17 | AF-08, AF-10 a AF-18, AF-30 a AF-43, AF-87 a AF-92, AF-99, AF-100, AF-102 a AF-104 | 6.4; 6.5 (diagrama e arestas); AT-26 a AT-35, AT-88 |
| v2 | `Atores URA Seguro Desemprego CAIXA v2/controle_fraude_fontes.md` | Falhas 3, 21, 22, 27, 30; TCU; PF; substituição de fontes | AF-20 a AF-22, AF-56 a AF-59, AF-83 | AT-48, AT-58 a AT-60, AT-84, AT-85; 6.9 |
| v2 | `Atores URA Seguro Desemprego CAIXA v2/modalidades_canais_acessibilidade.md` | Falhas 8, 9, 10, 16, 17, 25; Defeso; matriz modalidade × canal; 158; acessibilidade; TIC | AF-27, AF-29, AF-60 a AF-65, AF-70, AF-75, AF-96 a AF-98, AF-105 | Matriz modalidade × canal; AT-02 a AT-09, AT-21, AT-22, AT-71 a AT-77, AT-80 a AT-83, AT-86 |
| v3 (16/11/2026) | `Atores URA Seguro Desemprego CAIXA v3/normativo_v3.md` | A-6/A-30/B-14/C-2 (Res. 957); A-8/C-7 (Res. 1.027); A-7 (art. 19); B-13 (Lei 15.399); A-4/B-9/C-2 (Regimento SRTE); B-7 (Dataprev); A-1/C-3 (Decreto 13.135); A-15/B-15 (NT CGU 989) | AF-03, AF-04, AF-05, AF-06, AF-07, AF-09, AF-50, AF-51, AF-52, AF-60, AF-97, AF-101, AF-107, AF-108, AF-112, AF-113 | Convenções ([PROV-R]); 6.1 §1, §8; PI-69; AT-04, AT-16, AT-19, AT-22, AT-23, AT-51, AT-91, AT-92; L-07 a L-09, L-15 |
| v3 | `Atores URA Seguro Desemprego CAIXA v3/operacional_v3.md` | A-17 (C16A); A-16/B-16 (2492); A-13/B-6/C-4 (C11 integral); C-8 (250 mil); A-11/B-12/C-5 (API); B-11/C-6 (privacidade); A-22/C-9 (Farra Brasil); A-25/C-1 (identidade); A-28 (horário) | AF-11, AF-12, AF-24, AF-27, AF-28, AF-41, AF-56, AF-64, AF-76, AF-89, AF-93, AF-94, AF-106, AF-109, AF-110, AF-111 | 6.1 §3–7, §10; AT-07, AT-09, AT-26 a AT-28, AT-35, AT-57, AT-60, AT-77, AT-78, AT-79, AT-89, AT-90; T-12 a T-14; L-17, L-18, L-23 |

**Arquivos de referência no espaço de trabalho** (`C:/Users/t319647/claude/`):
- `A_relatorio_deep_research.md` (v1);
- `A_relatorio_deep_research_v2.md` (v2; cópia em `reports/Atores URA Seguro Desemprego CAIXA v2.md`);
- `B_auditoria.md` (1ª auditoria, que o auditor chama de `B_relatorio_auditoria_v1.md`);
- `B_auditoria_v2.md` (2ª auditoria).

**Correção registrada.** O caderno `normativo_v3.md` diz que os arts. 21, 23 § 4º e 65 da Res. 957 "não constam transcritos no caderno v2". Na verdade, eles estão transcritos em outros cadernos da v2: `contratos_fluxos_fonte_unica.md` (arts. 21 e 65) e `juridico_normativo.md` (art. 23, § 4º). Em todos os casos, a fonte é reprodução não oficial, e nenhum foi reaberto na v3.

### B. Buscas e acessos sem resultado (termos, sites, datas)

As buscas das rodadas v1 e v2 estão também registradas nas AF com classe AUSÊNCIA (AF-04, AF-18, AF-29, AF-41, AF-45, AF-49, AF-51, AF-57, AF-58, AF-70, AF-82, AF-83, AF-94) e nos cadernos acima. As da rodada v3 são as seguintes.

| Tema | Termos ou URL | Sites e bases | Data | Resultado |
|---|---|---|---|---|
| Res. 957, texto oficial | "Resolução CODEFAT 957 2022 in.gov.br"; `in.gov.br "resolucao-n-957-de-21-de-setembro-de-2022"`; "gov.br trabalho-e-emprego CODEFAT resoluções 957 compilada pdf"; `"seguro-desemprego" Resolução 957 "compilada" site:gov.br`; "portalfat.mte.gov.br Resolução 957 seguro-desemprego pdf" | Web aberta; in.gov.br; gov.br; portalfat | 16/11/2026 | Só agregadores (LegisWeb, Normas Legais, Lex, Okai, NormasBrasil). in.gov.br "socket hang up"; sintse.tse.jus.br HTTP 403; portalfat HTTP 404 |
| Res. 1.027, texto oficial | "Resolução CODEFAT 1.027 2025 pescador artesanal DOU"; `https://www.in.gov.br/en/web/dou/-/resolucao-codefat/mte-n-1.027-de-10-de-novembro-de-2025` | Web aberta; in.gov.br | 16/11/2026 | "Socket hang up". LegisWeb da 1.027 não aberta |
| Autoridade decisória do recurso | "Portaria MTE recurso seguro-desemprego julgamento competência Subsecretaria Coordenação-Geral 2025 2026" | Web aberta; gov.br | 16/11/2026 | Só a CG de Recursos da SIT (autos de infração). **Não buscados:** Regimento da SPT; Portaria MTE consolidada nº 1/2025 |
| Autorização de bloqueios e cautelar (art. 23, § 4º) | Idem; Res. 1.029/2025 só em snippet | Web aberta | 16/11/2026 | NL |
| Dataprev, atribuições | "Estatuto Social Dataprev decreto objeto social seguro-desemprego CNIS"; `Dataprev "Estatuto Social" … dataprev.gov.br` | Web aberta; dataprev.gov.br | 16/11/2026 | Nenhum resultado em dataprev.gov.br. **Não pesquisados:** Lei 8.212/1991, Decreto 8.373/2014, Lei 13.846/2019 |
| NT CGU 989, demanda mista | Busca no texto extraído: "consum", "banc", "financeir", "CAIXA", "misto", "híbrid" | PDF da CGU | 16/11/2026 | Nenhuma ocorrência pertinente. **Não realizadas:** jurisprudência STJ/TRF; Portaria CGU 116/2024 |
| Decreto 13.135, manifestação de regulador | — | — | 16/11/2026 | **Não pesquisada** (limite de chamadas): Senacon, BC, MJSP |
| Central 0800 726 2492 | "0800 726 2492", com e sem "TTY" e "deficiência auditiva" | Web aberta; caixa.gov.br (/acessibilidade, /atendimento, /libras) | 16/11/2026 | Tecnologia, autenticação e cobertura do SD NL. Editais de contact center da CAIXA não localizados |
| Quantidades do item URA (C11) | "Telesserviços URA seguro-desemprego relatório de gestão FAT" | Web aberta | 16/11/2026 | NL. Portal da Transparência não consultado por item (não discrimina item de contrato) |
| "250 mil/dia" | Busca do lançamento do 0207 em 2012 | jurisway.org.br | 16/11/2026 | Localizado (S-102). agenciabrasil.ebc.com.br não pesquisado diretamente |
| API SIISO → SISDE | "SIISO Caixa sistema SISDE integração"; "SIISO Caixa"; "SISDE Caixa" | Web aberta; Conecta gov.br | 16/11/2026 | NL. Só sistemas não relacionados (SIPON/CICS; SISDEPEN) |
| Gravação de chamadas e LGPD | "CAIXA aviso de privacidade gravação de chamadas central de atendimento LGPD" | Web aberta; caixa.gov.br | 16/11/2026 | Aviso lido (DI), sem "gravação". RIPD do MTE não pesquisado |
| Farra Brasil 14, proporção do SD | Releases da 1ª e da 2ª fase | gov.br/pf | 16/11/2026 | Sem proporção, modalidade nem menção a 0800 |
| Autenticação no 0207 | Páginas de atendimento; C07; C11 | caixa.gov.br/atendimento; PDFs MTE | 16/11/2026 | NL. Fornecedor atual de biometria do CAIXA Tem NL |
| Callback, abandono, ACD | — | — | 16/11/2026 | Busca não repetida; depende de S-17 |
| Lei 15.399, vetos e biometria | — | — | 16/11/2026 | **Não lidos:** Mensagem de veto; Lei 15.077; página do INSS sobre o legado |
