# MTE decide, Dataprev processa, CAIXA paga e atende

**Mapa de atores do Atendimento ao Seguro-Desemprego pela URA da CAIXA (0800 726 0207)**
Data da síntese: 14/11/2026. Base: cinco cadernos de notas de pesquisa (governança e sistemas; canais e jornada; contact center e fornecedores; regulação e controle; cidadãos, vulneráveis e adversos).

Este relatório é material de entrada para a Etapa B (verificação adversária) e para a Etapa C (sessão /grill-me). Por isso ele prioriza rastreabilidade, e não prosa.

**Convenções**

- **[FATO]**: afirmação presente em fonte citada.
- **[INFERÊNCIA]**: dedução, com o raciocínio explicado.
- **[HIPÓTESE]**: plausível, mas ainda precisa ser validada.
- **AF-xx**: afirmação registrada na seção 6.7.
- **AT-xx**: ator do inventário da seção 6.2.
- **S-xx**: fonte da seção 6.9, onde estão título, URL, data e tipo.
- **DECIDE**: formula a regra, regula ou decide sobre o direito.
- **EXECUTA**: opera, processa ou paga.
- **INFORMA**: só presta informação ou atendimento, sem poder de decisão.

> **Alerta de fonte única.** Quase tudo o que se sabe sobre o **funcionamento interno da URA** vem de **uma única fonte acadêmica**: um projeto final de mestrado do IDP (disciplina "Transformação Digital no Governo", 2026/1, S-17). Isso inclui:
> - o menu DTMF linear e a digitação do CPF;
> - os níveis N1 e N2;
> - os sistemas SISDE e SIISO;
> - os códigos de bloqueio B1, B5 e B6;
> - os volumes de out–dez/2025 (670.685 chamadas e pico de 46.826 chamadas/dia);
> - o recontato de 12,11%, a duração média de 49,4 s e a espera de 30–180 s;
> - os normativos FP128 e FP051.
>
> O trabalho diz ter usado dados extraídos da base da URA da CAIXA, mas não é publicação oficial, não passou por revisão por pares e **não tem confirmação independente**. É o **alvo número 1 da verificação adversária**.

---

## 6.1 Sumário executivo

- **A fronteira decisória é nítida no papel.**
  - O **MTE**, por meio da SPT e do DGB, **DECIDE**: coordena "a habilitação, concessão e pagamento", julga recursos em instância única e pede bloqueios.
  - O **CODEFAT DECIDE a norma**, pela Res. 957/2022, e gere o FAT, que financia o benefício.
  - A **Dataprev EXECUTA** o processamento. É contratada do MTE, não tem competência legal própria e a Lei 7.998 não a menciona.
  - A **CAIXA EXECUTA o pagamento e INFORMA**. É o agente pagador único, por contrato de R$ 383,3 mi (abr/2026–abr/2031).
  - Evidências: AF-01, AF-03, AF-04, AF-07, AF-08, AF-10.
- **A única decisão própria da CAIXA é o bloqueio preventivo** de cartão ou senha por indício de irregularidade. O MTE pode revertê-lo. Por contrato, a CAIXA é responsável por **atender beneficiários bloqueados**, mas o MTE tem "total responsabilidade" pelos bloqueios que pede (AF-12). **A URA, portanto, atende sobre decisões que não são da CAIXA.** Esse é o centro do mapa.
- **Não há fluxo de informação em tempo real documentado entre MTE/Dataprev e CAIXA.**
  - O que está documentado é uma troca de **arquivos em lote**: lotes semanais do MTE para a CAIXA e arquivo diário da CAIXA para a Dataprev (AF-11).
  - Daí a inferência de que a URA só enxerga o que já está na CAIXA, e não o motivo de indeferimento (AF-41, **[HIPÓTESE]**).
  - Nenhum contrato encontrado regula o atendimento telefônico da CAIXA sobre o benefício (AF-14).
- **Os canais se sobrepõem e as fontes conflitam.**
  - A CAIXA oficial lista o **0800 726 0207** ("Atendimento CAIXA Cidadão") como canal de consulta de parcela (AF-24, AF-25).
  - O MTE usa o **158** (AF-23, AF-29).
  - Um blog diz que o 0800 foi "substituído pelo 158" (AF-26), o que é contradito pela página oficial.
  - Coexistem pelo menos seis números da CAIXA, e o WhatsApp usa o mesmo número do Alô CAIXA (AF-27).
- **A URA descrita é DTMF linear, com mensagens pré-gravadas e transbordo para N1 e N2, sem callback.** Atendentes consultam manualmente SISDE e SIISO, sistemas do MTE e o CNIS (AF-30, AF-33, AF-34, AF-37). **Tudo isso vem de fonte única (S-17).**
- **A identificação na URA tem versões em conflito:** **CPF** (S-17, dados de 2025) ou **"opção 5" com NIS** (blog de data incerta, S-19) (AF-31). Nenhuma das duas tem confirmação oficial.
- **O operador humano é provavelmente terceirizado, mas a contratada atual do 0800 726 0207 não foi identificada.**
  - A Speedmais assinou contrato "multimeios" de R$ 122,0 mi com a CAIXA (vigência a partir de 20/10/2026) (AF-42).
  - **A ligação desse contrato ao 0800 726 0207 é [HIPÓTESE]** (AF-43).
  - Telecom, plataforma de URA, ASR/TTS, CRM, gravação e WFM: **não encontrados** (AF-49).
- **A regulação mudou neste mês.** O **Decreto 13.135/2026** (novo SAC, em vigor desde 02/11/2026) prevê menu de no máximo 5 etapas, atendente humano das 8h às 20h todos os dias e 80% das chamadas atendidas em 20 s (AF-50).
  - **Os detalhes vêm da imprensa: o texto integral não foi lido.**
  - Também não se sabe se o decreto alcança o atendimento de um benefício público, porque a jurisprudência sobre aplicar o CDC a banco que opera programa governamental é divergente (AF-51).
- **O controle externo mira o MTE, não a URA.**
  - TCU, Acórdãos 135/2024, 1114/2025 e 1621/2026 (AF-20 a AF-22).
  - No 135/2024 há conflito de valores: **"mais de R$ 1 bilhão"** no voto do TCU e **R$ 1,9 bilhão** na imprensa (AF-20).
  - O 1621/2026 aponta a falta de base de conhecimento única para atendentes e determina a integração ao eSocial em 180 dias, sem citar a CAIXA.
- **Maiores incertezas.**
  - O conteúdo interno da URA (fonte única).
  - O fornecedor e o contrato de atendimento.
  - O alcance do novo decreto SAC.
  - O seguro-defeso: transferido ao MTE em 1/11/2025, mas com legado no INSS e um snippet que ainda atribui a habilitação ao INSS (AF-60).
  - A nomenclatura da unidade que julga recursos (AF-07).

---

## 6.2 Inventário de atores

Poder e interesse: A = alto, M = médio, B = baixo. São 67 atores.

| ID | Ator | Tipo | Camada | Papel no serviço | Interesses/objetivos | Poder | Interesse | Interage com | Evidência | Confiança |
|---|---|---|---|---|---|---|---|---|---|---|
| AT-01 | Trabalhador formal requerente/beneficiário | Pessoa/papel | Linha de frente | Requer no MTE (gov.br, CTPS Digital, 158, presencial), recebe e consulta na CAIXA, liga para a URA | Receber no prazo; saber status, motivo e próximo passo | B | A | AT-14, AT-21, AT-28, AT-29, AT-41, AT-42, AT-44 | AF-23, AF-25, AF-32, AF-62 | Alta |
| AT-02 | Empregado doméstico | Pessoa/papel | Linha de frente | Modalidade própria (até 3 parcelas de 1 SM), requerida via CTPS Digital ou gov.br | Idem AT-01 | B | A | AT-12, AT-14, AT-26 | AF-10, AF-65 | Média (uso da URA não confirmado) |
| AT-03 | Trabalhador resgatado de condição análoga à escravidão | Pessoa/papel | Linha de frente | Modalidade SDTR, ampliada para até 6 parcelas (Res. 1.043/2026) | Proteção imediata; acesso apesar de documentação precária | B | A | AT-14, AT-26, AT-54 | AF-10, AF-63 | Média |
| AT-04 | Pescador artesanal (seguro-defeso) | Pessoa/papel | Linha de frente | Requer no MTE desde 1/11/2025, recebe na CAIXA; legado no INSS | Receber no defeso; saber qual órgão responde | B | A | AT-14, AT-22, AT-26 | AF-60, AF-61 | Média |
| AT-05 | Beneficiário da Bolsa Qualificação | Pessoa/papel | Linha de frente | Modalidade paga durante contrato suspenso para curso | Receber durante o curso | B | M | AT-14, AT-26 | AF-10 | Baixa (volume e jornada não encontrados) |
| AT-06 | Idoso, pessoa de baixa escolaridade ou excluída digitalmente | Pessoa/papel (vulnerável) | Linha de frente | Depende do canal de voz gratuito; dificuldade com DTMF e CPF | Ser atendido sem internet | B | A | AT-28, AT-10, AT-44 | AF-64, AF-73 | Média |
| AT-07 | Pessoa surda ou com deficiência auditiva ou de fala | Pessoa/papel (vulnerável) | Linha de frente | Excluída por desenho de um menu falado; Libras só por vídeo (ICOM) | Canal remoto acessível | B | A | AT-28, AT-57, AT-44 | AF-27, AF-64, AF-73 | Média |
| AT-08 | Migrante ou refugiado | Pessoa/papel (vulnerável) | Linha de frente | Pode trabalhar formalmente; barreiras de documento e idioma **[HIPÓTESE]** | Entender bloqueios cadastrais | B | A | AT-28, AT-14 | AF-81 | Baixa |
| AT-09 | Morador rural ou remoto | Pessoa/papel (vulnerável) | Linha de frente | Menor conectividade; depende da voz e da rede física | Acesso sem deslocamento | B | A | AT-28, AT-44 | AF-64 | Média |
| AT-10 | Intermediário familiar ou informal | Ator indireto | Ecossistema externo | Usa gov.br ou liga pela pessoa | Ajudar; às vezes, vetor de fraude | B | M | AT-01, AT-06, AT-28 | AF-64, AF-80 | Média |
| AT-11 | Empregador PJ, RH e contador | Ator indireto | Ecossistema externo | Dispara a jornada: comunicação da dispensa no Empregador Web (certificado ICP-Brasil) ou no eSocial | Cumprir a obrigação; reduzir passivo | M | M | AT-38, AT-40, AT-14 | AF-65, AF-22, AF-85 | Alta |
| AT-12 | Empregador doméstico (pessoa física) | Ator indireto | Ecossistema externo | O CPF dele e as datas do vínculo são exigidos no pedido | Cumprir a obrigação | B | B | AT-02 | AF-65 | Média |
| AT-13 | Congresso Nacional (inclusive CFFC da Câmara) | Organização pública | Governança/política | Faz a lei (Lei 7.998); recebe avisos do TCU | Controle político; orçamento do FAT | A | B | AT-16, AT-48 | AF-03 | Alta |
| AT-14 | MTE – Secretaria de Proteção ao Trabalhador / Departamento de Gestão de Benefícios (gestor da política) | Organização pública | Governança/política | **DECIDE**: habilitação, concessão, recurso, suspensão e cancelamento, bloqueios a seu pedido; emite os lotes | Cobertura, controle de fraude, custo do FAT, cumprimento do TCU | A | A | AT-16, AT-23, AT-26, AT-19, AT-20, AT-21, AT-48 | AF-01, AF-06, AF-07, AF-12, AF-16, AF-22 | Alta |
| AT-15 | MTE – Secretaria-Executiva e Diretoria de TI | Organização pública | Governança/política | Assina os contratos com a CAIXA; é a área gestora da Análise de Riscos SD | Contratos regulares; antifraude | A | M | AT-23, AT-26, AT-37 | AF-10, AF-18 | Alta |
| AT-16 | CODEFAT (conselho tripartite) | Organização pública | Governança/política | **DECIDE a norma** (Res. 957/2022 e alterações); gere o FAT | Sustentabilidade do FAT; interesses de trabalhadores, empregadores e governo | A | M | AT-14, AT-17, AT-13 | AF-03, AF-05 | Alta |
| AT-17 | FAT e Departamento de Gestão de Fundos (SPT) | Organização pública (fundo e unidade) | Governança/política | Financia o benefício; recebe devoluções e remuneração Selic das contas suprimento | Equilíbrio financeiro | M | M | AT-16, AT-26 | AF-02, AF-08 | Alta |
| AT-18 | Técnico ou analista de back-office do MTE | Pessoa/papel | Bastidores | Trata habilitação, bloqueio B6 e contestações, sem contato direto com o cidadão | Fila de análise; conformidade | M | M | AT-14, AT-36, AT-30 | AF-33 | Média (fonte única) |
| AT-19 | Superintendências Regionais do Trabalho e Emprego | Organização pública | Linha de frente | Recebem requerimento e recurso presencial (agendado pelo 158) | Atender o público sem acesso digital | M | M | AT-14, AT-21, AT-01 | AF-01, AF-29 | Alta |
| AT-20 | SINE / Postos de Atendimento ao Trabalhador | Organização pública (rede estadual e municipal) | Linha de frente | Requerimento e recurso presenciais; usa sistemas internos do SD | Atendimento local; metas de intermediação | M | M | AT-14, AT-01, AT-36 | AF-01, AF-22, AF-57, AF-75 | Média |
| AT-21 | Central 158 "Alô Trabalho" (MTE) | Organização pública (canal) | Linha de frente | Requerimento, orientação, agendamento, recurso | Desafogar o atendimento presencial | M | M | AT-14, AT-19, AT-01 | AF-23, AF-29 | Alta (existência); operador não encontrado |
| AT-22 | INSS | Organização pública | Governança/Retaguarda | Seguro-defeso legado (pedidos anteriores a 11/2025); dono provável do CNIS **[INFERÊNCIA]** | Encerrar o legado do defeso | M | B | AT-04, AT-39, AT-23 | AF-60, AF-61 | Média |
| AT-23 | Dataprev | Organização pública (empresa) | Retaguarda | **EXECUTA**: SD Transacional, BGSD, Análise de Riscos, CTPS Digital, portal; verificação automática; lotes | Cumprir SLA; manter o contrato de R$ 816,6 mi | A | M | AT-14, AT-15, AT-24, AT-26, AT-36, AT-37, AT-39 | AF-04, AF-16, AF-17, AF-19, AF-20 | Alta |
| AT-24 | Serpro | Organização pública (empresa) | Retaguarda | Mantém o data lake do eSocial | Operar o eSocial | M | B | AT-23, AT-40 | AF-19 | Alta |
| AT-25 | Receita Federal (base CPF) | Organização pública | Retaguarda | Base usada no batimento cadastral da CAIXA | Integridade cadastral | M | B | AT-26 | AF-11 | Alta |
| AT-26 | CAIXA – agente pagador (Superintendência Nacional de Benefícios Sociais) | Organização pública (empresa pública) | Governança/Bastidores | **EXECUTA** o pagamento e **INFORMA**; decide só o bloqueio preventivo; devolve parcelas | Tarifa de R$ 2,25 por parcela; risco reputacional e jurídico; reduzir fraude | A | A | AT-14, AT-15, AT-17, AT-23, AT-25, AT-27, AT-42, AT-44, AT-56 | AF-08, AF-10 a AF-13, AF-25 | Alta |
| AT-27 | CAIXA – Centralizadora Nacional de Atendimento em Telesserviços e CERATs | Organização pública (unidade) | Bastidores | Dona da operação do canal; contrata por pregão; mantém normativos | Custo por contato; capacidade; qualidade | M | M | AT-26, AT-28, AT-32, AT-31 | AF-44, AF-46 | Média |
| AT-28 | URA DTMF do 0800 726 0207 ("Atendimento CAIXA Cidadão") | Sistema automatizado | Linha de frente | Autosserviço 24h; identificação; mensagem pré-gravada; transbordo | — (artefato da CAIXA) | M | — | AT-01 a AT-10, AT-34, AT-35, AT-29 | AF-24, AF-30, AF-31, AF-32 | Média (dados internos de fonte única) |
| AT-29 | Operador de atendimento N1 | Pessoa/papel | Linha de frente | Triagem e consulta básica, com acesso limitado | Cumprir script e tempo; resolver | B | M | AT-28, AT-34, AT-35, AT-30, AT-43 | AF-33, AF-34 | Média (fonte única) |
| AT-30 | Analista CAIXA N2 | Pessoa/papel | Bastidores | Exceções; depende de informação do MTE e da Dataprev | Resolver casos complexos | B/M | M | AT-29, AT-18, AT-35 | AF-33 | Média (fonte única) |
| AT-31 | Supervisão, monitoria de qualidade, treinamento e WFM | Pessoa/papel | Bastidores | Funções citadas genericamente; cargos não nomeados para o canal | Metas operacionais | M | M | AT-29, AT-32, AT-27 | AF-33, AF-44 | Baixa |
| AT-32 | Empresa terceirizada de contact center (atual **não identificada**) | Organização privada | Bastidores | Fornece mão de obra N1 por pregão. Histórico: Indra (2014), BS Tecnologia (2019–2021). Atual: Speedmais **[HIPÓTESE]** | Margem; cumprir indicadores contratuais | M | M | AT-27, AT-29, AT-31, AT-62 | AF-42 a AF-45, AF-74 | Baixa |
| AT-33 | Fornecedores de telecom, plataforma de URA, ASR/TTS, CRM, gravação e WFM | Organização privada | Retaguarda | **Não encontrados**; contact center SaaS com IA em contratação (2024) | Contratos de tecnologia | M | B | AT-27, AT-28, AT-34 | AF-47, AF-49 | Baixa (existência inferida) |
| AT-34 | PABX/ACD da CAIXA | Sistema automatizado | Retaguarda | Fila, transbordo, histórico de chamadas | — | M | — | AT-28, AT-29 | AF-34, AF-37 | Média (fonte única) |
| AT-35 | SISDE e SIISO (sistemas CAIXA) | Sistema automatizado | Retaguarda | Status de parcela e base PIS/NIS; definições inconsistentes na fonte | — | M | — | AT-28, AT-29, AT-30, AT-26 | AF-34 | Baixa/Média (fonte única) |
| AT-36 | SD Transacional e Base de Gestão (BGSD) | Sistema automatizado | Retaguarda | Habilitação automática, parcelas, recursos | — | A | — | AT-23, AT-14, AT-39, AT-40, AT-26 | AF-06, AF-16, AF-20 | Alta |
| AT-37 | Análise de Riscos SD (motor de regras, modelos matemáticos e aprendizado de máquina) | Sistema automatizado | Retaguarda | Detecta comportamento inadequado; integra com o bloqueio do pagamento | — | A | — | AT-23, AT-15, AT-36 | AF-18 | Alta |
| AT-38 | Empregador Web | Sistema automatizado | Retaguarda | Requerimento eletrônico do empregador; duplica dados com o eSocial | — | M | — | AT-11, AT-36, AT-40 | AF-22, AF-65 | Alta |
| AT-39 | CNIS | Sistema automatizado | Retaguarda | Base de vínculos consultada na habilitação | — | A | — | AT-23, AT-36, AT-22 | AF-06, AF-19 | Alta |
| AT-40 | eSocial | Sistema automatizado | Retaguarda | Dados de vínculo e dispensa; baixa auditabilidade (TCU) | — | A | — | AT-24, AT-23, AT-11 | AF-19, AF-21, AF-22 | Alta |
| AT-41 | CTPS Digital, Portal de Serviços, Emprega Brasil e gov.br | Sistema automatizado | Linha de frente | Requerimento, notificação exclusivamente digital, recurso, resultado | — | M | — | AT-01, AT-23, AT-14 | AF-06, AF-16, AF-23 | Alta |
| AT-42 | Canais digitais CAIXA (CAIXA Tem/Poupança Social Digital, App Benefícios Sociais, Portal Cidadão) | Sistema automatizado | Linha de frente | Consulta e recebimento; concorrem com a URA | — | M | — | AT-01, AT-26, AT-58 | AF-25, AF-70 | Alta |
| AT-43 | Base de conhecimento e normativos do atendente (FP128, FP051, "Chat CAIXA") | Sistema (artefato) | Bastidores | Roteiros e repositório de apoio | — | M | — | AT-29, AT-30, AT-27 | AF-39, AF-22 | Baixa (fonte única) |
| AT-44 | Rede física CAIXA (agências, lotéricas, CAIXA Aqui, caixas eletrônicos) | Organização pública e privada (rede) | Linha de frente | Saque com Cartão Social; finalização de senha; Libras presencial | Volume de transações; comissões **[INFERÊNCIA]** | M | M | AT-01, AT-26, AT-60 | AF-27, AF-70 | Alta |
| AT-45 | SAC CAIXA (0800 726 0101) | Organização pública (canal) | Linha de frente | Reclamação em 1ª instância; CSAT; resposta em 7 dias | Resolubilidade | M | M | AT-01, AT-46, AT-51 | AF-27, AF-71 | Alta |
| AT-46 | Ouvidoria CAIXA (0800 725 7474) | Organização pública (canal) | Controle/regulação | Reclamação não resolvida; supervisionada pelo BACEN | Índice do ranking BACEN | M | M | AT-45, AT-50, AT-01 | AF-27, AF-53, AF-55 | Alta |
| AT-47 | Ouvidoria do MTE e Fala.BR | Organização pública | Controle/regulação | Recebe manifestações; seguro-desemprego é o 3º assunto | Prazo da Lei 13.460 | M | M | AT-14, AT-49, AT-01 | AF-54, AF-52 | Alta |
| AT-48 | TCU | Órgão de controle/regulação | Controle/regulação | Audita MTE/Dataprev; determina planos e prazos | Regularidade; evitar pagamento indevido | A | M | AT-14, AT-23, AT-13 | AF-20, AF-21, AF-22 | Alta |
| AT-49 | CGU | Órgão de controle/regulação | Controle/regulação | Controle interno; órgão central das ouvidorias | Integridade | M | M | AT-14, AT-47 | AF-52, AF-77 | Média |
| AT-50 | BACEN e CMN | Órgão de controle/regulação | Controle/regulação | Regulam a ouvidoria e o relacionamento da CAIXA como banco | Conduta | A | B | AT-26, AT-46 | AF-53, AF-55 | Alta |
| AT-51 | Senacon e Procons | Órgão de controle/regulação | Controle/regulação | Fiscalizam o SAC (Decreto 13.135/2026); alcance sobre o benefício incerto | Defesa do consumidor | M | B | AT-45, AT-26 | AF-50, AF-51 | Média |
| AT-52 | ANPD | Órgão de controle/regulação | Controle/regulação | Potencial: LGPD art. 20 sobre decisões automatizadas; nenhuma ação encontrada | Proteção de dados | M | B | AT-14, AT-23, AT-26 | AF-82 | Baixa |
| AT-53 | Anatel | Órgão de controle/regulação | Controle/regulação | Numeração (liberou o 111 à CAIXA em 2020); spoofing; nenhuma ação sobre o 0800 encontrada | Telecom | M | B | AT-33, AT-58 | AF-83 | Baixa |
| AT-54 | MPF, MPT e DPU | Órgão de controle/regulação | Controle/regulação | Ações civis públicas (precedente do Auxílio Emergencial, 2020; trabalho escravo); MPT na greve | Direitos coletivos | M | M | AT-14, AT-23, AT-26, AT-03 | AF-67, AF-68 | Média |
| AT-55 | Poder Judiciário (JEF, Justiça do Trabalho, TST) | Órgão de controle/regulação | Controle/regulação | Bloqueio judicial (B5); indenizações; mediação de greve | — | A | B | AT-26, AT-14, AT-01 | AF-35, AF-67, AF-69 | Média |
| AT-56 | Polícia Federal | Organização pública | Ecossistema externo | Operações contra fraude; recebe comunicação da CAIXA | Repressão | A | M | AT-26, AT-14, AT-59, AT-60 | AF-12, AF-56, AF-57 | Alta |
| AT-57 | ICOM (intérpretes de Libras) | Organização privada | Bastidores | Atendimento em Libras por vídeo, 24h | Contrato com a CAIXA | B | B | AT-07, AT-26 | AF-27 | Média |
| AT-58 | Golpista externo (falsa central, spoofing, phishing) | Ator adverso | Ecossistema externo | Falsifica o 0800 726 0207 ou 0800 726 0101; kit "SIP Caixa Tem"; links falsos de gov.br/MTE | Roubo de conta e de dados | M | A | AT-01, AT-06, AT-28, AT-42 | AF-58, AF-59 | Média |
| AT-59 | Fraudador de habilitação (empresas de fachada, aliciadores) | Ator adverso | Ecossistema externo | Vínculos fictícios e demissões simuladas | Desviar recursos do FAT | M | A | AT-38, AT-40, AT-36 | AF-57 | Alta |
| AT-60 | Adversário interno (empregados da CAIXA, de lotéricas e do SINE cooptados) | Ator adverso | Bastidores | Alteram cadastros, liberam contas, inserem dados | Propina | M | A | AT-44, AT-42, AT-20 | AF-56, AF-57 | Média |
| AT-61 | Sites de terceiros e blogs "caça-clique" | Ator indireto | Ecossistema externo | Principal meio provável de descoberta do canal; informação divergente **[HIPÓTESE]** | Audiência | M | B | AT-01, AT-58 | AF-26, AF-31 | Média |
| AT-62 | Sindicatos (de trabalhadores, dos bancários da CAIXA, de telemarketing) | Ator indireto | Ecossistema externo | Sem homologação obrigatória desde 2017; greve CAIXA em set/2026; ações trabalhistas | Direitos da categoria | M | M | AT-26, AT-32, AT-01 | AF-66, AF-67 | Média |
| AT-63 | Vítima de uso indevido do CPF | Pessoa/papel (vulnerável) | Linha de frente | Descobre fraude ou bloqueio ao consultar **[INFERÊNCIA]** | Reaver o direito | B | A | AT-28, AT-14, AT-59 | AF-79 | Baixa |
| AT-64 | Advogados e despachantes | Ator indireto | Ecossistema externo | Contestações e casos B5; "agilização" **[HIPÓTESE]** | Honorários | M | M | AT-01, AT-55 | AF-84 | Baixa |
| AT-65 | Plataformas de reclamação (Reclame Aqui, consumidor.gov.br) | Ator indireto | Ecossistema externo | Evidência de experiência; reclamações concentradas no MTE e em ex-empregadores | Reputação | B | B | AT-01, AT-14, AT-26 | AF-38, AF-85 | Média |
| AT-66 | MJSP (ENCCLA, Aliança Nacional de Combate a Fraudes Bancárias Digitais) | Organização pública | Ecossistema externo | Coordenação antifraude; menção ao seguro-desemprego não confirmada | Reduzir fraude | M | B | AT-56, AT-50 | AF-86 | Baixa |
| AT-67 | CCAF (câmara de conciliação federal) | Organização pública | Governança/política | Foro de disputas financeiras MTE–CAIXA previsto em contrato | — | B | B | AT-14, AT-26 | AF-15 | Alta |

**Lacunas do inventário.** Não estão identificados por nome:
- a contratada atual do 0800 726 0207;
- a operadora de telecom;
- a plataforma de URA e de CRM;
- o operador do 158;
- os cargos internos da CAIXA (gestor e fiscal de contrato, que existem por exigência das Leis 13.303 e 14.133 **[INFERÊNCIA]**).

Esses papéis estão representados de forma genérica em AT-31, AT-32 e AT-33.

---

## 6.3 Fichas dos atores principais

### AT-14 — MTE (SPT/DGB), gestor da política
- **Descrição:** ministério responsável pela política desde 01/01/2023. A estrutura vigente é a do Decreto 12.764/2025. O DGB coordena "a habilitação, concessão e pagamento" do seguro-desemprego (AF-01). A coordenação-geral aparece em 2024 como "Coordenação-Geral do Seguro-Desemprego, Abono e Identificação Profissional" (AF-16).
- **DECIDE:** habilitação e concessão (pela competência do decreto); recurso em instância única (Res. 957, art. 28, com o conflito de nomenclatura do AF-07); suspensão e cancelamento; medidas cautelares sem manifestação prévia (AF-09); bloqueios a seu pedido (AF-12); reversão de bloqueio da CAIXA.
- **EXECUTA:** emite os lotes "pelo sistema do CONTRATANTE" (AF-11). Na prática, é a Dataprev quem opera esse sistema.
- **INFORMA:** pelo 158, pelo gov.br e pelo app (AF-23).
- **Dores e incentivos:** pressão do TCU sobre fraude e qualidade de dados (AF-20 a AF-22); 3.444 manifestações em ouvidoria no 2º semestre de 2025 (AF-54); prazo de 180 dias para integrar ao eSocial (AF-22).
- **Pontos de contato:** requerimento, notificação, recurso, encaminhamentos feitos pela CAIXA ("procure o MTE") (AF-25, AF-38).
- **Dependências:** Dataprev (operação), CODEFAT (norma), CAIXA (pagamento), SINE e SRTE (presencial).
- **Riscos:** é o titular jurídico das decisões automatizadas (AF-06, AF-82); a nomenclatura legada gera dúvida sobre quem julga recurso (AF-07, AF-72).
- **Fontes:** S-01, S-03, S-04, S-05, S-07, S-08, S-11.

### AT-16 — CODEFAT
- **Descrição:** conselho tripartite (trabalhadores, empregadores e governo) que gere o FAT (Lei 7.998, arts. 18 e 19) (AF-03).
- **DECIDE:** normas operacionais (Res. 957/2022, alterada pelas Res. 1.027/2025, 1.031/2025 e 1.043/2026) (AF-05, AF-63); plano de trabalho anual.
- **EXECUTA:** nada diretamente. A Secretaria-Executiva é exercida pela SPT/DGF (AF-02).
- **INFORMA:** não informa o cidadão.
- **Incentivo:** sustentabilidade do FAT.
- **Ponto de contato com a URA:** nenhum direto.
- **Risco:** normas que não acompanham a estrutura do ministério (por exemplo, a "Secretaria de Trabalho") (AF-07).
- **Fontes:** S-02, S-03.

### AT-23 — Dataprev (processador)
- **Descrição:** empresa pública contratada do MTE (Contrato 20/2024, R$ 816,6 mi, set/2024–set/2027) (AF-16).
- **DECIDE:** nada, em sentido jurídico. A Lei 7.998 não a menciona (AF-04). Porém o motor de regras e de aprendizado de máquina que ela opera **produz efeitos decisórios de fato** (AF-18) **[INFERÊNCIA]**.
- **EXECUTA:** verificação automática nas bases CNIS e eSocial (AF-06, AF-19); emissão de lotes; portal e app; Plataforma de Atendimento.
- **INFORMA:** só pelos sistemas do MTE.
- **Incentivos:** SLA de 98% de disponibilidade em regime 15x6, com glosa (AF-17).
- **Dores:** o TCU apontou falhas de governança contratual e bases divergentes (BOSD e BGSD) (AF-20) e atraso na entrega dos dados "eSocial Negócio" (AF-21).
- **Dependências:** Serpro (eSocial), INSS (CNIS), MTE.
- **Riscos:** fora do regime 15x6 não há garantia de disponibilidade. **[HIPÓTESE]** Isso pode afetar a atualização dos dados que chegam à CAIXA (AF-17).
- **Fontes:** S-05, S-07.

### AT-26 — CAIXA, agente pagador
- **Descrição:** agente pagador único (Res. 957, art. 64, §1º; Lei 7.998, art. 15) (AF-03, AF-08). Contrato 07/2026, por inexigibilidade: R$ 2,25 por parcela, cerca de 170,4 mi parcelas, R$ 383,3 mi, de 16/04/2026 a 16/04/2031. Assinado pelo "Superintendente Nacional Benefícios Sociais" (AF-10).
- **DECIDE:** **apenas** o bloqueio preventivo de cartão ou senha por indício de irregularidade, que o MTE pode reverter (AF-12); a devolução de parcelas com divergência de CPF (AF-11).
- **EXECUTA:** pagamento, abertura automática da Poupança Social Digital, fechamento do lote e devolução em 60 dias, arquivo diário à Dataprev (AF-11); comunicação de indícios de fraude à PF e ao MTE (AF-12).
- **INFORMA:** URA, atendentes, agências e apps sobre status e pagamento. Para concessão e valor, remete ao MTE (AF-25).
- **Dores:** atende pessoas bloqueadas sem poder de decisão (AF-12); ranking BACEN (AF-55); condenações judiciais (AF-69); fraude interna (AF-56).
- **Incentivo:** a tarifa é por parcela **paga**, não por atendimento prestado (AF-08, AF-10) **[INFERÊNCIA]**.
- **Dependências:** os lotes e os dados do MTE (exime-se de inconsistências vindas dele, AF-13).
- **Fontes:** S-03, S-04, S-13, S-15.

### AT-27 — CAIXA, unidades de telesserviços (dona da operação do canal)
- **Descrição:** Centralizadora Nacional de Atendimento em Telesserviços (Brasília), centralizadora em São Paulo e CERATs regionais (AF-46).
- **Papel:** conduz, junto com a Centralizadora Nacional de Contratações, os pregões de atendimento multicanal (AF-45). Detém a URA e os normativos (AF-39) **[INFERÊNCIA]**.
- **DECIDE:** desenho do canal, scripts e contratação.
- **EXECUTA:** gestão operacional.
- **INFORMA:** não se aplica diretamente ao cidadão.
- **Dor:** volume com picos nas datas de pagamento (AF-32, fonte única).
- **Riscos:** troca de contratada (AF-42, AF-43); greve dos empregados (AF-67).
- **Fontes:** S-24, S-25, S-26, S-27.

### AT-28 — URA DTMF do 0800 726 0207
- **Descrição:** canal oficial da CAIXA para consulta de parcela (AF-24, AF-25). Atendimento eletrônico 24h por dia, 7 dias por semana; atendimento humano de segunda a sexta, das 8h às 21h, e aos sábados, das 10h às 16h (AF-24).
- **Funcionamento interno (fonte única, S-17):** DTMF linear, mensagens pré-gravadas, CPF digitado, sem acesso a informação consolidada em tempo real (AF-30).
- **DECIDE:** nada.
- **EXECUTA:** roteamento e autosserviço.
- **INFORMA:** mensagem genérica, "sem detalhamento de status, motivo ou ação" (AF-30).
- **Dores do usuário:** sem callback e sem previsão de fila (AF-37); barreira para pessoas surdas (AF-27).
- **Dependências:** SISDE e SIISO (AF-34) e os lotes do MTE (AF-11).
- **Riscos:** é alvo de spoofing (AF-58). Fora do horário humano, a jornada termina no autosserviço (AF-76). O novo SAC exige menu de até 5 etapas, se for aplicável (AF-50, AF-51).
- **Fontes:** S-13, S-15, S-17, S-19.

### AT-29 — Operador N1
- **Papel:** triagem e consulta básica, com "acesso limitado a sistemas" (AF-33).
- **DECIDE:** nada.
- **EXECUTA:** consulta manual sequencial (AF-34).
- **INFORMA:** sim, e com frequência encaminha ao MTE (AF-38).
- **Dores:** sem histórico de chamadas na tela; pede dados que já estão no CNIS (AF-40).
- **Vínculo empregatício:** se é próprio da CAIXA ou terceirizado, não foi confirmado (AF-44, **[INFERÊNCIA]**).
- **Fonte:** S-17 (única).

### AT-30 — Analista CAIXA N2
- **Papel:** trata exceções, mas continua "dependente de informações externas (MTE/Dataprev)" (AF-33).
- **DECIDE:** não decide bloqueios B5 ou B6 (AF-35).
- **Risco:** é um gargalo nos casos de bloqueio.
- **Fonte:** S-17 (única).

### AT-32 — Terceirizada de contact center
- **Histórico documentado:**
  - Indra: R$ 71 mi em 2 anos (2014), centralizadora de São Paulo;
  - BS Tecnologia: 2019–2021, centralizadora de Brasília; possivelmente em recuperação judicial (AF-44, AF-74);
  - PE 013/5688-2024, sem vencedor encontrado (AF-45);
  - Speedmais: R$ 122,0 mi em 24 meses, a partir de 20/10/2026, objeto "multimeios" (AF-42).
- **Vínculo com o 0800 726 0207:** **[HIPÓTESE]** (AF-43).
- **DECIDE:** nada sobre o direito.
- **EXECUTA:** atendimento N1, tratamento de ocorrências, relatórios.
- **Riscos:** passivo trabalhista; descontinuidade na troca de contrato.
- **Fontes:** S-24 a S-28.

### AT-36 e AT-37 — SD Transacional/BGSD e Análise de Riscos SD
- **Descrição:** sistemas do MTE operados pela Dataprev.
- **Habilitação:** automática por cruzamento de bases (AF-06).
- **Análise de Riscos:** usa "motor de regras de negócio, modelos matemáticos e inteligência artificial (aprendizado de máquina)" para "bloqueio do pagamento" (AF-18).
- **Quem responde:** juridicamente, o MTE. Contratualmente, a Dataprev responde ao MTE (AF-04, AF-20) **[INFERÊNCIA]**.
- **Riscos:** bloqueio que a URA não consegue explicar (AF-35); falta de transparência algorítmica (nenhum relatório de impacto encontrado); LGPD, art. 20 (AF-82).
- **Fontes:** S-05, S-07.

### AT-01 — Trabalhador formal
- **Perfil:** maior público, com cerca de 600 a 670 mil requerimentos por mês em 2025 (AF-62).
- **DECIDE:** nada.
- **EXECUTA:** requer o benefício e **faz a mediação informal entre instituições** (AF-38).
- **Dores:** ping-pong entre CAIXA e MTE (AF-38); recontato (AF-32); notificação apenas digital (AF-06).
- **Pontos de contato:** todos os estágios da seção 6.4.
- **Risco sofrido:** golpes (AF-58, AF-59).
- **Fontes:** S-11, S-15, S-17, S-51.

### AT-07 — Pessoa surda ou com deficiência auditiva ou de fala (representa os vulneráveis AT-06 a AT-09)
- **Situação:** a CAIXA oferece Libras por vídeo (ICOM). Não há TTY oficial encontrado (AF-27).
- **Barreira:** o menu DTMF falado exclui por desenho (AF-73, persona da fonte S-17) **[INFERÊNCIA]**.
- **Exclusão digital sobreposta:** 28 mi de não usuários de internet; 65% acessam só pelo celular; cerca de 40% ficaram sem dados móveis (AF-64).
- **DECIDE / EXECUTA:** nada.
- **Risco:** não ter canal remoto equivalente à URA.
- **Fontes:** S-16, S-54.

### AT-11 — Empregador, RH e contador
- **Papel:** dispara a jornada pelo Empregador Web, com certificado ICP-Brasil (AF-65).
- **Problema documentado:** a duplicidade entre Empregador Web e eSocial gera bloqueios e indeferimentos evitáveis (AF-22).
- **DECIDE:** indiretamente, pelos dados que informa.
- **Risco:** um erro do empregador aparece na URA como bloqueio inexplicável (**[INFERÊNCIA]**); retenção de documentos (AF-85, relato).
- **Fontes:** S-03, S-08, S-59.

### AT-48 — TCU
- **Acórdãos:**
  - 135/2024: governança contratual Strab–Dataprev; conflito entre R$ 1 bi e R$ 1,9 bi;
  - 1114/2025: eSocial;
  - 1621/2026: canais, base de conhecimento, eSocial em 180 dias (AF-20 a AF-22).
- **DECIDE:** determinações ao MTE.
- **Ponto cego:** não há acórdão encontrado sobre a URA ou a tarifa da CAIXA.
- **Fontes:** S-07 a S-10.

### AT-58 — Golpista externo
- **Modo de ação:** falsifica o 0800 da CAIXA com o kit "SIP Caixa Tem" (AF-58) e usa links falsos de gov.br/MTE (AF-59).
- **O que explora:** a confusão de canais e de órgãos (**[INFERÊNCIA]**).
- **Divergência nas fontes:** a imprensa cita tanto o 0800 726 0207 quanto o 0800 726 0101.
- **Fontes:** S-48, S-49.

---

## 6.4 Jornada × atores

| Etapa | Atores ativos | Sistemas | Pontos de falha conhecidos | Evidência |
|---|---|---|---|---|
| **1. Gatilho (demissão)** | AT-11, AT-12, AT-01 a AT-05, AT-59 (fraude) | AT-38, AT-40 | Requerimento ausente ou errado; duplicidade Empregador Web × eSocial gera bloqueio; retenção de documentos | AF-22, AF-65, AF-85 |
| **(1b) Requerimento** (fora da URA) | AT-14, AT-19, AT-20, AT-21, AT-22 (defeso legado) | AT-41, AT-36, AT-39 | Notificação apenas digital; verificação automática sem análise de fatos fora das bases | AF-06, AF-60 |
| **2. Descoberta do canal** | AT-01, AT-61, AT-58, AT-10 | Busca na web | Seis ou mais números CAIXA mais o 158; blog diz que o 0800 foi "substituído"; outro diz que serve para requerer (contradito) | AF-24, AF-26, AF-27, AF-29 |
| **3. Ligação** | AT-01, AT-28, AT-33 (telecom, não identificada) | AT-34 | Picos nas datas de pagamento; spoofing do número; 158 com horário sem fonte oficial | AF-29, AF-32, AF-58 |
| **4. Menu da URA** | AT-28 | AT-28 | DTMF linear, opções genéricas; exclusão de pessoas surdas; rótulos e numeração do menu **não encontrados** | AF-30, AF-27 |
| **5. Autenticação** | AT-28, AT-01, AT-10 | AT-35 | CPF ou "opção 5" com NIS, em conflito; "CPF não localizado" encerra o atendimento; terceiro pode digitar o CPF **[HIPÓTESE]** | AF-31, AF-80 |
| **6. Autosserviço** | AT-28 | AT-35, lotes de AT-36 | Mensagem sem status, motivo ou ação; sem tempo real; fora do horário humano a jornada termina aqui | AF-30, AF-41, AF-76 |
| **7. Transbordo** | AT-28, AT-34 | ACD/PABX | Espera de 30–180 s, sem previsão nem callback; abandono não medido | AF-37 |
| **8. Atendimento humano** | AT-29, AT-30, AT-31, AT-32, AT-43 | AT-35, sistemas do MTE, CNIS (indireto) | Consulta manual sequencial; pedido de dados que já estão no CNIS; sem base de conhecimento única | AF-33, AF-34, AF-40, AF-22 |
| **9. Resolução ou encaminhamento** | AT-26, AT-14, AT-18, AT-55, AT-44 | — | B6 → "procure o MTE"; B5 → Judiciário; B1 sem explicação compreensível; divergência no CNIS fora da autonomia da CAIXA; ping-pong; recontato de 12,11% no mesmo dia | AF-35, AF-38, AF-32 |
| **10. Pós-atendimento** | AT-45, AT-46, AT-47, AT-14 (recurso), AT-51, AT-50, AT-55, AT-65 | AT-41 (recurso) | Ouvidoria "reativa"; recurso em 120 dias, análise de cerca de 30 dias e lenta segundo o TCU; não está claro qual regime de reclamação vale (SAC, BACEN ou Lei 13.460) | AF-07, AF-22, AF-51, AF-52, AF-75 |

**Ressalva de fonte.** As etapas 4 a 9 vêm principalmente de S-17 (fonte única). Para "falar com atendente" e "consultar parcela", a página oficial da CAIXA confirma apenas o escopo e o horário (AF-24, AF-25).

---

## 6.5 Relações e fluxos

**Tipos de relação**

- **Contratual:**
  - MTE e CAIXA: Contrato 07/2026 (AF-10);
  - MTE e Dataprev: Contrato 20/2024 (AF-16);
  - CAIXA e terceirizada: pregões e o contrato com a Speedmais (AF-42 a AF-45);
  - CAIXA e ICOM (AF-27);
  - CAIXA e rede de lotéricas e CAIXA Aqui (**[INFERÊNCIA]**).
- **Dados:**
  - eSocial (Serpro) e CNIS alimentam a Dataprev (AF-19);
  - a Dataprev envia os lotes semanais à CAIXA em nome do MTE;
  - a CAIXA envia o arquivo diário à Dataprev (AF-11);
  - a CAIXA faz o batimento com a base CPF da RFB (AF-11);
  - o MTE pede documentos à CAIXA pelo SIRCA (AF-15).
- **Dinheiro:**
  - o FAT financia as contas suprimento da CAIXA, e o saldo é remunerado pela Selic em favor do FAT (AF-08);
  - a CAIXA paga o cidadão;
  - a parcela não sacada volta ao FAT depois de 67 dias (AF-08);
  - o MTE paga tarifa à CAIXA (AF-10) e paga a Dataprev (AF-16).
- **Prestação de contas:**
  - o MTE presta contas ao TCU, à CGU e ao Congresso (AF-20 a AF-22);
  - a CAIXA presta contas ao BACEN como banco (AF-53), ao MTE pelo IMR (AF-10) e ao TCU como empresa pública.
- **Reclamação:**
  - na CAIXA: cidadão → SAC → Ouvidoria CAIXA → BACEN;
  - no MTE: cidadão → Ouvidoria MTE e Fala.BR → CGU;
  - fora dos dois: cidadão → Procon, Senacon ou Judiciário (AF-27, AF-51, AF-54).
- **Repressão:** a CAIXA e o MTE comunicam indícios à PF (AF-12, AF-57).

```mermaid
graph LR
  AT13[AT-13 Congresso] -->|lei| AT16[AT-16 CODEFAT]
  AT16 -->|resoluções| AT14[AT-14 MTE SPT/DGB]
  AT16 -->|gere| AT17[AT-17 FAT/DGF]
  AT14 -->|contrato 20/2024| AT23[AT-23 Dataprev]
  AT15[AT-15 MTE SE/DTI] -->|assina contratos| AT26[AT-26 CAIXA agente pagador]
  AT14 -->|contrato 07/2026 / lotes| AT26
  AT24[AT-24 Serpro eSocial] -->|dados| AT23
  AT39[AT-39 CNIS] -->|vínculos| AT36[AT-36 SD Transacional/BGSD]
  AT40[AT-40 eSocial] --> AT36
  AT38[AT-38 Empregador Web] --> AT36
  AT11[AT-11 Empregador] -->|comunica dispensa| AT38
  AT23 -->|opera| AT36
  AT23 -->|opera| AT37[AT-37 Análise de Riscos ML]
  AT37 -->|bloqueio| AT36
  AT36 -->|lotes semanais| AT26
  AT26 -->|arquivo diário| AT23
  AT25[AT-25 RFB base CPF] -->|batimento| AT26
  AT17 -->|recursos| AT26
  AT26 -->|paga| AT01[AT-01 Trabalhador]
  AT26 --> AT27[AT-27 Telesserviços CAIXA]
  AT27 -->|pregão| AT32[AT-32 Terceirizada ?]
  AT32 --> AT29[AT-29 Operador N1]
  AT01 -->|liga 0800 726 0207| AT28[AT-28 URA DTMF]
  AT28 -->|consulta| AT35[AT-35 SISDE/SIISO]
  AT28 -->|transbordo| AT29
  AT29 --> AT30[AT-30 Analista N2]
  AT30 -.->|consulta indireta| AT36
  AT29 -.->|"procure o MTE"| AT21[AT-21 Central 158]
  AT21 --> AT14
  AT01 -->|requer/recorre| AT41[AT-41 CTPS Digital/gov.br]
  AT41 --> AT36
  AT01 -->|reclama| AT45[AT-45 SAC CAIXA]
  AT45 --> AT46[AT-46 Ouvidoria CAIXA]
  AT46 --> AT50[AT-50 BACEN]
  AT01 -->|reclama| AT47[AT-47 Ouvidoria MTE/Fala.BR]
  AT48[AT-48 TCU] -->|acórdãos| AT14
  AT48 --> AT23
  AT26 -->|indícios de fraude| AT56[AT-56 PF]
  AT58[AT-58 Golpista] -.->|spoofing| AT01
  AT59[AT-59 Fraudador] -.->|vínculo fictício| AT38
  AT55[AT-55 Judiciário] -->|bloqueio B5| AT26
```

---

## 6.6 Matriz poder × interesse

| Quadrante | Atores | Justificativa |
|---|---|---|
| **Gerenciar de perto** (poder A, interesse A ou M) | AT-14 MTE, AT-26 CAIXA, AT-23 Dataprev, AT-16 CODEFAT, AT-15 MTE SE/DTI, AT-48 TCU, AT-56 PF | Decidem, executam ou fiscalizam o núcleo do benefício. O TCU tem determinações em curso (AF-22). A PF reage a fraude, inclusive fraude interna (AF-56). |
| **Manter satisfeito** (poder A ou M, interesse B) | AT-13 Congresso, AT-50 BACEN/CMN, AT-55 Judiciário, AT-24 Serpro, AT-25 RFB, AT-22 INSS, AT-51 Senacon/Procons, AT-52 ANPD, AT-53 Anatel, AT-66 MJSP, AT-33 fornecedores de tecnologia | Podem impor regra, sanção ou indisponibilidade, mas não acompanham o dia a dia da URA. A atuação de Senacon, ANPD e Anatel sobre este serviço **não foi encontrada**. |
| **Manter informado** (poder B ou M, interesse A ou M) | AT-01 a AT-10, AT-63 (cidadãos e vulneráveis), AT-11 empregador, AT-19 SRTE, AT-20 SINE, AT-21 158, AT-27 Telesserviços, AT-29 N1, AT-30 N2, AT-31 supervisão, AT-32 terceirizada, AT-44 rede física, AT-45 SAC, AT-46 e AT-47 ouvidorias, AT-49 CGU, AT-54 MP/DPU, AT-62 sindicatos, AT-64 advogados | Alto interesse e pouco poder de decisão. O cidadão "assume papel de mediador informal" (AF-38). Para o MP e a DPU, a classificação é discutível: o poder é latente (AF-68). |
| **Monitorar** (poder e interesse B) | AT-12 empregador doméstico, AT-57 ICOM, AT-61 blogs, AT-65 plataformas de reclamação, AT-67 CCAF | Participação periférica, mas os blogs influenciam a descoberta do canal (AF-26). |
| **Fora da matriz (adversos)** | AT-58, AT-59, AT-60 | Têm interesse alto e poder médio, que vem da exploração da confusão de canais e do acesso interno. A matriz clássica não se aplica a eles (ver a decisão D-02 em 6.8). |
| **Sistemas** | AT-28, AT-34 a AT-43 | Têm "poder" no sentido de condicionar a decisão (AT-36, AT-37), mas não têm interesse próprio. A decisão D-01 trata disso. |

---

## 6.7 Registro de afirmações

| ID | Afirmação | Classificação | Fonte(s) | Data da fonte | Confiança | Como poderia ser refutada |
|---|---|---|---|---|---|---|
| AF-01 | Pelo Decreto 12.764/2025, compete ao DGB/SPT do MTE coordenar "a habilitação, concessão e pagamento" do seguro-desemprego e a integração com o SINE | FATO | S-01 | 28/11/2025 | Alta | Decreto posterior que altere a estrutura |
| AF-02 | A SPT exerce a Secretaria-Executiva do CODEFAT; o DGF faz a gestão econômico-financeira do FAT | FATO | S-01 | 28/11/2025 | Alta | Texto do decreto |
| AF-03 | A Lei 7.998 cria o CODEFAT tripartite para gerir o FAT; o art. 15 atribui o pagamento aos bancos oficiais federais; o art. 19, XIV, fixa a meta de 30 dias | FATO | S-02 | consulta 14/11/2026 | Alta | Texto compilado da lei |
| AF-04 | A Lei 7.998 não menciona a Dataprev | FATO | S-02 | consulta 14/11/2026 | Alta | Encontrar o termo na lei ou em lei conexa |
| AF-05 | A Res. CODEFAT 957/2022 é a norma operacional vigente, alterada pelas Res. 1.027/2025 e 1.031/2025. A Res. 1.036/2026 é citada, mas não foi verificada | FATO (base de 2022) | S-03 | 21/09/2022; alterações de 11 e 12/2025 | Alta / Baixa (1.036) | Resolução que revogue ou consolide a 957 |
| AF-06 | A verificação dos critérios é automática, pelo sistema, com base em CNIS, FGTS, GFIP e eSocial. As notificações são exclusivamente digitais. O recurso não analisa fatos não registrados nas bases | FATO | S-03 | 2022, vigente | Alta | Alteração da Res. 957 |
| AF-07 | O recurso vai até 120 dias e é julgado pela "Secretaria de Trabalho do MTE" em instância única (Res. 957, art. 28). Essa unidade não existe no Decreto 12.764/2025, e o responsável provável hoje é a SPT/DGB. **Conflito de nomenclatura** | FATO + INFERÊNCIA | S-03, S-01, S-12 | 2022 / 2025 / 25/09/2026 | Média | Portaria de delegação ou regimento interno que nomeie a unidade julgadora |
| AF-08 | A CAIXA é o agente pagador (art. 64, §1º). Os lotes são semanais, a tarifa segue o contrato (art. 66), a parcela vale 67 dias e o saldo das contas suprimento é remunerado pela Selic em favor do FAT | FATO | S-03, S-15 | 2022; acesso 14/11/2026 | Alta | Alteração normativa |
| AF-09 | São possíveis medidas cautelares sem manifestação prévia em caso de suspeita fundamentada (art. 23, §4º) e compensação automática de valores indevidos (art. 25 da Res. 957 e art. 25-A da Lei 7.998) | FATO | S-03, S-02 | 2022 | Alta | Texto normativo |
| AF-10 | Contrato MTE–CAIXA 07/2026: inexigibilidade 05/2026; R$ 2,25 por parcela; 170.366.759 parcelas; R$ 383.325.207,75; vigência de 16/04/2026 a 16/04/2031. Modalidades: Formal com Bolsa Qualificação, Pescador, Doméstico e Resgatado. Sucede o Contrato 11/2021. Assinado pelo Secretário-Executivo do MTE e pelo Superintendente Nacional Benefícios Sociais da CAIXA | FATO | S-04, S-06 | 16/04/2026 | Alta | Termo aditivo ou rescisão |
| AF-11 | As parcelas são emitidas pelo sistema do MTE e transmitidas à CAIXA. A CAIXA faz o batimento com a base CPF da RFB e devolve as divergências, abre a Poupança Social Digital automaticamente e envia o arquivo diário à "DATAPREV/SEPRT" | FATO | S-04 | 16/04/2026 | Alta | Documento técnico com outro fluxo (por exemplo, API em tempo real) |
| AF-12 | A CAIXA faz bloqueios preventivos por indício de irregularidade e comunica o MTE, que pode revertê-los. A CAIXA "se responsabilizará pelo atendimento a beneficiários [...] bloqueados" (5.3.23.5). O MTE tem "total responsabilidade" sobre os bloqueios feitos a seu pedido. A CAIXA comunica indícios à PF | FATO | S-04 | 16/04/2026 | Alta | Aditivo contratual |
| AF-13 | A CAIXA não responde por pagamentos indevidos ou atrasados decorrentes de inconsistências nas informações do MTE (5.3.6.8) | FATO | S-04 | 16/04/2026 | Alta | Texto contratual |
| AF-14 | Não foi encontrada no Contrato 07/2026 cláusula de atendimento telefônico nem SLA de atendimento; o Anexo V (IMR) estava ilegível | FATO (ausência na leitura) | S-04 | 16/04/2026 | Média | Leitura completa do Anexo V ou de outro instrumento (ACT, S-04b) |
| AF-15 | O MTE pede documentos pelo Portal de Demandas (SIRCA), com prazo de 15 dias corridos ou 30 dias úteis; disputas financeiras podem ir à CCAF | FATO | S-04 | 16/04/2026 | Alta | Texto contratual |
| AF-16 | Contrato MTE–Dataprev 20/2024: R$ 816.572.163,41; 06/09/2024 a 06/09/2027. Cobre SD Transacional, BGSD (até 50 usuários designados), Análise de Riscos, Plataforma de Atendimento e CTPS Digital. Área gestora: CG do Seguro-Desemprego, Abono e Identificação Profissional | FATO | S-05 | 06/09/2024 | Alta | Termo aditivo (já existe um, de redução por imunidade tributária) |
| AF-17 | SLA de 98% de disponibilidade para SD Transacional e BGSD em regime estendido 15x6 (seg–sáb, 7h–22h), com TMRI de 2h e glosa | FATO | S-05 | 06/09/2024 | Alta | Anexo de ANS revisado |
| AF-18 | A "Análise de Riscos – SD" usa motor de regras, modelos matemáticos e aprendizado de máquina para identificar comportamentos inapropriados e "efetuar tempestivamente o bloqueio do pagamento". Área gestora: SE/DTI do MTE | FATO | S-05 | 06/09/2024 | Alta | Documentação técnica que mostre outro escopo |
| AF-19 | Segundo o TCU, o processamento é contínuo, com bases da Dataprev, e termina no envio de lotes à CEF. O CNIS é usado em tempo real desde 2011. O data lake do eSocial é mantido pelo Serpro e a Dataprev o transforma em "eSocial Negócio" | FATO | S-07 | 21/05/2025 | Alta | Inteiro teor e manifestação da Dataprev |
| AF-20 | Acórdão 135/2024: "falhas na governança da relação contratual" entre Strab e Dataprev; base BOSD distinta da BGSD; agentes credenciados podiam alterar dados sem registro. Valores em conflito: **"ultrapassavam R$ 1 bilhão"** (voto do TCU no Acórdão 1114/2025) e **R$ 1,9 bilhão** (imprensa) | FATO, com conflito de valores | S-07, S-09, S-10 | 31/01/2024; 2025 | Alta (fato) / Média (valor) | Inteiro teor do Acórdão 135/2024 com o valor apurado |
| AF-21 | Acórdão 1114/2025: "baixo nível de auditabilidade do eSocial"; plano de ação do MTE com a Dataprev em 30 dias | FATO | S-07 | 21/05/2025 | Alta | Monitoramento posterior |
| AF-22 | Acórdão 1621/2026: a duplicidade Empregador Web × eSocial gera bloqueios e indeferimentos; recursos lentos; falta base de conhecimento única para atendentes, inclusive do Sine; prazo de 180 dias para integrar ao eSocial. A notícia não cita a CAIXA | FATO | S-08 | 24/06/2026 (notícia de 02/07/2026) | Alta | Inteiro teor que mencione a CAIXA ou a URA |
| AF-23 | O gov.br declara que o serviço é "do Ministério do Trabalho e Emprego". O teleatendimento indicado é o 158. O requerimento é feito no portal da Dataprev ou no app CTPS. A página não informa telefone da CAIXA | FATO | S-11 | 25/09/2026 | Alta | Atualização da página |
| AF-24 | A página oficial da CAIXA lista o **0800 726 0207, "Atendimento CAIXA Cidadão"** (PIS, Benefícios Sociais, FGTS, Cartão Social), com atendimento eletrônico 24h por dia, 7 dias por semana, e humano de segunda a sexta, 8h–21h, e aos sábados, 10h–16h. **Conflito de acesso:** um caderno leu a página por inteiro em 14/11/2026; outro teve erro de redirecionamento e registrou o número como "não confirmado oficialmente" | FATO | S-13 | acesso 14/11/2026 | Média-Alta | Nova leitura da página; ligação de teste |
| AF-25 | O FAQ da CAIXA lista o "Serviço de Atendimento ao Cidadão, pelo 0800 726 0207" para consultar a liberação da parcela e remete as dúvidas de concessão e valor ao MTE. A CAIXA se declara "Agente Pagador" | FATO | S-14, S-15 | acesso 14/11/2026 | Média-Alta | Idem AF-24 |
| AF-26 | Um blog afirma que o 0800 726 0207 "foi utilizado no passado" e que o atendimento trabalhista foi centralizado no 158. **Versão em conflito com AF-24 e AF-25** (página oficial) e com os dados de 2025 da S-17 | FATO (sobre o que o blog diz) | S-18 | sem data | Baixa (como fato institucional) | A página oficial já contradiz o blog |
| AF-27 | Outros números da CAIXA: Alô CAIXA 4004 0104 / 0800 104 0104 (o mesmo número do WhatsApp), SAC 0800 726 0101, Ouvidoria 0800 725 7474, Denúncias 0800 721 0738, Bolsa Família 111. Libras por vídeo via ICOM. Nenhum TTY oficial (um blog cita o 0800 726 2492 sem confirmação) | FATO | S-13, S-16, S-20 | acesso 14/11/2026 | Alta (números oficiais) / Baixa (TTY) | Página oficial que liste TTY |
| AF-28 | Em 2012 a CAIXA lançou o 0800 726 0207 para PIS, seguro-desemprego, FGTS e Cartão Social, com 1.500 operadores e expectativa de 250 mil ligações/dia | FATO (fonte antiga) | S-22, S-23 | 10/2012 | Média | Arquivo de release da CAIXA |
| AF-29 | O 158 do MTE é canal de requerimento, de agendamento presencial nas SRTE e de recurso. O horário não tem fonte oficial: os blogs divergem (seg–sáb 7h–19h ou eletrônico 24h) | FATO / lacuna | S-11, S-12, S-15, S-20 | 25/09/2026; 03/11/2023 | Alta (existência) / Baixa (horário) | Página oficial do Alô Trabalho |
| AF-30 | A URA do 0800 726 0207 é DTMF linear, com mensagens pré-gravadas e CPF digitado. "Não acessa informações consolidadas em tempo real" e oferece informação "sem detalhamento de status, motivo ou ação" | FATO (**fonte acadêmica única**) | S-17 | 2026/1 (dados out–dez/2025) | Média | Gravação de chamada de teste; documentação da CAIXA |
| AF-31 | **Conflito de identificação:** CPF (S-17, dados de 2025) ou "opção 5" com NIS e dados cadastrais (blog de data incerta, provavelmente antigo) | FATO (sobre o que as fontes dizem) | S-17, S-19 | 2026 / incerta | Baixa | Ligação de teste ao 0800 726 0207 |
| AF-32 | Out–dez/2025: 670.685 chamadas; pico de 46.826 em 15/10/2025; duração média de 49,4 s; recontato no mesmo dia por CPF de 12,11% (cerca de 81.244 chamadas); capacidade de 250 mil/dia; custo de R$ 0,0414 por chamada; picos nas datas de pagamento e às 9h | FATO (**fonte acadêmica única**, dados internos declarados) | S-17 | 2026/1 | Média/Baixa | Dados oficiais da CAIXA (relatório integrado, LAI) |
| AF-33 | Papéis: operador N1 (triagem, acesso limitado); analista CAIXA N2 (exceções, dependente de MTE e Dataprev); técnico do MTE de back-office (B6, contestações, sem contato com o cidadão); a Ouvidoria tem "atuação reativa"; há treinamento e monitoramento de qualidade | FATO (**fonte única**) | S-17 | 2026/1 | Média | Termo de referência do pregão de atendimento; entrevistas |
| AF-34 | O atendente consulta em sequência SISDE, SIISO, sistemas do MTE (B6) e Dataprev (CNIS). A fonte define o SISDE de forma inconsistente ("Sistema de Cadastro/Documentos" e "sistema Caixa de gestão do SDE"). Há PABX/ACD e o CadÚnico "quando aplicável" | FATO (**fonte única**, inconsistência interna) | S-17 | 2026/1 | Baixa/Média | Documentação interna da CAIXA |
| AF-35 | Códigos B1 (CAIXA), B5 (Judiciário) e B6 (MTE). A CAIXA "não possui autonomia" para B5 e B6 | FATO (**fonte única**) | S-17 | 2026/1 | Média | Normativo FP128 ou FP051, ou resposta via LAI |
| AF-36 | B1 corresponde aos bloqueios preventivos do item 5.3.23 e B6 aos bloqueios pedidos pelo MTE | HIPÓTESE | S-17, S-04 | — | Baixa | Tabela oficial de códigos |
| AF-37 | Espera de 30–180 s para o atendente, sem indicação de fila e sem callback. Abandono e FCR não medidos (FCR proxy de 87,89%) | FATO (**fonte única**) | S-17 | 2026/1 | Média | Relatórios de ACD |
| AF-38 | Efeito ping-pong ("A Caixa manda procurar o MTE, e o MTE manda voltar para a Caixa"). O cidadão vira mediador informal | FATO (relatos compilados) | S-17 | 2026/1 | Média (como experiência) | Pesquisa com usuários |
| AF-39 | O fluxo segue os normativos internos FP128 e FP051; há o repositório "Chat CAIXA" de apoio | FATO (**fonte única**) | S-17 | 2026/1 | Baixa | Confirmação da CAIXA |
| AF-40 | Princípio do once-only: 7 de 12 dados (58%) têm algum grau de violação. O atendente pede empregador e datas que já estão no CNIS | FATO (**fonte única**) | S-17 | 2026/1 | Média | Observação de atendimento |
| AF-41 | A URA só consulta dados já presentes na CAIXA (lotes e pagamentos) e não tem acesso ao motivo de indeferimento | INFERÊNCIA (do lote) + HIPÓTESE (sem acesso) | S-04, S-17 | — | Média/Baixa | Documento de integração por API entre MTE/Dataprev e CAIXA |
| AF-42 | Contrato CAIXA–Speedmais Soluções Ltda (CNPJ 22.148.707/0001-82), de "atendimento multimeios", R$ 122.036.712,24, assinado em 25/08/2026, 24 meses a partir de 20/10/2026 | FATO | S-24 | 28/08/2026 | Média-Alta | Extrato no DOU ou no portal da CAIXA |
| AF-43 | O contrato da Speedmais cobre o 0800 726 0207 | **HIPÓTESE** | S-24 (sem menção ao canal) | — | Baixa | Termo de referência ou resposta via LAI |
| AF-44 | Histórico de contratadas: Indra (R$ 71 mi em 2 anos, centralizadora de SP, 2014; mais de 1.400 operadores, supervisores e gerentes); BS Tecnologia (centralizadora nacional de Brasília, 2019–2021) | FATO (fontes antigas) | S-26, S-27 | 2014; 2020 | Média | Extratos no DOU |
| AF-45 | O PE 013/5688-2024 tratou de atendimento multicanal por 12 meses; vencedor e valor não encontrados | FATO | S-25 | 01/2024 | Média | Portal de licitações da CAIXA |
| AF-46 | A CAIXA tem unidades próprias: Centralizadora Nacional de Atendimento em Telesserviços, centralizadora de SP e CERATs regionais | FATO (fontes secundárias) | S-26, S-27, cadastros CNPJ | vários | Média | Organograma oficial |
| AF-47 | Em 2024 a CAIXA "estava contratando" contact center SaaS com IA, assistente virtual cognitivo e speech to text; fornecedor não identificado | FATO | S-29 | 24/04/2024 | Média | Contrato correspondente |
| AF-48 | Não há evidência pública de voicebot ou IA na URA do seguro-desemprego até 11/2026. A IA generativa da CAIXA (cerca de 55 mil perguntas/dia em 2025) e o projeto Genesys/Claro (gerentes de agência) não tratam da URA | INFERÊNCIA (com base em FATOS) | S-17, S-30, S-31 | 2026 | Média | Anúncio oficial de IA na URA |
| AF-49 | Operadora de telecom, plataforma de URA, ASR/TTS, CRM, gravação e WFM do canal: não encontrados | FATO (ausência) | buscas em S-24, S-25, imprensa | 14/11/2026 | — | Encontrar contratos no PNCP ou no portal da CAIXA |
| AF-50 | O Decreto 13.135/2026 (09/10/2026, DOU de 13/10/2026, em vigor desde 02/11/2026) revogou o Decreto 11.034/2022 e alcança bancos. Prevê menu de até 5 etapas, cancelamento em todos os níveis, IA só na triagem, atendimento humano das 8h às 20h todos os dias, 80% das chamadas em 20 s, retorno em 5 min e resposta em 7 dias. **Detalhes vindos da imprensa; texto integral não lido** | FATO (via imprensa) | S-32, S-33, S-34, S-35, S-36 | 13/10 e 02/11/2026 | Média | Texto integral no Planalto |
| AF-51 | A jurisprudência diverge sobre aplicar o CDC a banco que opera programa governamental (PASEP: não; FGTS/TRF3: sim). Há duas leituras: usuário de serviço público (Lei 13.460) ou consumidor equiparado (SAC, Procon) | FATO + INFERÊNCIA | S-40, S-37 | datas não extraídas | Média | Precedente do STJ específico ou manifestação da Senacon |
| AF-52 | A Lei 13.460/2017 vale para a administração indireta (o que inclui a CAIXA) e fixa decisão em 30 dias, ouvidorias e avaliação anual | FATO | S-37 | consulta 14/11/2026 | Alta | Texto da lei |
| AF-53 | A Res. CMN 4.860/2020 (ouvidorias), alterada pela 5.182/2024, e a Res. CMN 4.949/2021 (relacionamento com "clientes e usuários") alcançam a CAIXA como banco | FATO | S-38, S-39 | 2020–2024 | Média-Alta | Versão consolidada no BCB |
| AF-54 | Ouvidoria do MTE, 2º semestre de 2025: o seguro-desemprego foi o 3º assunto, com 3.444 manifestações | FATO (via snippet; conferir no PDF) | S-42 | 2025 | Média | Leitura do PDF |
| AF-55 | No ranking BACEN do 2º trimestre de 2025, a CAIXA ficou em 11º lugar, com índice de 24,82 e 3.546 reclamações procedentes | FATO (agregador) | S-43 | 2025 | Média-Baixa | Ranking oficial do BCB |
| AF-56 | Operação Farra Brasil 14 (PF/RJ, a partir de abr/2025): fraude via Caixa Tem com empregados da CAIXA e de lotéricas subornados; contas com seguro-desemprego atingidas; estimativa de cerca de R$ 2 bi entre 2020 e 2025; demissões pela CAIXA | FATO (imprensa) | S-45 | 22/04/2025 | Média | Comunicado oficial da PF |
| AF-57 | Labor Fictus (06/05/2026): cerca de 1.200 requerimentos, 69 empresas de fachada, R$ 8 mi, com inteligência do MTE. RedeX (GO): servidores temporários do Sine inserindo dados fraudulentos (data incerta) | FATO (imprensa) | S-46, S-47 | 06/05/2026; incerta | Média | Releases da PF |
| AF-58 | Golpe de falsa central: spoofing do 0800 da CAIXA com o kit "SIP Caixa Tem". As reportagens citam 0800 726 0207 e 0800 726 0101 | FATO (imprensa; números divergentes) | S-48 | datas não verificadas | Média | Alerta oficial da CAIXA ou da Anatel |
| AF-59 | Phishing de "seguro-desemprego" imitando gov.br/MTE; orientação de usar gov.br, o 158 ou o Fala.BR; alerta de golpe do eSocial de 06/06/2025 | FATO (secundário) | S-49, S-64 | 2025 | Média | Alerta oficial do MTE |
| AF-60 | Desde 1/11/2025 o seguro-defeso é gerido pelo MTE (MP 1.323/2025), e os pedidos anteriores ficam com o INSS (998.706 requerimentos entre 1/11/2025 e 21/02/2026). **Versão em conflito:** um snippet de documento enviado à Câmara afirma que o INSS mantém a habilitação e a concessão do pescador (fonte primária não aberta, provavelmente anterior à mudança) | FATO + conflito | S-50; snippet sem URL | 2025–2026 | Média-Alta (mudança) / Baixa (snippet) | Texto da MP 1.323 ou da lei de conversão |
| AF-61 | Para o pescador, a parcela fica disponível a partir da segunda terça-feira após o lote. Em jul/2026 a CAIXA pagou R$ 874,5 mi retroativos a 149 mil pescadores com direito já reconhecido pelo INSS | FATO | S-04, S-50 | 2026 | Alta / Média | Dados do MTE |
| AF-62 | Trabalhador formal: cerca de 580 a 672 mil requerimentos por mês em 2025 (base BGSD, via IJSN); 7,44 mi em 2024 | FATO | S-51 | 2025 | Alta / Média | Painel oficial do MTE |
| AF-63 | 2.772 resgatados em 2025. A Res. CODEFAT 1.043/2026 amplia o SDTR para até 6 parcelas, com divergência na data de corte (2/6 ou 2/7/2026) | FATO | S-52, S-53 | jan/2026; ago/2026 | Alta / Média | Texto da Res. 1.043 |
| AF-64 | TIC Domicílios 2025: cerca de 28 mi de não usuários (16 mi com 60 anos ou mais); 65% só pelo celular; cerca de 40% ficaram sem dados móveis; 12% pediram a outra pessoa para usar o gov.br; 77% de uso de internet na área rural | FATO | S-54, S-55 | dez/2025 | Alta | Nova edição da pesquisa |
| AF-65 | O empregador transmite a dispensa pelo Empregador Web, com certificado ICP-Brasil (Res. 957, art. 40). No pedido do doméstico, é exigido o CPF do empregador | FATO | S-03, gov.br doméstico (snippet) | 2022; 2026 | Alta | Integração ao eSocial (AF-22) pode mudar isso |
| AF-66 | A homologação sindical da rescisão deixou de ser obrigatória com a Lei 13.467/2017 | FATO (texto não reaberto) | S-57 | 2017 | Média | Texto da CLT vigente |
| AF-67 | Greve dos empregados da CAIXA a partir de 10/09/2026. O TST fixou efetivo mínimo de 60% e julgou a greve não abusiva; o MPT pediu mediação. Os terceirizados não estavam envolvidos | FATO (imprensa) | S-58 | 15/09/2026 | Média | Decisão do TST |
| AF-68 | Em 2020, MPF, MPT e DPU ajuizaram ACP contra União, Dataprev e CAIXA sobre o Auxílio Emergencial, com deferimento parcial. É precedente de atuação conjunta | FATO (fonte antiga) | S-44 | 2020 | Alta | — |
| AF-69 | A União foi condenada a indenizar vítima de fraude no saque do seguro-desemprego (JEF do TRF3). A CAIXA foi condenada por negar o saque quando o PIS estava vinculado a outra pessoa | FATO (datas não confirmadas) | S-40, S-41 | incerta | Média | Inteiro teor |
| AF-70 | Ordem de pagamento: conta indicada, depois conta CAIXA, depois Poupança Social Digital (CAIXA Tem), depois canais presenciais com Cartão Social. Rede: mais de 9 mil CAIXA Aqui e mais de 55 mil terminais | FATO | S-11, S-13, S-14 | 2026 | Alta | Atualização das páginas |
| AF-71 | O SAC da CAIXA usa CSAT e metas de resolubilidade, com resposta em 7 dias corridos (2024) | FATO | S-29 | 24/04/2024 | Média | Relatório da CAIXA |
| AF-72 | Textos de 2026 ainda usam nomenclatura legada ("Ministério do Trabalho e Previdência", "Secretaria de Trabalho", "DATAPREV/SEPRT", "SEPRT" na página da CAIXA) | INFERÊNCIA (com base em FATOS) | S-02, S-03, S-04, S-14 | 2022–2026 | Alta | — |
| AF-73 | As personas "José", "Carla" e "Dona Marlene" (baixa escolaridade, bloqueio B6 com três órgãos, deficiência auditiva) | HIPÓTESE ilustrativa (persona construída) | S-17 | 2026/1 | Baixa | Pesquisa primária com usuários |
| AF-74 | A BS Tecnologia e Serviços está "em recuperação judicial" (documento do Senado, outra licitação) | FATO (snippet) | S-28 | incerta | Baixa | Consulta processual |
| AF-75 | Recurso: análise de cerca de 30 dias; agendamento presencial pelo 158, pelo Facilita ou no SINE | FATO | S-12 | 25/09/2026 | Alta | Atualização da página |
| AF-76 | Fora do horário humano, a jornada na URA termina no autosserviço ou em recontato | INFERÊNCIA | S-13 | — | Média | Existência de callback ou fila noturna |
| AF-77 | A CGU apontou R$ 149 mi em possíveis pagamentos irregulares de seguro-desemprego em 2018 | FATO (agregador, fonte antiga) | S-63 | ~2019 | Baixa | Relatório da CGU |
| AF-78 | *(reservado, não usado)* | — | — | — | — | — |
| AF-79 | A pessoa cujo CPF foi usado em fraude de habilitação pode descobrir o problema ao consultar a URA ou o app | INFERÊNCIA | S-46 | — | Baixa | Casos documentados |
| AF-80 | Familiares ligam no lugar do beneficiário digitando o CPF dele | HIPÓTESE | S-17, S-54 | — | Baixa | Regra de atendimento a terceiros |
| AF-81 | Refugiados podem obter CPF e CTPS e trabalhar formalmente. Barreiras de documento e de idioma na URA são hipótese | FATO + HIPÓTESE | S-56 | s.d. | Baixa (barreira) | Relatos de migrantes |
| AF-82 | O art. 20 da LGPD garante revisão de decisões automatizadas. Nenhuma ação da ANPD sobre o seguro-desemprego foi encontrada | FATO (texto não reverificado) + ausência | Planalto LGPD (S-37b) | 2018 | Média | Ação da ANPD |
| AF-83 | Em 2020 a Anatel liberou o código 111 para a CAIXA (Auxílio Emergencial). Nenhuma ação sobre o 0800 do seguro-desemprego foi encontrada | FATO (fonte antiga) | S-27b (DCI/CGN) | 2020 | Média | — |
| AF-84 | Advogados e despachantes atuam em contestações e bloqueios B5 | HIPÓTESE | — (nenhuma fonte) | — | Baixa | Busca em tribunais e anúncios |
| AF-85 | No Reclame Aqui, as reclamações recaem sobre o MTE (divergência cadastral, falta de atendimento) e sobre ex-empregadores (erro, retenção de documentos), não nominalmente sobre a URA da CAIXA | FATO (relato) | S-59 | 2025–2026 | Média (experiência) | Busca sistemática |
| AF-86 | A ENCCLA 2025 e a Aliança Nacional de Combate a Fraudes Bancárias Digitais (MJSP) têm produtos sobre fraude bancária digital; a menção ao seguro-desemprego não foi confirmada | FATO (documentos não lidos) | S-65 | 2025 | Baixa | Leitura dos produtos |

---

## 6.8 Lacunas, tensões e decisões em aberto

> **Prioridade 1 da verificação adversária.** As afirmações AF-30 a AF-40 (menu DTMF, N1 e N2, SISDE e SIISO, códigos B1/B5/B6, volumes de out–dez/2025, recontato de 12,11%, FP128 e FP051) vêm de **uma única fonte acadêmica** (S-17), sem confirmação independente.
>
> **Também a verificar:**
> - AF-43: o vínculo da Speedmais com o 0800 726 0207 é **HIPÓTESE**;
> - AF-50: o Decreto 13.135/2026 foi conhecido **pela imprensa**, e seu texto integral não foi lido.

### Lacunas de informação

| # | Lacuna | Onde provavelmente está a resposta |
|---|---|---|
| L-01 | Árvore real do menu (teclas, rótulos, fator de autenticação), com o conflito CPF × NIS (AF-31) | Ligação de teste; normativos FP128 e FP051; pedido via LAI à CAIXA |
| L-02 | Confirmação independente dos volumes, do recontato, de abandono e FCR (AF-32, AF-37) | Relatório integrado da CAIXA; LAI; relatório da Ouvidoria CAIXA |
| L-03 | Contratada atual do 0800 726 0207 e termo de referência com os indicadores (AF-43, AF-45) | licitacoes.caixa.gov.br; PNCP; DOU |
| L-04 | Telecom, plataforma de URA, CRM, gravação e WFM (AF-49) | Editais da CAIXA; extratos no DOU |
| L-05 | Indicadores do IMR (Anexo V) do Contrato 07/2026, e se ele mede atendimento (AF-14) | PDF completo do contrato no MTE; ACT MTE–CAIXA (plano de trabalho não aberto) |
| L-06 | Existência de API ou webservice MTE/Dataprev → CAIXA para consulta em tempo real (AF-41) | Contrato 20/2024 (catálogo de serviços); Conecta gov.br |
| L-07 | Unidade que julga recurso hoje (AF-07) | Regimento interno do DGB; portarias do MTE |
| L-08 | Texto integral do Decreto 13.135/2026: âmbito, acessibilidade, sanções (AF-50) | Planalto, DOU de 13/10/2026 |
| L-09 | Se a URA atende o seguro-defeso desde 11/2025, e qual é o papel residual do INSS (AF-60) | Página da CAIXA; MP 1.323/2025 e lei de conversão |
| L-10 | Operador e horário oficial do 158 (AF-29) | gov.br, página "Buscar orientação trabalhista" (exigiu login) |
| L-11 | Tabela oficial dos códigos B1, B5 e B6 (AF-35, AF-36) | Normativo da CAIXA; LAI |
| L-12 | Inteiro teor dos Acórdãos 135/2024 (valor) e 1621/2026 (citação à CAIXA) | Portal de pesquisa do TCU |
| L-13 | Regras da CAIXA para atendimento telefônico a terceiros ou procuradores (AF-80) | Normativos da CAIXA |
| L-14 | Ações de Senacon, ANPD, Anatel, MPF, DPU ou Procons sobre a URA | Sites dos órgãos; consumidor.gov.br |

### Tensões e conflitos entre atores

- **CAIXA × MTE: quem responde ao cidadão.** Por contrato, a CAIXA atende os bloqueados (5.3.23.5), mas não decide B6 nem B5 (AF-12, AF-35). O resultado é o ping-pong (AF-38).
- **Remuneração × qualidade do atendimento.** A CAIXA ganha por parcela paga, R$ 2,25 (AF-10). Não foi encontrada remuneração nem SLA de atendimento (AF-14). **[INFERÊNCIA]:** o atendimento telefônico é custo sem receita associada.
- **Antifraude × acesso.** Bloqueios automáticos e cautelares (AF-09, AF-18) protegem o FAT, mas geram demanda inexplicável na URA (hipótese em S-17 e AF-22).
- **Autosserviço digital × inclusão.** As notificações são exclusivamente digitais (AF-06), mas 28 mi de pessoas não usam internet (AF-64).
- **Novo SAC × natureza de serviço público.** O Decreto 13.135 exigiria atendimento humano todos os dias das 8h às 20h; o horário atual do 0800 726 0207 tem sábado de 10h às 16h e nenhum atendimento humano no domingo (AF-24, AF-50). A aplicabilidade é incerta (AF-51).
- **Dataprev × MTE: governança contratual.** O TCU apontou falhas, divergência de bases e possibilidade de alteração de dados sem registro (AF-20).
- **CAIXA × empregados e terceirizados.** Greve em 2026 (AF-67); passivo trabalhista da ex-contratada (AF-74).
- **Confiança no canal × spoofing.** O mesmo número oficial é usado por golpistas (AF-58).
- **Fontes oficiais × blogs.** Blogs dizem que o "0800 foi substituído pelo 158" e que "o 0800 serve para pedir" (AF-26).
- **Dados de controle em conflito.** R$ 1 bi × R$ 1,9 bi no Acórdão 135/2024 (AF-20).
- **Seguro-defeso.** MTE desde nov/2025 × legado do INSS (AF-60).

### Decisões de modelagem em aberto

**D-01. Sistemas automatizados (URA, SD Transacional, Análise de Riscos) são atores ou artefatos?**
- (a) **Atores:** tornam visível que a Análise de Riscos (AT-37) produz efeito decisório. O custo é poluir a matriz de poder e interesse.
- (b) **Artefatos:** o mapa fica limpo, mas a responsabilização se perde (quem responde pelo bloqueio por aprendizado de máquina?).
- (c) **Híbrido:** só os sistemas com efeito decisório (AT-36, AT-37) entram como atores.

**D-02. Golpistas e fraudadores (AT-58 a AT-60) entram no mapa?**
- (a) **Sim, como atores adversos:** explicam o desenho antifraude e a desconfiança do usuário.
- (b) **Não, ficam no registro de riscos:** o mapa fica focado em quem presta o serviço, mas some o adversário interno, que é um ator com acesso privilegiado.

**D-03. Qual é a fronteira do serviço: só a URA (etapas 3 a 9) ou toda a jornada do benefício?**
- (a) **Só a URA:** o escopo é controlável pela CAIXA, mas os problemas nascem fora (AT-11, AT-36).
- (b) **Jornada inteira:** o mapa fica completo, mas a CAIXA vira apenas um elo, e o objeto "atendimento pela URA" se dilui.

**D-04. Operador terceirizado e operador próprio da CAIXA são o mesmo ator?**
- (a) **Um só ator "N1":** o mapa fica simples, mas oculta o vínculo contratual e o risco de transição de contrato (AF-42).
- (b) **Dois atores:** permite modelar a terceirização, mas hoje não há evidência de quem é quem (AF-44, **[INFERÊNCIA]**).

**D-05. A CAIXA é um ator ou vários (agente pagador, telesserviços, rede física, SAC e Ouvidoria)?**
- (a) **Um ator:** reforça a imagem de que "a CAIXA paga e atende", mas esconde os conflitos internos.
- (b) **Vários (opção usada aqui: AT-26, AT-27, AT-44, AT-45, AT-46):** mostra que quem recebe a tarifa não é quem opera o canal.

**D-06. O MTE é um ator ou vários (SPT/DGB, SE/DTI, back-office, SRTE, 158, Ouvidoria)?**
- (a) **Um ator:** fica claro quem DECIDE.
- (b) **Vários:** permite enxergar o conflito de nomenclatura sobre quem julga recurso (AF-07) e quem é dono da Análise de Riscos (AF-18).

**D-07. Os dados internos da URA (fonte única S-17) entram como base do mapa ou só como hipótese?**
- (a) **Como base:** dá muito mais detalhe; se a verificação adversária refutar a fonte, o mapa desmorona.
- (b) **Como hipótese:** o mapa fica robusto, mas quase vazio na "caixa-preta" da URA.

**D-08. Os vulneráveis são modelados por condição (idoso, surdo, rural, migrante) ou por barreira (sem internet, sem audição, sem documento)?**
- (a) **Por condição:** fica mais intuitivo, mas há sobreposição (o idoso rural é dois atores).
- (b) **Por barreira:** fica mais preciso para o canal, mas menos reconhecível pelas partes interessadas.

**D-09. As modalidades do seguro (formal, doméstico, resgatado, pescador, bolsa qualificação) são atores distintos?**
- (a) **Sim:** capta jornadas diferentes (pescador com INSS e segunda terça-feira, AF-61), mas a URA não tem dado por modalidade.
- (b) **Não, um único beneficiário com atributos:** o mapa fica simples, mas o resgatado, que tem criticidade alta e volume baixo, desaparece.

**D-10. O regime normativo de referência do atendimento é o SAC/CDC (Decreto 13.135) ou a Lei 13.460 (usuário de serviço público)?**
- (a) **SAC:** traz Senacon e Procons como atores fortes e metas duras (menu de até 5 etapas, 20 s).
- (b) **Lei 13.460:** traz CGU e ouvidorias.
- (c) **Ambos:** é a opção mais fiel à divergência jurisprudencial (AF-51), mas também a mais complexa.

**D-11. O FAT é ator ou recurso?**
- (a) **Ator (como AT-17):** destaca o fluxo de dinheiro e a devolução depois de 67 dias.
- (b) **Recurso administrado pelo CODEFAT e pelo DGF:** evita personificar um fundo.

**D-12. Os órgãos de controle sem ação concreta encontrada (ANPD, Anatel, Senacon, DPU) entram no mapa?**
- (a) **Sim, como potenciais:** o mapa fica completo, mas infla a matriz com poder "latente".
- (b) **Só os que agiram (TCU, CGU, PF, MP):** o mapa fica fiel à evidência, mas pode omitir quem atuará com o novo SAC.

**D-13. A troca de contratada (Speedmais, 20/10/2026) e o prazo de 180 dias do TCU (por volta de dez/2026) entram como eventos no mapa ou ficam fora?**
- (a) **Entram:** o mapa vira dinâmico, mas parte dele é hipótese.
- (b) **Ficam fora:** o mapa é uma foto estática que pode ficar obsoleta em semanas.

**D-14. Intermediários (familiares, contadores, advogados, blogs) entram como atores próprios?**
- (a) **Sim:** explica a descoberta do canal e o acesso por terceiros (AF-64), mas parte deles é hipótese (AT-64).
- (b) **Não:** concentra o mapa nas instituições, mas perde a explicação de por que o cidadão liga para o número errado.

**D-15. Como representar a Dataprev: "só executa" ou "decide de fato"?**
- (a) **Só executa:** é a forma jurídica (AF-04).
- (b) **Executor com poder decisório de fato:** é a leitura do TCU, que fala em falhas de governança e em alteração de dados sem registro (AF-18, AF-20). Muda o quadrante da Dataprev e a cadeia de responsabilização.

---

## 6.9 Fontes consultadas

Tipos: oficial · controle · compras · acadêmica · técnica · imprensa · relato · judicial.

1. **S-01** — Decreto 12.764/2025, estrutura regimental do MTE. Planalto. https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2025/Decreto/D12764.htm — 28/11/2025 — oficial. Ver também o Decreto 11.779/2023: https://planalto.gov.br/ccivil_03/_ato2023-2026/2023/Decreto/D11779.htm
2. **S-02** — Lei 7.998/1990 (texto compilado). Planalto. https://www.planalto.gov.br/ccivil_03/leis/l7998.htm — consulta em 14/11/2026 — oficial
3. **S-03** — Resolução CODEFAT 957/2022 e alterações 1.027/2025 e 1.031/2025. LegisWeb. https://www.legisweb.com.br/legislacao/?id=436595 ; https://www.legisweb.com.br/legislacao/?id=486736 ; https://www.legisweb.com.br/legislacao/?id=488145 — 2022–2025 — oficial (reprodução)
4. **S-04** — Termo de Contrato 07/2026 MTE–CAIXA. MTE. https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/072026completo.pdf — 16/04/2026 — compras. Relacionado, não aberto (S-04b): plano de trabalho do ACT MTE–CAIXA, https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/acordos-de-cooperacao-tecnica/caixa_plano_de_trabalho.pdf
5. **S-05** — Termo de Contrato 20/2024 MTE–Dataprev (TR 40/2024 e ANS). MTE. https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/pdf/202024completo.pdf — 06/09/2024 — compras
6. **S-06** — Termo de Apostilamento do Contrato 11/2021 MTE–CAIXA. MTE. https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/SEI_5967939_Termo_de_Apostilamento.pdf — 2025 (via snippet) — compras
7. **S-07** — Acórdão 1114/2025-Plenário, TC 008.443/2024-6. TCU. https://portal.tcu.gov.br/data/files/F4/F3/05/69/EB4F6910E5B0C269F18818A8/008.443-2024-6-BD%20-%20Auditoria_abono%20salarial_seguro%20desemprego%20_1_ — 21/05/2025 — controle
8. **S-08** — "Tribunal avalia serviço digital de seguro-desemprego para trabalhadores formais" (Acórdão 1621/2026). TCU. https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais — 02/07/2026 — controle
9. **S-09** — "Inconsistências no seguro-desemprego causaram prejuízo à administração pública" (Acórdão 135/2024). TCU. https://portal.tcu.gov.br/imprensa/noticias/inconsistencias-no-seguro-desemprego-causaram-prejuizo-a-administracao-publica — 2024 — controle
10. **S-10** — "Seguro-desemprego: TCU encontra irregularidades em R$ 1,9 bilhão pago". Folha PE. https://www.folhape.com.br/economia/seguro-desemprego-tcu-encontra-irregularidades-em-r-19-bilhao-pago/314709/ — 2024 — imprensa
11. **S-11** — Solicitar o Seguro-Desemprego. gov.br. https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego — 25/09/2026 — oficial
12. **S-12** — Cadastrar recurso relativo ao seguro-desemprego. gov.br. https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego — 25/09/2026 — oficial
13. **S-13** — Telefones da CAIXA. CAIXA. https://www.caixa.gov.br/atendimento/Paginas/default.aspx — acesso em 14/11/2026 — oficial
14. **S-14** — Seguro-Desemprego. CAIXA. https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/Paginas/default.aspx — acesso em 14/11/2026 — oficial
15. **S-15** — Seguro-Desemprego, Perguntas frequentes. CAIXA. https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx — acesso em 14/11/2026 — oficial
16. **S-16** — Atendimento em Libras. CAIXA. https://www.caixa.gov.br/atendimento/libras/Paginas/default.aspx — acesso em 14/11/2026 (snippet) — oficial
17. **S-17** — "Diagnóstico e Redesenho do Serviço de Atendimento do Seguro-Desemprego via URA da Caixa". Projeto final de mestrado, IDP, disciplina Transformação Digital no Governo. https://alexlopespereira.github.io/idp_governodigital/trabalho_final/seguro-desemprego-ura-caixa.pdf — 2026/1 — acadêmica (**fonte única dos dados internos da URA**)
18. **S-18** — "0800 do seguro desemprego: como falar com o INSS". Cidesp (blog). https://cidesp.com.br/conteudo/0800-do-seguro-desemprego-como-falar-com-o-inss — sem data — imprensa (blog)
19. **S-19** — Consulta seguro-desemprego. Jornal Contábil. https://jornalcontabil.com.br/noticia/consulta-seguro-desemprego-saiba-como-fazer/ — data incerta — imprensa (blog)
20. **S-20** — Consulta seguro-desemprego e telefones da CAIXA. meutudo (blog). https://meutudo.com.br/blog/consulta-seguro-desemprego/ ; https://meutudo.com.br/blog/telefone-da-caixa-economica-federal/ — 03/11/2023 — imprensa (blog)
21. **S-21** — Cartão Cidadão. Serasa (blog). https://www.serasa.com.br/blog/cartao-cidadao/ — data incerta — imprensa (blog)
22. **S-22** — "0800 726 0207 é o novo atendimento da Caixa ao cidadão". Infonet. https://infonet.com.br/noticias/economia/0800-726-0207-e-o-novo-atendimento-da-caixa-ao-cidadao/ — 18/10/2012 — imprensa
23. **S-23** — "Caixa cria 0800 para tirar dúvidas sobre benefícios". STIMEPA/Gazeta Online. https://stimepa.org.br/caixa-cria-0800-para-tirar-duvidas-sobre-beneficios-como-pis-e-fgts/ — 02/10/2012 — imprensa
24. **S-24** — "Caixa assina contratos para serviços de atendimento" (Speedmais). Atlas Público (extrato do DOU). https://atlaspublico.com.br/noticias/caixa-assina-contratos-para-servicos-de-atendimento-e-83212 — 28/08/2026 — compras (agregador)
25. **S-25** — Aviso do PE 013/5688-2024. alertalicitacao (DOU). https://alertalicitacao.com.br/!licitacao/DOU-ddfeb6ac986f6066be89 — 01/2024 — compras (agregador)
26. **S-26** — "Caixa fecha contrato de outsourcing de R$ 71 milhões com Indra". IT Forum. https://itforum.com.br/caixa-economica-federal-fecha-contrato-de-outsourcing-de-r-71-milhoes-com-indra/ — 29/12/2014 — imprensa especializada
27. **S-27** — "Call center que atende Caixa adota medidas de segurança". Metrópoles. https://www.metropoles.com/brasil/covid-19-call-center-que-atende-caixa-adota-medidas-de-seguranca — 25/03/2020 — imprensa. Ver também (S-27b), sobre o 111: https://www.dci.com.br/economia/telefone-do-auxilio-emergencial/127973/
28. **S-28** — Licitação 54522, detalhamento. Senado Federal. https://www6g.senado.leg.br/transparencia/licitacoes-e-contratos/licitacoes/54522/detalhamento/56465 — data incerta — compras (snippet)
29. **S-29** — "Caixa Econômica Federal: dados retroalimentando processos". Consumidor Moderno. https://consumidormoderno.com.br/revista/caixa-economica-federal-dados-retroalimentando-processos/ — 24/04/2024 (atualizado em 20/02/2025) — imprensa especializada
30. **S-30** — CAIXA, Genesys e IA para gerentes. Consumidor Moderno. https://consumidormoderno.com.br/caixa-genesys-ia-orquestracao-gerente-cliente/ — 28/09/2026 — imprensa especializada
31. **S-31** — Entrevista sobre IA na CAIXA. Correio Braziliense. https://edicao.correiobraziliense.com.br/correiobraziliense/2026/01/12/171068/pdf/A07-ECO-1201-DIG.pdf — 12/01/2026 — imprensa (snippet)
32. **S-32** — Decreto 11.034/2022 (SAC), com anotação de revogação. Planalto. https://www.planalto.gov.br/ccivil_03/_Ato2019-2022/2022/Decreto/D11034.htm — consulta em 14/11/2026 — oficial
33. **S-33** — Decreto 13.135/2026. Atlas Público (DOU). https://atlaspublico.com.br/regulacao/dou/decreto-n-13-135-de-9-de-outubro-de-2026-843116 — 13/10/2026 — oficial (agregador). Ver também Mattos Filho: https://www.mattosfilho.com.br/unico/novo-decreto-sac/
34. **S-34** — "Novas regras do SAC entram em vigor com exigência de atendimento humano". Brasil de Fato. https://www.brasildefato.com.br/2026/11/02/novas-regras-do-sac-entram-em-vigor-com-exigencia-de-atendimento-humano/ — 02/11/2026 — imprensa
35. **S-35** — Decreto de atendimento. Teletime. https://teletime.com.br/13/10/2026/decreto-atendimento/ — 13/10/2026 — imprensa especializada
36. **S-36** — "Novo decreto do SAC: automação admitida e atendimento humano". Migalhas. https://www.migalhas.com.br/depeso/466876/novo-decreto-do-sac-automacao-admitida-e-atendimento-humano — 2026 — imprensa especializada
37. **S-37** — Lei 13.460/2017. Planalto. https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2017/lei/l13460.htm — consulta em 14/11/2026 — oficial. (S-37b) LGPD: https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm
38. **S-38** — Res. CMN 4.860/2020 e 5.182/2024. Compliasset / LegisWeb. https://www.compliasset.com/?p=10689 ; https://www.legisweb.com.br/legislacao/?id=467879 — 2020–2024 — oficial (reprodução)
39. **S-39** — Res. CMN 4.949/2021. Legismap. https://legismap.com.br/leis-e-normas/resolucao-cmn-n-4-949-de-30-09-2021 — 30/09/2021 — oficial (reprodução)
40. **S-40** — Acórdão sobre CDC e agente operador; casos FGTS e PIS. TRF3 e Sedep. https://web.trf3.jus.br/acordaos/Acordao/BuscarDocumentoPje/362846590 ; https://www.sedep.com.br/?p=123260 ; https://www.sedep.com.br/?p=72947 — datas não extraídas — judicial
41. **S-41** — "União deve indenizar vítima de fraude no saque de seguro-desemprego". TRF3. https://web.trf3.jus.br/noticias/Noticiar/ExibirNoticia/422970-uniao-deve-indenizar-vitima-de-fraude-no-saque-de — data incerta — judicial
42. **S-42** — Relatórios semestrais da Ouvidoria do MTE (2025). MTE. https://www.gov.br/trabalho-e-emprego/pt-br/canais_atendimento/ouvidoria/relatorios/relatorio-semestral_atualizado.pdf — 2025 — oficial
43. **S-43** — Ranking de bancos com mais reclamações, 2º trimestre de 2025. Passageiro de Primeira. https://passageirodeprimeira.com/ranking-bancos-mais-reclamacoes-2o-trimestre-2025/ — 2025 — imprensa (agregador)
44. **S-44** — ACP do Auxílio Emergencial (JFSE). ENFAM. https://www.enfam.jus.br/wp-content/uploads/backup_covid/2020/06/Previd.-e-outros-A%c3%a7%c3%a3o-Civil-P%c3%bablica.-Corre%c3%a7%c3%a3o-crit%c3%a9rios-de-concess%c3%a3o-e-modos-de-solicita%c3%a7%c3%a3o-do-aux%c3%adlio-emergencial.-Deferimento-parcial.-JFSE.pdf — 2020 — judicial
45. **S-45** — Operação Farra Brasil 14. Portal Tela, Jovem Pan e Correio 24 Horas. https://www.portaltela.com/noticias/politica/2025/04/22/policia-federal-desmantela-esquema-de-fraude-bilionaria-envolvendo-fgts-e-caixa-economica-federal/ ; https://jovempan.com.br/brasil/pf-desarticula-organizacao-que-cometia-fraudes-via-aplicativo-da-caixa/ — 22/04/2025 — imprensa
46. **S-46** — Operação Labor Fictus. SBT News. https://sbtnews.sbt.com.br/noticia/brasil/operacao-da-pf-mira-fraude-milionaria-no-seguro-desemprego-em-sao-paulo-e-parana — 06/05/2026 — imprensa
47. **S-47** — Operações Seguro Fake, Sala Azul e RedeX. DOL e Correio Braziliense. https://dol.com.br/noticias/brasil/noticia-407767-operacao-investiga-fraudes-no-seguro-desemprego.html ; https://blogs.correiobraziliense.com.br/servidor/seguro-desemprego-fraudes-em-dois-estados/amp/ — datas incertas — imprensa
48. **S-48** — Golpe de falsa central / "SIP Caixa Tem". Diário do Comércio, Canaltech e Diário do Pará. https://diariodocomercio.com.br/mix/novo-golpe-usa-numero-oficial-do-caixa-tem-para-invadir-contas-e-roubar-dinheiro-dos-usuarios/ ; https://canaltech.com.br/seguranca/golpistas-enganam-usuarios-do-caixa-tem-com-ligacoes-falsas-de-bloqueio-da-conta/ — datas não verificadas — imprensa
49. **S-49** — "Golpe do seguro-desemprego se espalha". Monitor do Mercado. https://monitordomercado.com.br/noticias/265595-golpe-do-seguro-desemprego-se-espalha-e-preocupa-beneficiarios-no-brasil/ — 2025–2026 — imprensa
50. **S-50** — Seguro-defeso no MTE: COAD, Canal Rural e LegisWeb. https://coad.com.br/home/noticias-detalhe/136213/seguro-defeso-tera-prazos-ampliados-para-requerimento-ate-junho-de-2026 ; https://www.canalrural.com.br/politica/seguro-defeso-retroativo-comeca-a-ser-pago-a-pescadores-artesanais/ ; https://www.legisweb.com.br/noticia/?id=33575 — 2025–2026 — imprensa
51. **S-51** — Boletins de seguro-desemprego (base BGSD/MTE). IJSN-ES. https://ijsn.es.gov.br/Media/IJSN/PublicacoesAnexos/boletins/Seguro_desemprego/Seguro%20Desemprego%20-%20Setembro%20de%202025.pdf — 2025 — técnica
52. **S-52** — "Governo resgata 2.772 trabalhadores em 2025". Agência Gov. https://agenciagov.ebc.com.br/noticias/202601/governo-do-brasil-resgata-2-772-trabalhadores-em-acoes-de-combate-ao-trabalho-analogo-a-escravidao-em-2025 — jan/2026 — oficial
53. **S-53** — Seguro-desemprego do trabalhador resgatado com até 6 parcelas. Contábeis. https://www.contabeis.com.br/noticias/79185/seguro-desemprego-de-trabalhador-resgatado-passa-a-ter-ate-6-parcelas/ — 2026 — imprensa
54. **S-54** — TIC Domicílios 2025, Resumo Executivo. Cetic.br. https://www.cetic.br/media/docs/publicacoes/2/pt-br/20260511173151/tic_domicilios_2025_resumoexecutivo%20pt.pdf — dez/2025 — técnica
55. **S-55** — TIC Domicílios: desigualdade de acesso. Convergência Digital e DPL News. https://convergenciadigital.com.br/mercado/tic-domicilios-desigualdade-no-acesso-a-internet-cai-mas-lacunas-entre-as-classes-e-gritante/ ; https://dplnews.com/metade-dos-brasileiros-conectados-ja-usa-ia/ — dez/2025 — imprensa
56. **S-56** — Perguntas frequentes sobre trabalho e renda. ACNUR. https://help.unhcr.org/brazil/trabalho-e-renda/perguntas-frequentes-sobre-trabalho-e-renda/ — sem data — oficial (organismo internacional)
57. **S-57** — Lei 13.467/2017. Planalto. https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2017/lei/l13467.htm — 2017 — oficial
58. **S-58** — Greve na CAIXA. O Povo e SBT News. https://www.opovo.com.br/noticias/economia/2026/09/15/funcionarios-da-caixa-estao-em-greve-saiba-como-ser-atendido.html ; https://sbtnews.sbt.com.br/noticia/brasil/greve-na-caixa-chega-ao-14-dia-saiba-os-proximos-passos — 09/2026 — imprensa
59. **S-59** — Reclamações sobre o MTE e ex-empregadores. Reclame Aqui. https://www.reclameaqui.com.br/ministerio-do-trabalho-e-emprego/divergencia-cadastro-emprega-brasil_108227746/ ; https://www.reclameaqui.com.br/santa-joana-hospital-e-maternidade/ex-funcionaria-relata-descaso-e-negligencia-do-rh-por-erro-no-seguro-desemprego_DmdK6mdPca2Rj4as/ — 2025–2026 — relato
60. **S-60** — Processos da BS Tecnologia e Serviços. Escavador. https://www.escavador.com/nomes/bs-tecnologia-e-servicos-ltda-2cacfc596a — 2026 — relato (agregador judicial)
61. **S-61** — Response da Speedmais. Business & Human Rights Resource Centre. https://media.business-humanrights.org/media/documents/files/documents/Speedmais_response.pdf — 06/2020 — relato (empresa)
62. **S-62** — "Seguro-desemprego: tire dúvidas sobre como pedir". Agência Brasil. https://agenciabrasil.ebc.com.br/economia/noticia/2020-11/agencia-brasil-explica-como-pedir-o-seguro-desemprego — 16/11/2020 — imprensa
63. **S-63** — "CGU diz que R$ 149 milhões em seguro-desemprego podem ter sido pagos de forma irregular". EuQueroInvestir. https://euqueroinvestir.com/educacao-financeira/cgu-diz-que-r-149-milhoes-em-seguro-desemprego-podem-ter-sido-pagos-de-forma-irregular — ~2019 — imprensa
64. **S-64** — Alerta de golpe. eSocial (gov.br). https://www.gov.br/esocial/pt-br/noticias/alerta-de-golpe — 06/06/2025 — oficial
65. **S-65** — ENCCLA 2025, Ação 1, Produto 1. MJSP. https://www.gov.br/mj/pt-br/assuntos/sua-protecao/lavagem-de-dinheiro/enccla/acoes-enccla/arquivos-enccla-2025/e2025a01-acao-1-enccla-2025-produto-1.pdf — 2025 — oficial (não lido)

---

### Checklist da seção 7

- [x] Cada ator tem ao menos uma evidência ou está marcado como HIPÓTESE (AT-08, AT-33, AT-63 e AT-64 dependem de inferência ou hipótese, e isso está sinalizado).
- [x] A fronteira entre gestor (AT-14, AT-16), processador (AT-23) e agente pagador (AT-26) está explícita em 6.1, 6.3 e 6.5.
- [x] Os atores invisíveis estão cobertos: sistemas (AT-28, AT-34 a AT-43), fornecedores e terceirizadas (AT-32, AT-33, AT-57), controle (AT-48 a AT-55), adversos (AT-58 a AT-60).
- [x] Os vulneráveis aparecem como atores distintos (AT-06 a AT-09, AT-63).
- [x] Nenhum nome de empresa, contrato, telefone ou sistema foi inventado. Os itens não encontrados estão marcados como tal.
- [x] O registro de afirmações está numerado (AF-01 a AF-86; AF-78 reservado).
- [x] A seção 6.8 tem 15 decisões de modelagem.
- [x] Nenhuma solução ou redesenho foi proposto. A proposta da fonte acadêmica é citada só como contexto, e nem isso consta do mapa.