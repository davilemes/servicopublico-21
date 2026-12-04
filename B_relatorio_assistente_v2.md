# v2 — Quem decide, executa e informa na URA do Seguro-Desemprego CAIXA

**Mapa de atores do Atendimento ao Seguro-Desemprego pela URA da CAIXA (0800 726 0207), versão 2, revisada falha por falha contra a auditoria B_auditoria.md (14/11/2026)**
Data da síntese: 16/11/2026. Base: os cinco cadernos de notas da v1 (14/11/2026) e quatro cadernos de verificação em fonte primária da v2 (16/11/2026): jurídico-normativo; contratos, fluxos e fonte única; controle, fraude e qualidade de fontes; modalidades, canais e acessibilidade. Onde v1 e v2 divergem, prevalece a v2. Este documento é autossuficiente: não é preciso ler a v1.

Na v2, a fronteira de decisão continua a mesma, mas agora tem base literal, e ficou mais estreita do que a v1 afirmava. O **CODEFAT** é o titular normativo: a Lei 7.998, art. 19, diz que "Compete ao Codefat gerir o FAT e deliberar". O **Departamento de Gestão de Benefícios (DGB/SPT/MTE)** "coordena" a habilitação, a concessão e o pagamento (Decreto 12.764/2025, art. 25, II). Os requisitos são "aferidos de forma automática pelo sistema seguro-desemprego" (Res. CODEFAT 957/2022, art. 4º, § 1º), operado pela **Dataprev** com base apenas em contrato. A **CAIXA** é o agente pagador designado pela Res. 957 (art. 64, § 1º), e não por exclusividade legal. Seu único poder próprio sobre o benefício é o bloqueio cautelar previsto em contrato, que o MTE pode reverter. Quem julga hoje o recurso é **PENDENTE**: a norma atribui o julgamento a uma unidade que não existe mais. A v2 também corrige erros que a auditoria não apontou e que mudam o mapa. O mais importante: até 05/04/2026 o MTE pagava à CAIXA um item próprio, **"Atendimento Canal de Telesserviços – URA"** (R$ 0,71 por atendimento, 48,97 milhões projetados em 60 meses), e esse item **desapareceu** no Contrato 07/2026, que remunera só a parcela paga. Os outros erros corrigidos: o "R$ 2 bi" da Operação Farra Brasil é o ressarcimento total da CAIXA desde 2020, não o valor do esquema; o Acórdão 1114/2025 determina acesso ao DataLake em **10 dias**, e não plano em 30; o abandono **é registrado pelo ACD**, só não foi extraído para o estudo. A caixa-preta da URA (menu, autenticação, códigos de bloqueio, volumes) continua dependendo de **uma única fonte acadêmica, S-17**. Na v2 ela aparece sempre como "segundo S-17", nunca como fato do canal. Das 32 falhas da auditoria, **30 foram corrigidas e 2 defendidas com texto normativo literal (falhas 6 e 7)**. Seis das corrigidas mantêm partes em aberto (falhas 1, 4, 8, 20, 25 e 30), e cada uma está identificada na tabela. Três verificações dependem de acesso humano ou de pedido via LAI: o inteiro teor dos Acórdãos TCU 1621/2026 e 135/2024 (bloqueados por firewall), os anexos e o ETP do Contrato 07/2026 e o texto oficial da Res. 957 no DOU.

**Convenções da v2**

- **Rótulos de afirmação:**
  - **[FATO]**: fonte primária lida diretamente: norma no Planalto/BCB, contrato ou extrato oficial, acórdão ou notícia oficial do órgão, página oficial aberta.
  - **[FATO-R]**: norma lida **só em reprodução não oficial** (LegisWeb, Normas Legais). Caso típico: a Res. CODEFAT 957/2022, cujo texto no DOU não foi aberto.
  - **[FATO-SN]**: conteúdo de página oficial conhecido **só por snippet de busca**, porque a página não abriu (por exemplo, caixa.gov.br em loop de redirecionamento em 16/11/2026).
  - **[RELATO-FONTE]**: o que uma fonte não primária afirma (S-17, imprensa, blog, agregador). Registra o que a fonte diz, não o fato institucional.
  - **[INFERÊNCIA]**: dedução, com o raciocínio explicado.
  - **[HIPÓTESE]**: plausível, mas a validar.
  - **[INTERPRETAÇÃO]**: tese analítica dos pesquisadores, limitada ao corpus indicado.
  - **[AUSÊNCIA]**: "não encontrado", sempre com termos, bases e data da busca. Não prova inexistência.
- **Papéis:**
  - **DECIDE**: titular da norma ou da competência, ou quem pratica o ato que define o direito.
  - **EXECUTA**: opera, processa, paga ou pratica atos materiais.
  - **INFORMA**: presta informação ou atendimento sem poder sobre o direito.
  - Quando a fonte não permite separar, isso é dito.
- **Notação:** AT-xx = ator (6.2); AF-xx = afirmação (6.7); S-xx = fonte (6.9); L-xx = lacuna; D-xx = decisão de modelagem.
- **Escopo:** **salvo indicação, as seções sobre a jornada da URA (6.3 a 6.5) valem para o trabalhador formal.** Para as outras modalidades, ver a matriz modalidade × canal em 6.2.
- **Fonte única S-17:** é sempre citada como "segundo S-17 (painel corporativo URA, 01/10–29/12/2025, extraído em 21/04/2026; sem confirmação independente)". S-17 é um trabalho acadêmico de disciplina de mestrado do IDP. Não é publicação oficial, e seu dataset não foi publicado.

---

## Resposta à auditoria

Disposições: **(a) CORRIGIDA**, com texto novo; **(b) DEFENDIDA**, com contra-argumento e evidência; **(c) PENDENTE/EM ABERTO**, com o que falta e onde estaria. Nos casos mistos vale a disposição dominante, e as partes de outra natureza vêm indicadas na própria linha.

| Nº | Falha (curta) | Disposição | O que mudou / argumento | Evidência (fonte primária, citação curta) | Onde no v2 |
|---|---|---|---|---|---|
| 1 | Decreto 13.135/2026 tratado como se alcançasse automaticamente a URA | **(a)**, com aplicabilidade **(c)** | O texto integral foi lido no Planalto. O decreto regula o SAC "nas relações de consumo" e delimita os fornecedores alcançados no art. 1º, par. único: incisos I e II. Não menciona "serviço público" nem "benefício". Saber se a consulta ou o pagamento do benefício é relação de consumo continua **PENDENTE**. Senacon e Procons viraram fiscalizadores **potenciais**. Nenhuma conformidade ou desconformidade é afirmada. O regime misto por demanda é apresentado como [INTERPRETAÇÃO]. Parâmetros corrigidos: 80% em até 20 s **e o restante em até 300 s**; humano das 8h às 20h, sete dias por semana; retorno em até 300 s só em interrupção acidental | Planalto, art. 1º: "nas relações de consumo"; art. 15, I: "até vinte segundos para, no mínimo, 80%" / "até trezentos segundos para as demais"; art. 14, § 3º: "retornar a chamada no prazo de até trezentos segundos" ([Planalto](https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2026/Decreto/D13135.htm)) | 6.1; AT-51; AF-50, AF-51, AF-101; 6.8 (L-08, tensão T-05, D-10) |
| 2 | "Menu de no máximo 5 etapas" | **(a)** | O texto passa a citar "cinco **níveis de atendimento** para finalizar a demanda" (art. 16). O primeiro nível informa a opção humana e o retorno (§ 1º); todos os níveis oferecem atendimento humano e cancelamento (§ 2º; art. 15). A conformidade da URA **não foi verificada**: falta a árvore real do menu | Art. 16: "não poderão utilizar mais de cinco níveis de atendimento para finalizar a demanda do consumidor" ([Planalto](https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2026/Decreto/D13135.htm)) | AF-50; ficha AT-28; L-01 |
| 3 | Achados do Acórdão 1621/2026 atribuídos à CAIXA/URA | **(a)** | O objeto do acórdão é o **serviço digital do formal** (Emprega Brasil, CTPS Digital, Empregador Web, sistemas do Sine). A base de conhecimento ausente é a dos atendentes dos canais do MTE, "incluindo os da rede Sine". A notícia oficial **não cita a CAIXA, o 0800 nem o 158**. Na etapa 8 da jornada, a extrapolação à CAIXA foi retirada. A menção ao 158 no inteiro teor, que a auditoria afirma, ficou **não verificada**: o firewall do TCU bloqueou o acesso | Notícia TCU 02/07/2026: "ausência de uma base de conhecimento única e atualizada que possa orientar os atendentes, incluindo os da rede Sine" ([TCU](https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais)) | AF-22; 6.4 etapa 8; ficha AT-48; L-12 |
| 4 | "Decide" e "competência" misturam norma, ato, processamento e bloqueio | **(a)**, com partes **(c)** | O par DECIDE/EXECUTA foi substituído por cinco camadas. (1) Titularidade normativa: CODEFAT (Lei 7.998, art. 19). (2) Coordenação de habilitação, concessão e pagamento: DGB/SPT (Decreto 12.764, art. 25, II). (3) Aferição automatizada pelo "sistema seguro-desemprego" (Res. 957, art. 4º, § 1º), operado pela Dataprev por contrato. A Lei 6.125/1974 dá à Dataprev só finalidade genérica. (4) Julgamento do recurso: unidade **PENDENTE** (AT-69). (5) Bloqueio cautelar da CAIXA: prerrogativa contratual que **não** decide o direito. A "decisão de fato algorítmica" ganhou base normativa (aferição automática), mas o ato continua imputado ao MTE. Ficam pendentes: a portaria de delegação, quem pratica a cautelar do art. 23, § 4º, e o fluxo de autorização dos bloqueios da Análise de Riscos | Decreto 12.764, art. 25, II: "coordenar as ações relacionadas à habilitação, à concessão e ao pagamento" ([Planalto](https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2025/Decreto/D12764.htm)); Lei 6.125, art. 2º: "processamento de dados através de computação eletrônica" ([Planalto](https://www.planalto.gov.br/ccivil_03/leis/l6125.htm)) | 6.1; 6.3 (AT-14, AT-16, AT-23, AT-26, AT-36/37); AT-69; AF-01, AF-04, AF-06, AF-09, AF-18; D-15 |
| 5 | "Agente pagador único" não decorre da lei | **(a)** (o núcleo é defensável) | Texto novo: a CAIXA é o agente pagador **designado pela Res. 957, art. 64, § 1º, e pelo Contrato 07/2026**. A lei atribui o pagamento aos "Bancos Oficiais Federais", no plural. A redação da MP 905/2019 foi revogada pela MP 955/2020. "Único" vale só para o arranjo vigente. O crédito pode cair em conta de **outro banco** indicada pelo trabalhador (novo AT-76) | Lei 7.998, art. 15: "Compete aos Bancos Oficiais Federais o pagamento" ([Planalto](https://www.planalto.gov.br/ccivil_03/leis/l7998.htm)); Res. 957, art. 64, § 1º: "A Caixa Econômica Federal é o agente pagador das modalidades" ([LegisWeb, reprodução não oficial](https://www.legisweb.com.br/legislacao/?id=436595)) | 6.1; AT-26; AF-03, AF-08 |
| 6 | "O recurso não analisa fatos não registrados nas bases" seria categórico demais | **(b) DEFENDIDA** | O dispositivo existe, ao contrário do que diz a auditoria. O art. 27, § 6º, da Res. 957 afasta a análise do mérito quando o provimento exige "o reconhecimento de situações de fato não registradas nas bases de dados consultadas". A v2 completa a regra: o § 5º restringe as razões aos óbices indicados; o art. 4º, § 2º, assegura revisão por recurso quando há inconsistência de dados; o art. 28, § 1º, exige que o indeferimento indique providências e documentos. O recurso, portanto, **corrige registro**, mas **não reconhece fato fora das bases**. O "31,6% deferidos", que a auditoria atribui ao TCU, **não foi encontrado** na notícia oficial (busca de 16/11/2026) e não é usado. A Res. 957 só foi lida em reprodução não oficial | Res. 957, art. 27, § 6º: "Não será analisado o mérito dos recursos que demandem [...] o reconhecimento de situações de fato não registradas nas bases de dados consultadas para a concessão do benefício" ([Normas Legais, reprodução não oficial](https://www.normaslegais.com.br/legislacao/resolucao-codefat-957-2022.htm)) | AF-06; AF-07; 6.4 etapa 10 |
| 7 | "Meta de 30 dias" no art. 19, XIV, não seria rastreável | **(b) DEFENDIDA**, com o sentido ajustado | A remissão está correta. O inciso existe e é **competência do CODEFAT** para fixar prazos de "processamento e envio ao trabalhador da requisição", com **objetivo** de 30 dias. A v2 troca "meta" por "objetivo" e esclarece que o prazo não se refere a pagamento nem à concessão. Ressalva: a página do Planalto tem dois incisos "XIV", e o trecho entre as citações não foi conferido | Lei 7.998, art. 19, XIV: "fixar prazos para processamento e envio ao trabalhador da requisição do benefício do seguro-desemprego" [...] "estabelecendo-se como objetivo o prazo de 30 (trinta) dias" ([Planalto](https://www.planalto.gov.br/ccivil_03/leis/l7998.htm)) | AF-03 |
| 8 | Papel do INSS no defeso e omissão de MPA/RGP | **(a)**, com parte **(c)** | O critério é o **período do defeso**, não a data do pedido. O INSS é competente por lei para defesos **até 31/10/2025** (Lei 15.399/2026, art. 2º). O MTE é competente para defesos a partir de 1º/11/2025 (Lei 10.779, art. 2º, na redação da Lei 15.265/2025). O snippet sem URL foi retirado. A lei de conversão foi lida. Atores incluídos como **dependências, não decisores**: MPA (AT-71), RGP (AT-72), entidades de pesca habilitadas (AT-73), Fundacentro (AT-74) e MDS/CadÚnico (AT-75). Fica pendente onde tramita o recurso do legado | Lei 15.399/2026, art. 2º: "Compete ao Instituto Nacional do Seguro Social (INSS) receber e processar os requerimentos, habilitar os beneficiários" ([Planalto](https://planalto.gov.br/ccivil_03/_ato2023-2026/2026/lei/L15399.htm)); Lei 10.779, art. 2º: "Compete ao Ministério do Trabalho e Emprego (MTE) receber e processar" ([Planalto](https://www.planalto.gov.br/ccivil_03/leis/2003/l10.779.htm)) | AT-04, AT-22, AT-71 a AT-75; AF-60, AF-96, AF-97; matriz 6.2 |
| 9 | Mistura de modalidades sem limites de aplicabilidade | **(a)** | Foram acrescentadas a coluna "Escopo/modalidade" no inventário e a **matriz modalidade × canal**, com as células "não verificado". A jornada 6.4 passa a valer para o **formal**. O pescador deixa de figurar como ator ativo da URA, porque nenhuma fonte oficial liga o 0800 726 0207 ao defeso | gov.br "Cadastrar recurso": serviço para as modalidades "Formal ou trabalhador Doméstico" ([gov.br](https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego)); a página do pescador no MTE não cita a CAIXA nem o 158 ([MTE](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/acoes-e-programas/programas-projetos-acoes-obras-e-atividades/seguro-desemprego-do-pescador-artesanal)) | Convenções; 6.2 (coluna e matriz); 6.4 |
| 10 | O 158 aparecia como canal de requerimento e recurso | **(a)** | O 158 passa a ser descrito como canal de **orientação** ("dúvidas, reclamações ou sugestões") e de **agendamento do presencial**. Nenhuma fonte oficial diz que ele protocola requerimento ou recurso. Foi retirado dos canais de requerimento de AT-01 | gov.br: "O agendamento do atendimento presencial deverá ser feito pela central 158" ([gov.br](https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego)) | AT-01, AT-21; AF-29; 6.4 etapa 1b |
| 11 | Fluxo em lote apresentado como se excluísse integração em tempo real | **(a)** | Texto novo: nos **instrumentos contratuais examinados**, o fluxo MTE/Dataprev → CAIXA é só por arquivo. Os contratos não trazem os termos "API", "webservice" ou "tempo real". Mas o Contrato 20/2024 tem um serviço genérico de API (DaaS) sem consumidor identificado, e S-17 afirma que a CAIXA consome APIs no canal URA. A ausência de integração em tempo real é **não documentada**, e não demonstrada | C07, 5.3.6.2: "semanalmente, arquivo com lotes"; D20, 7.1: DaaS "via tecnologia de Web Services" ([C07](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/072026completo.pdf); [D20](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/pdf/202024completo.pdf)) | 6.1; AF-11, AF-41, AF-100; 6.5; L-06 |
| 12 | Prazos de 60 e 67 dias não conciliados | **(a)** | Os prazos aparecem como **dispositivos distintos com marcos distintos**, sem encadeamento. Res. 957: 67 dias contados da **disponibilização para saque** (art. 21; art. 65, § 1º), saldo restituído ao FAT até o fim do 1º decêndio. C07: lote fechado em até 60 dias **"após o vencimento das parcelas"**, recursos devolvidos até o dia 10 do mês seguinte. A relação entre os marcos **não está explicitada** nas fontes. A devolução por divergência de CPF é outro evento | Res. 957, art. 65, § 1º: "no prazo máximo de sessenta e sete dias após a data de sua disponibilização para saque"; C07, 5.3.17.1: "até 60 (sessenta) dias após o vencimento das parcelas" | AF-08, AF-91; 6.5 (fluxo de dinheiro) |
| 13 | Incentivo de remuneração inferido sem demonstrativo | **(a)** | Achado novo e material: o **Contrato 11/2021 remunerava o item 6, "Atendimento Canal de Telesserviços – URA"** (R$ 0,68, depois R$ 0,71 a partir de 16/12/2025; 48.974.350 atendimentos projetados em 60 meses), até 05/04/2026. O C07 tem **item único** por parcela. A Selic das contas suprimento é **receita do FAT**; a CAIXA só recebe Selic sobre saldo negativo. A frase "atendimento é custo sem receita" virou **pergunta a apurar**, cuja resposta estaria no ETP 2/2026 | AP7: "6 Atendimento Canal Telesserviços - URA de R$ 0,68 \| 48.974.350" ([AP7](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/SEI_5967939_Termo_de_Apostilamento.pdf)); Res. 957, art. 64, § 2º: "constituindo-se receita do FAT" | AF-89, AF-90; AT-26, AT-27; 6.8 (T-02, L-05) |
| 14 | Cadeia "SAC → Ouvidoria → BACEN" apresentada como obrigatória | **(a)** | Os canais são **paralelos, não sequenciais**. A Ouvidoria CAIXA é a última instância **interna** e pode, excepcionalmente, receber demanda que não passou pelos canais primários. O registro no BC alimenta a supervisão, não decide o caso e não exige passagem prévia pelo SAC. Para o direito ao benefício, a via é o recurso ao MTE | Res. CMN 4.860, art. 3º, I: "atender em última instância as demandas" ([BCB](https://www.bcb.gov.br/api/conteudo/app/normativos/exibenormativo?p1=Resolu%C3%A7%C3%A3o%20CMN&p2=4860)); gov.br/BC: "O Banco Central não interfere no seu caso individual" ([gov.br](https://www.gov.br/pt-br/servicos/registrar-reclamacao-contra-instituicao-supervisionada-pelo-banco-central)) | AF-53, AF-95; 6.5 (reclamação); diagrama |
| 15 | Lei 13.460 aplicada à CAIXA sem resolver a natureza da demanda | **(a)**, com parte **(b)** | **Defendido:** o Decreto 9.492/2018, art. 2º, II, inclui expressamente as empresas públicas que exploram atividade econômica. O art. 16 da lei fala em "decisão administrativa final" em 30 dias. **Corrigido:** a lei protege o "usuário" de "serviço público" e não afasta normas setoriais nem o CDC (art. 1º, § 2º). O regime aplicável depende de **cada demanda** (benefício × conta ou cartão) [INTERPRETAÇÃO] | Decreto 9.492, art. 2º, II: "às empresas públicas e às sociedades de economia mista, incluídas aquelas que explorem atividade econômica" ([Planalto](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/decreto/D9492.htm)); Lei 13.460, art. 1º, § 2º, II ([Planalto](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2017/lei/l13460.htm)) | AF-52; AT-46, AT-47; D-10 |
| 16 | "Libras só por vídeo" e "exclusão por desenho" extrapolam a evidência | **(a)** | A CAIXA divulga uma **central para pessoas com deficiência auditiva e de fala, 0800 726 2492, 24h** [FATO-SN] (novo AT-77). A modalidade técnica (TTY ou outra) e a cobertura do seguro-desemprego **não foram verificadas**. A "exclusão por desenho" virou **[HIPÓTESE]**. Pessoa surda usuária de Libras, pessoa com deficiência auditiva e pessoa com deficiência de fala passam a aparecer como situações distintas | Snippet da página oficial: "Central de Atendimento a Clientes portadores de deficiência auditiva e de fala (0800 726 2492) disponível 24 horas por dia, sete dias por semana" ([CAIXA](https://www.caixa.gov.br/acessibilidade/Paginas/default.aspx)); o número também consta de contrato publicado pelo Senado ([Senado](https://www6g.senado.gov.br/transparencia/licitacoes-e-contratos/contratos/download/100004417201931)) | AT-07, AT-77; AF-27; ficha AT-07 |
| 17 | Dados nacionais de conectividade usados como prova de uso da URA | **(a)** | Os números passam a ser **contexto populacional**, e não evidência de ator. Correções: "65% só pelo celular" vale entre usuários de internet e não indica falta de acesso; "~40% sem dados" é, no original, **39% "viram seu pacote de dados esgotar"**; o "77% rural" **não foi encontrado** (o único 77% do resumo é o dos domicílios DE que pagam até R$ 100). Não há cruzamento com beneficiários | Cetic.br: "39% dos usuários viram seu pacote de dados esgotar"; "65% a acessaram exclusivamente por esse dispositivo" ([Cetic.br](https://www.cetic.br/media/docs/publicacoes/2/pt-br/20260511173151/tic_domicilios_2025_resumoexecutivo%20pt.pdf)) | AF-64; AT-06, AT-09, AT-82 |
| 18 | Unidades incompatíveis (chamadas, CPFs, requerimentos) | **(a)** | Texto novo: "segundo S-17, 670.685 **chamadas** (painel 01/10–29/12/2025); 81.244 chamadas repetidas pelo mesmo CPF no mesmo dia (contagem declarada); 12,11% é a taxa derivada (81.244/670.685)". Não há contagem de CPFs distintos. Em S-17, a Tabela 3 rotula o 81.244 como "ping-pong", o que confunde recontato com encaminhamento. O "250 mil/dia" aparece como afirmação de S-17 sem fonte e sem escopo. Chamadas **não são comparáveis** a requerimentos nem à projeção contratual de 48,97 milhões | S-17, seção 2.3: "taxa de recontato de 12,11%, correspondente a aproximadamente 81.244 chamadas repetidas"; seção 1.1: "dimensionado para suportar até 250 mil chamadas diárias" ([S-17](https://alexlopespereira.github.io/idp_governodigital/trabalho_final/seguro-desemprego-ura-caixa.pdf)) | AF-32, AF-99; 6.4 etapa 9 |
| 19 | A confiança não corresponde ao desenho da evidência | **(a)** | Foram criados um método explícito (hierarquia de fontes e regras de rebaixamento) e **três colunas de confiança** no inventário: existência, papel e relação. As notas foram recalibradas. AT-23 e AT-44 tiveram o papel rebaixado onde dependia de inferência. AF-50 subiu, porque o texto passou a ser lido; AF-56 e AF-57 foram reclassificadas | Método nesta seção (abaixo) | Método; 6.2; 6.7 |
| 20 | Afirmações sem fonte ou com fonte inauditável | **(a)**, com partes **(c)** | Mudanças: AF-84 virou HIPÓTESE "sem fonte"; o snippet sem URL de AF-60 foi **retirado**; todo "não encontrado" passou a trazer termos, bases e data; AF-14 foi corrigida ("Anexo V **não publicado**", e não ilegível); AF-65 virou [FATO-SN] (a página do doméstico deu 404); AF-69 ficou com data pendente; AF-73 ficou como persona. O checklist final **não** declara mais suficiência. Continuam pendentes as buscas que nunca foram feitas, como a da ANPD (AF-82) | Registros de busca nas notas (por exemplo, caixa.gov.br, gov.br e anatel.gov.br, 16/11/2026) | 6.7 (coluna Método); 6.8 lacunas; checklist |
| 21 | R$ 1 bi × R$ 1,9 bi apresentado como conflito | **(a)** | **Não há conflito demonstrado.** O voto do 1114/2025 resume indícios que "ultrapassavam R$ 1 bilhão"; a reportagem da O Globo soma ~R$ 1,9 bi em **indícios** por tipologia; a notícia oficial destaca R$ 147 mi e R$ 544 mil. São níveis de agregação diferentes. A tensão "dados em conflito" foi retirada. Erro adicional corrigido: o 1114/2025 determina acesso ao DataLake em **10 dias** | Voto 1114/2025, par. 17: "pagamentos indevidos que ultrapassavam R$ 1 bilhão"; 9.1: "no prazo de dez dias" ([TCU PDF](https://portal.tcu.gov.br/data/files/F4/F3/05/69/EB4F6910E5B0C269F18818A8/008.443-2024-6-BD%20-%20Auditoria_abono%20salarial_seguro%20desemprego%20_1_)) | AF-20, AF-21; 6.8 |
| 22 | Adversos tratados como causalidade demonstrada | **(a)** | Os adversos foram divididos em **quatro tipologias**: fraude de habilitação (AT-59); fraude bancária ou tomada de conta (AT-84); cooptação de agentes, com CAIXA e lotéricas (AT-60, PF primária) separadas do Sine (AT-85, não verificado); e engenharia social (AT-58). A tese "explora a confusão de canais" virou [HIPÓTESE] sem evidência oficial. O spoofing do 0207 consta **só na imprensa**, e o roteiro relatado é bancário (CAIXA Tem). O "R$ 2 bi" foi corrigido | PF, 15/04/2025: a organização "cooptava funcionários da Caixa Econômica e de Lotéricas"; as fraudes "também atingem o FGTS e o Seguro Desemprego"; "cerca de 2 bilhões" = ressarcimento da CAIXA desde 2020 ([PF](https://www.gov.br/pf/pt-br/assuntos/noticias/2025/04/pf-deflagra-contra-fraudes-no-aplicativo-caixa-tem-no-rj)) | AT-58, AT-59, AT-60, AT-84, AT-85; AF-56 a AF-58; 6.6 |
| 23 | Confusão entre "arquivo diário" e batimento de CPF | **(a)** | São **dois fluxos**. (1) O sistema da CAIXA **"poderá"** cruzar os dados com a base CPF da RFB (primeiro nome e data de nascimento); havendo incompatibilidade, a parcela volta ao Ministério. A forma de acesso à base não é dita. (2) A CAIXA envia diariamente à Dataprev ("DATAPREV/SEPRT", sigla legada) o **movimento diário liquidado**, ou seja, os pagamentos realizados. O destinatário jurídico é o MTE | C07, 5.3.5.1: "poderá executar batimentos [...] primeiro nome e data de nascimento"; 5.3.8.17: "movimento diário liquidado" ([C07](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/072026completo.pdf)) | AF-87, AF-88; AT-25; 6.5 |
| 24 | O diagrama solidifica relações não demonstradas | **(a)** | O Mermaid ganhou legenda de certeza: sólida = documentada; tracejada "INF" = inferida; tracejada "S17" = fonte única; tracejada "H" = hipótese. O signatário passou a ser o **Secretário-Executivo com o Diretor DLOC, por subdelegação** (Portaria MTE 635/2023). A DTI saiu da assinatura (agora AT-68, área gestora da Análise de Riscos). O destino "procure o MTE" deixou de ser o 158. Foi acrescentada uma tabela com fonte, data e método de cada aresta | C07: "Secretário Executivo [...] consoante subdelegação do art. 4º da Portaria/MTE nº 635 [...] e pelo Diretor de Logística, Orçamento e Contabilidade" ([PNCP](https://pncp.gov.br/app/contratos/23612685000122/2026/000012)) | 6.5 (diagrama e tabela de arestas); AT-15, AT-68 |
| 25 | Atores omitidos ou mal separados | **(a)**, com partes **(c)** | Incluídos: MPA, RGP, entidades de pesca, Fundacentro, MDS/CadÚnico, bancos recebedores (condicionais), central 0800 726 2492, encarregados LGPD da CAIXA e do MTE, pessoas com deficiência visual ou cognitiva, baixo letramento, SIRCA e Speedmais (separada da terceirizada). **PENDENTES:** unidade julgadora do recurso (AT-69), agentes locais do Sine (AT-70). **HIPÓTESE:** empregador público (AT-83). O mapa deixa de se declarar completo | Lei 10.779, art. 2º, § 2º, I (RGP); C07, 5.3.24.2: CAIXA "OPERADOR", contratante "CONTROLADOR"; gov.br: "Depósito em conta de banco informado pelo próprio trabalhador" ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) | AT-68 a AT-88; 6.2 |
| 26 | Matriz poder × interesse sem método | **(a)** | A matriz foi rotulada como **"avaliação preliminar dos pesquisadores"**. As dimensões foram definidas: poder normativo (N), operacional (O), coercitivo/sancionador (C) e de veto (V); interesse = interesse **no atendimento pela URA**. Cada posição vem justificada. A PF foi para "manter satisfeito" (poder C, interesse no atendimento B). Os reguladores sem ação foram marcados como poder latente. Adversos e sistemas foram incluídos explicitamente | — (é juízo de modelagem) | 6.6 |
| 27 | Impacto e causalidade excedem a evidência | **(a)** | "Centro do mapa", "ping-pong" e "erro do empregador aparece como bloqueio" agora levam o rótulo **[INTERPRETAÇÃO]** ou [HIPÓTESE], limitado ao corpus (S-17, relatos). A duplicidade Empregador Web × eSocial passou a ser fator "**associado** pelo TCU" a bloqueios, indeferimentos e recursos. "Notificação apenas digital" foi corrigida (ver falha 31) | Notícia TCU: a duplicidade é associada a "bloqueios no benefício, indeferimentos de solicitações e necessidade de recursos administrativos" ([TCU](https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais)) | 6.1; 6.3 (AT-01, AT-11); AF-22, AF-38; 6.8 |
| 28 | "Sem callback", "abandono não medido" e encerramento noturno | **(a)** | S-17 **não descreve chamada de teste**. "Ausência de callback" aparece como fricção, sem método. O abandono "**é registrado continuamente pelo ACD** [...] mas não é hoje extraído": a expressão "não medido" virou "não disponível nos dados do estudo". S-17 **não fala de horário**. O "encerramento noturno" foi retirado como fato e virou [INFERÊNCIA] a partir do horário publicado pela CAIXA (AF-76) | S-17, seção 5: "Esta métrica é registrada continuamente pelo ACD do call center, mas não é hoje extraída de forma sistemática" | AF-37, AF-76; 6.4 etapas 6–7; ficha AT-28 |
| 29 | Speedmais tratada como contratada atual do canal | **(a)** (a marcação de HIPÓTESE é **defendida**) | O extrato oficial foi localizado no DOU. Contrato 07692/2026, Licitação CAIXA 0328/2024, objeto genérico "multi-sites" e multimeios. **Não menciona** o 0800 726 0207, benefícios, lote nem unidade. "Atual: Speedmais" foi retirado. A contratada do N1 continua **não identificada**. A Speedmais virou ator próprio (AT-88), sem relação comprovada com a URA | DOU 28/08/2026: "atendimento em modelo que compreende atendimento dentro dos conceitos de multi-sites [...] produtos, serviços e sistemas sob gestão da CAIXA" ([DOU](https://www.in.gov.br/web/dou/-/extratos-de-contratos-728405991)) | AT-32, AT-88; AF-42, AF-43; 6.1 |
| 30 | Fontes secundárias chamadas de "oficiais" | **(a)**, com partes **(c)** | Os tipos foram reclassificados em 6.9: "reprodução não oficial", "agregador", "snippet". Substituições por fonte primária: **S-33 → Planalto (S-66)**, **S-24 → DOU (S-79)**, S-55 → Cetic.br (S-54), S-50 → Lei 15.399 no Planalto (S-68), mantidos os dados de imprensa de S-50 como imprensa. **Pendentes:** a Res. 957 no DOU (S-03), o painel do BCB (S-43) e a MP 1.323 no Planalto | Planalto, Decreto 13.135 ([link](https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2026/Decreto/D13135.htm)); DOU, extrato Speedmais ([link](https://www.in.gov.br/web/dou/-/extratos-de-contratos-728405991)) | 6.9; L-15, L-16 |
| 31 | "Notificações exclusivamente digitais" como regra universal | **(a)** | Pela Res. 957, art. 8º, as notificações **"poderão"** ser exclusivamente digitais, **"mediante anuência do segurado"** e com cadastro no gov.br ou na CTPS Digital. No recurso, a notificação se presume válida cinco dias após a disponibilização (art. 27, § 4º). A regra vale para as modalidades da Res. 957. A regra do pescador (Res. 1.027/2025) e a existência de notificação alternativa para quem não anui **não foram verificadas** | Res. 957, art. 8º: "poderão ser realizadas exclusivamente por meio digital, mediante anuência do segurado" ([LegisWeb, reprodução não oficial](https://www.legisweb.com.br/legislacao/?id=436595)) | AF-06; T-04; 6.4 etapa 1b |
| 32 | "A URA não informa motivo ou ação" sem transcrição | **(a)** | S-17 **não transcreve** nenhuma mensagem e se contradiz. A tabela de jornada de "elaboração própria" diz "sem detalhamento de status, motivo ou ação"; a seção 1.1 diz que a URA fornece "status do benefício, pendências e orientações"; a Tabela 5 diz que o SISDE "Informa se benefício está liberado, em processamento ou pendente". Leitura mais segura [INFERÊNCIA]: a URA informaria a situação da parcela, mas não o motivo do indeferimento ou do bloqueio. **Não verificado por observação independente** | S-17, seção 1.1: "responsável por fornecer informações sobre o status do benefício, pendências e orientações" | AF-30; ficha AT-28; 6.4 etapa 6; L-01 |
| Síntese | Confiança separada para existência, papel e relação; escopo, data e método por afirmação | **(a)**, com parte **(c)** | O inventário tem três colunas de confiança e a coluna Escopo/modalidade. O registro AF tem colunas de escopo, data e método. As arestas do diagrama têm tabela própria (fonte, escopo, data, método, status). Fica pendente: as AF vindas da v1 e não reabertas na v2 aparecem como "leitura v1, 14/11/2026, não reverificada" | — | Método; 6.2; 6.5; 6.7 |

### Registro de mudanças v1 → v2

**Atores acrescentados (21):**
- AT-68 MTE/DTI, separada da Secretaria-Executiva;
- AT-69 unidade julgadora do recurso (PENDENTE);
- AT-70 agentes locais do Sine (PENDENTE);
- AT-71 Ministério da Pesca e Aquicultura;
- AT-72 Registro Geral da Atividade Pesqueira;
- AT-73 entidades de pesca habilitadas pelo MTE;
- AT-74 Fundacentro;
- AT-75 MDS/CadÚnico;
- AT-76 bancos recebedores (condicionais);
- AT-77 central CAIXA para deficiência auditiva e de fala, 0800 726 2492 (modalidade TTY não verificada);
- AT-78 encarregado LGPD da CAIXA;
- AT-79 encarregado LGPD do MTE;
- AT-80 pessoa com deficiência visual;
- AT-81 pessoa com deficiência cognitiva ou intelectual, ou neurodivergente;
- AT-82 pessoa com baixo letramento;
- AT-83 empregador público (HIPÓTESE);
- AT-84 fraude bancária ou tomada de conta;
- AT-85 agente do Sine cooptado (NÃO VERIFICADO em fonte primária);
- AT-86 Auditoria-Fiscal do Trabalho (resgatado; fonte secundária);
- AT-87 Portal de Demandas SIRCA;
- AT-88 Speedmais Soluções Ltda.

**Atores divididos ou redefinidos:**
- AT-15 passa a ser a Secretaria-Executiva com o Diretor DLOC, como signatários; sai a DTI.
- AT-21 (158) passa a ser canal de orientação e agendamento.
- AT-22 (INSS) passa a ter competência legal para defesos até 31/10/2025.
- AT-25 (RFB): o batimento é só possibilidade contratual.
- AT-32 perde o "Atual: Speedmais".
- AT-51 vira fiscalizador potencial.
- AT-58 a AT-60 são reorganizados em quatro tipologias.
- AT-07 é desdobrado (Libras, auditiva, fala).
- AT-08 passa a abranger também a barreira de idioma.
- AT-06 deixa de absorver o baixo letramento.

Nenhum ator foi removido. O total passa de 67 para 88. O número não indica completude.

**Afirmações corrigidas ou retiradas:**
- **Corrigidas:** AF-03 (sentido do art. 19, XIV); AF-04 (sem atribuição legal específica); AF-06 (notificação facultativa; recurso); AF-08; AF-11; AF-14 (Anexo V não publicado); AF-18; AF-20 (sem conflito); AF-21 (10 dias e DataLake, e não 30 dias e plano); AF-22 (escopo do formal digital); AF-27 (0800 726 2492); AF-29 (158); AF-30, AF-32, AF-37 (escopo de S-17); AF-41; AF-42 (DOU); AF-50 (texto integral); AF-51 a AF-53; AF-56 (R$ 2 bi = ressarcimento); AF-60 (snippet retirado; critério do período do defeso); AF-64 (39%; 77% retirado).
- **Retirada como fato:** AF-76, que passa a ser inferência do horário publicado.
- **Relabeled:** AF-84, de HIPÓTESE para "sem fonte".
- **Novas:** AF-87 a AF-105.

**Erros encontrados além da auditoria:**
1. O "R$ 2 bi" da Farra Brasil 14 é o **ressarcimento total da CAIXA em ~749 mil contestações do CAIXA Tem desde abr/2020**, e não o valor do esquema (PF, S-81).
2. O Acórdão 1114/2025 determina **acesso do TCU ao DataLake "eSocial Negócio" em 10 dias** e dá ciência do dever de fiscalizar o contrato Dataprev. Não há "plano de ação em 30 dias" (S-07).
3. O "**77% de uso de internet rural**" **não foi encontrado** no resumo da TIC Domicílios 2025.
4. O "**~40% sem dados móveis**" é **39%** de usuários de internet pelo celular que "viram seu pacote de dados esgotar" (S-54).
5. O **Contrato 11/2021 tinha item pago "Atendimento Canal de Telesserviços – URA"** (R$ 0,68 → R$ 0,71; R$ 34.771.788,50 após o 5º reajuste), que **desapareceu no Contrato 07/2026** (S-06, S-77). A v1 dizia que nenhum contrato regulava o atendimento.
6. O **abandono é registrado pelo ACD**, mas não foi extraído (S-17, seção 5). A v1 dizia "não medido".
7. O período do painel de S-17 termina em **29/12/2025**, e não em 31/12.
8. Em S-17, o 81.244 está rotulado como "ping-pong" (Tabela 3), e duas das três URLs de relatos não são da CAIXA.
9. O **Anexo V (IMR)** do C07 não estava "ilegível": **não integra o PDF publicado** (32 páginas) e é um "Leiaute do Arquivo".
10. A remuneração Selic das contas suprimento é **receita do FAT**, e não da CAIXA.
11. O "R$ 2,25" é pago com dotação **fonte 1000** (Tesouro), ação 00M4, e não com fonte identificada como do FAT (C07, 11.2).
12. A Res. 957 recebeu alterações não listadas na v1: Res. 987/2023 (art. 54 e art. 59-A) e Res. 1.043/2026 (art. 50).
13. O C07 admite subcontratar "**atendimento ao público**" como serviço acessório (4.6.1.1).
14. O C07 qualifica a CAIXA como **operadora** e o MTE como **controlador** para fins de LGPD (5.3.24.2).
15. O "250 mil/dia" de S-17 coincide com a **expectativa divulgada pela imprensa em 2012**, no lançamento do 0800 (S-22). [INFERÊNCIA]: pode ser número herdado, e não capacidade atual medida.

---

## Método da v2: hierarquia de fontes e confiança

**Hierarquia de fontes**, da mais forte para a mais fraca:
1. **Primária oficial**: norma no Planalto, DOU ou BCB; página oficial do órgão aberta. Ressalva: o Planalto "não substitui o texto publicado no DOU".
2. **Controle**: acórdão, voto ou notícia oficial do TCU; release da PF; documento judicial.
3. **Compras**: contrato, apostilamento ou extrato oficial.
4. **Acadêmica ou técnica**: S-17, IJSN, Cetic.br. O Cetic.br é primário para os seus próprios dados.
5. **Imprensa**.
6. **Relato, snippet ou agregador**.

A reprodução não oficial de norma (LegisWeb, Normas Legais) fica entre os níveis 1 e 4: o conteúdo é normativo, mas a fidelidade não foi conferida.

**Três confianças por ator** (A = alta, M = média, B = baixa):
- **Existência**: o ator existe e participa do serviço ou do ecossistema.
- **Papel**: o ator faz o que a linha descreve.
- **Relação**: as interações listadas existem, especialmente com a URA.

**Regras de calibração:**
- **A** exige fonte de nível 1 a 3 lida diretamente que afirme o ponto.
- **M** cabe em quatro casos: norma em reprodução não oficial; página oficial conhecida por snippet; duas ou mais fontes de nível 4 ou 5 convergentes; inferência direta e curta a partir de fonte A.
- **B** cabe nestes casos: **fonte única S-17**; imprensa isolada; snippet de fonte não oficial; documento citado mas não lido; inferência com mais de um passo; hipótese.
- **Teto para S-17:** nada que dependa só de S-17 passa de **B** em papel ou relação. A existência pode ser M quando outra fonte confirma o elemento genérico. Por exemplo, a CAIXA publica que há atendimento humano no 0800, e isso sustenta a existência de um operador.

**Escopo e método por afirmação.** Cada AF traz o escopo (modalidade e canal), a data da fonte e o **método de obtenção**:
- "leitura integral PDF";
- "Planalto (trechos literais curtos)": a ferramenta só devolve citações literais de até ~125 caracteres, e o restante é paráfrase;
- "reprodução não oficial";
- "snippet";
- "notícia oficial";
- "imprensa";
- "S-17";
- "leitura v1": aberta em 14/11/2026 e não reaberta em 16/11/2026.

**Bloqueios de acesso registrados em 16/11/2026:**
- firewall do TCU na API e na página JavaScript (Acórdãos 1621/2026 e 135/2024);
- in.gov.br com "socket hang up" para o texto do Decreto 13.135 (o extrato Speedmais, por outro lado, abriu);
- caixa.gov.br com "Too many redirects" (atendimento, acessibilidade, Libras, seguro-desemprego, FAQ, privacidade);
- HTTP 403 no STJ (Súmula 297);
- HTTP 404 na página gov.br do empregado doméstico;
- página de notícia do MTE que exige login (Labor Fictus).

Nenhum bloqueio foi contornado.

---

## 6.1 Sumário executivo

1. **Quem decide, em cinco camadas, não em uma.**
   - O CODEFAT é o **titular normativo**: "Compete ao Codefat gerir o FAT e deliberar" (Lei 7.998, art. 19).
   - O DGB/SPT/MTE **coordena** a habilitação, a concessão e o pagamento (Decreto 12.764/2025, art. 25, II).
   - O "sistema seguro-desemprego" **afere automaticamente** os requisitos (Res. 957, art. 4º, § 1º [FATO-R]). Ele é operado pela Dataprev, que não tem atribuição legal específica sobre o benefício nas normas examinadas; atua por finalidade genérica (Lei 6.125, art. 2º) e por contrato.
   - O julgamento do recurso cabe, pela norma, a uma "Secretaria de Trabalho do Ministério do Trabalho e Previdência" que não existe na estrutura atual. **A unidade julgadora real está PENDENTE** (AT-69).
   - Evidências: AF-01 a AF-04, AF-06, AF-07.
2. **A CAIXA executa e informa; o único poder próprio dela é cautelar e contratual.**
   - É o agente pagador **designado** pela Res. 957 (art. 64, § 1º) e pelo Contrato 07/2026. A lei fala em "Bancos Oficiais Federais".
   - Pode bloquear preventivamente, comunicando o MTE, que "poderá, a qualquer tempo, solicitar o não bloqueio ou desbloqueio".
   - Responde pelo "atendimento a beneficiários que tenham seus benefícios eventualmente bloqueados" (C07, 5.3.23.5). O MTE tem "total responsabilidade" pelos bloqueios que pede (5.3.23.8).
   - **[INTERPRETAÇÃO]**, no corpus contratual: a CAIXA tem obrigação de atender sobre decisões que, em geral, não são dela. Isso estrutura a fronteira do serviço, mas não demonstra quanto do volume da URA vem desses casos.
   - Evidências: AF-08, AF-10, AF-12.
3. **A remuneração do atendimento mudou em abril de 2026.**
   - Até 05/04/2026, o Contrato 11/2021 pagava o item "Atendimento Canal de Telesserviços – URA": R$ 0,71 por atendimento após o reajuste, sobre 48,97 milhões projetados em 60 meses.
   - O Contrato 07/2026 tem item único: R$ 2,25 por parcela paga, 170,4 milhões de parcelas, R$ 383,3 mi, de 16/04/2026 a 16/04/2031.
   - Se o custo da URA foi embutido na nova tarifa é **pergunta em aberto** (ETP 2/2026).
   - A Selic das contas suprimento é receita do FAT.
   - Evidências: AF-10, AF-89, AF-90.
4. **Os dados fluem por arquivo nos contratos; a integração em tempo real não está documentada (o que não equivale a inexistir).**
   - O C07 descreve lotes semanais. O D20 fixa SLA de envio "até as 06:00 horas da manhã de domingo".
   - A CAIXA devolve diariamente o "movimento diário liquidado".
   - O D20 contém um serviço de API (DaaS) sem consumidor nomeado. Segundo S-17, a CAIXA consome APIs no canal URA.
   - Evidências: AF-11, AF-41, AF-88, AF-100.
5. **Os canais estão separados por função.**
   - O 0800 726 0207 ("Atendimento CAIXA Cidadão") é o canal oficial da CAIXA para **consultar** a parcela: atendimento eletrônico 24h por dia, 7 dias por semana; humano de segunda a sexta, 8h–21h, e aos sábados, 10h–16h (página lida em 14/11/2026).
   - O 158 do MTE serve para **orientação e agendamento** do presencial.
   - Requerimento e recurso são feitos no **gov.br, na CTPS Digital ou presencialmente**, e não por telefone.
   - Que modalidades o 0207 atende, fora o formal, **não foi verificado**.
   - Evidências: AF-23 a AF-25, AF-29.
6. **A caixa-preta da URA continua sendo fonte única.**
   - Itens em causa: menu DTMF, CPF digitado, N1/N2, SISDE/SIISO, códigos B1/B5/B6, volumes.
   - Volumes, segundo S-17 (painel corporativo URA, 01/10–29/12/2025, extraído em 21/04/2026; sem confirmação independente): 670.685 chamadas; 81.244 (12,11%) repetidas pelo mesmo CPF no mesmo dia; duração média de 49,4 s.
   - S-17 se contradiz sobre o conteúdo da resposta: diz "status do benefício, pendências e orientações" e também "sem detalhamento de status, motivo ou ação".
   - Não há transcrição de mensagem nem chamada de teste.
   - Evidências: AF-30 a AF-40, AF-99.
7. **Quem opera o canal não está identificado.**
   - A contratada do atendimento humano do 0207 é desconhecida.
   - O contrato CAIXA–Speedmais (DOU 28/08/2026, multi-sites e multimeios, R$ 122,0 mi) **não cita** o 0800 nem benefícios.
   - O C07 permite subcontratar "atendimento ao público" como serviço acessório.
   - Telecom, plataforma de URA, ASR/TTS, CRM e gravação: **não encontrados**.
   - Evidências: AF-42, AF-43, AF-49, AF-92.
8. **O novo SAC tem parâmetros claros, mas alcance incerto.**
   - O Decreto 13.135/2026, vigente desde ~02/11/2026, exige: 80% das chamadas em até 20 s e o restante em até 300 s; atendimento humano das 8h às 20h, sete dias por semana; retorno em até 300 s quando a chamada cai; no máximo 5 níveis para finalizar a demanda, com opção humana em todos.
   - O decreto vale "nas relações de consumo". Sua **aplicação ao atendimento de um benefício público está PENDENTE**.
   - Nenhuma desconformidade é afirmada.
   - Evidências: AF-50, AF-51.
9. **O controle externo mira o MTE e o canal digital do formal, não a URA CAIXA.**
   - Acórdão 1621/2026: serviço digital do formal. A duplicidade Empregador Web × eSocial aparece **associada** a bloqueios e recursos. Falta base de conhecimento aos atendentes do MTE, "incluindo os da rede Sine". O TCU determinou integrar o serviço ao eSocial em 180 dias.
   - Acórdão 1114/2025: acesso ao DataLake em 10 dias.
   - Acórdão 135/2024: indícios acima de R$ 1 bi. Não há conflito com o R$ 1,9 bi da imprensa.
   - Nenhum dos três cita a CAIXA na parte lida.
   - Evidências: AF-20 a AF-22.
10. **Maiores incertezas:**
    - a unidade julgadora do recurso;
    - a aplicabilidade do Decreto 13.135;
    - quais modalidades a URA atende;
    - o conteúdo real da URA (menu e mensagens);
    - a contratada e os fornecedores do canal;
    - o fluxo de autorização dos bloqueios da Análise de Riscos;
    - o ETP 2/2026 e os anexos do C07;
    - o inteiro teor dos Acórdãos 1621/2026 e 135/2024.

---

## 6.2 Inventário de atores

**Legenda.**
- **Escopo:** F = formal; D = doméstico; R = resgatado; P = pescador artesanal; BQ = bolsa qualificação; T = todas as modalidades do programa; URA = ator do canal 0800 726 0207 (modalidades atendidas: formal segundo S-17; demais não verificadas); CAIXA-geral = atua na CAIXA além do seguro-desemprego.
- **Papel:** **D** = DECIDE; **E** = EXECUTA; **I** = INFORMA; "—" = nenhum.
- **Poder** (avaliação preliminar dos pesquisadores, ver 6.6): A/M/B, com a dimensão entre parênteses: N = normativo; O = operacional; C = coercitivo/sancionador; V = veto.
- **Int. URA:** interesse no atendimento pela URA.
- **Confiança:** Ex. = existência; Pap. = papel; Rel. = relação (A/M/B), conforme o Método.

| ID | Ator | Tipo | Camada | Escopo | Papel no serviço (D/E/I) | Interesses | Poder | Int. URA | Interage com | Evidência | Ex. | Pap. | Rel. |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AT-01 | Trabalhador formal requerente/beneficiário | Pessoa/papel | Linha de frente | F | E: requer no gov.br, na CTPS Digital ou presencialmente; consulta a CAIXA (0207, apps) e o MTE (158 para orientação); recorre no gov.br, na CTPS Digital, nas SRTE ou no SINE. — D | Receber no prazo; saber status, motivo e próximo passo | B | A | AT-14, AT-21, AT-26, AT-28, AT-41, AT-42, AT-76 | AF-23–25, AF-62, AF-75 | A | A | M |
| AT-02 | Empregado doméstico | Pessoa/papel | Linha de frente | D | E: requer por serviço gov.br próprio (página 404 em 16/11/2026); recurso admitido no gov.br | Idem AT-01 | B | M | AT-12, AT-14, AT-26 | AF-10, AF-65, AF-98 | A | M | B (uso da URA não verificado) |
| AT-03 | Trabalhador resgatado de condição análoga à escravidão | Pessoa/papel | Linha de frente | R | E: requer pelo gov.br ou CTPS ("solicitar o seguro-desemprego") [FATO-SN]; a fiscalização comprova o resgate [secundário] | Proteção imediata; acesso apesar de documentação precária | B | M | AT-14, AT-26, AT-86, AT-54 | AF-10, AF-63, AF-105 | A | M | B (0207 listado no FAQ, função incerta) |
| AT-04 | Pescador artesanal (seguro-defeso) | Pessoa/papel | Linha de frente | P | E: requer na CTPS Digital, no Emprega Brasil ou em posto do MTE (defesos desde 1º/11/2025); legado no INSS (defesos até 31/10/2025); depende de RGP, biometria e CadÚnico | Receber no defeso; saber qual órgão responde | B | B (sem vínculo com a URA) | AT-14, AT-22, AT-71–75, AT-26 | AF-60, AF-61, AF-96, AF-97 | A | A | B (URA: não encontrado) |
| AT-05 | Beneficiário da Bolsa Qualificação | Pessoa/papel | Linha de frente | BQ | Coberto pelo C07 ("Formal com Bolsa Qualificação"); requerimento e canal não verificados | Receber durante o curso | B | B | AT-14, AT-26 | AF-10 | A | B | B |
| AT-06 | Pessoa idosa ou excluída digitalmente | Pessoa/papel (vulnerável) | Linha de frente | T | — D/E. Contexto: 28 mi de não usuários de internet, dos quais 16 mi com 60 anos ou mais (população de 10 anos ou mais). A dependência da URA **não foi medida** | Ser atendida sem internet | B | A [HIPÓTESE] | AT-28, AT-10, AT-44 | AF-64 | A (grupo) | B | B |
| AT-07 | Pessoa surda (Libras), com deficiência auditiva ou com deficiência de fala | Pessoa/papel (vulnerável) | Linha de frente | T | — D/E. A CAIXA oferece Libras por vídeo (ICOM) e a central 0800 726 2492 [FATO-SN]. A barreira do menu falado no 0207 é [HIPÓTESE] | Canal remoto acessível e equivalente | B | A [HIPÓTESE] | AT-28, AT-57, AT-77, AT-44 | AF-27, AF-73 | A | M | B |
| AT-08 | Migrante, refugiado ou pessoa com barreira de idioma | Pessoa/papel (vulnerável) | Linha de frente | F | — D/E. Pode trabalhar formalmente (ACNUR). As barreiras de documento e idioma na URA são [HIPÓTESE] | Entender bloqueios cadastrais | B | M | AT-28, AT-14 | AF-81 | M | B | B |
| AT-09 | Morador rural ou remoto | Pessoa/papel (vulnerável) | Linha de frente | T | — D/E. Contexto: 83% dos usuários rurais acessam a internet só pelo celular. O uso da URA não foi medido | Acesso sem deslocamento | B | M [HIPÓTESE] | AT-28, AT-44 | AF-64 | A (grupo) | B | B |
| AT-10 | Intermediário familiar ou informal | Ator indireto | Ecossistema externo | T | E (por terceiros). Contexto: 18% dos usuários fizeram serviço no gov.br para outra pessoa e 12% pediram a outra pessoa que o fizesse. Ligar à URA por alguém é [HIPÓTESE] | Ajudar; às vezes, vetor de fraude | B | M | AT-01, AT-06, AT-28 | AF-64, AF-80 | A | M | B |
| AT-11 | Empregador PJ, RH e contador | Ator indireto | Ecossistema externo | F | E: comunica a dispensa no Empregador Web (certificado ICP-Brasil) e no eSocial. O dado informado condiciona a aferição automática | Cumprir a obrigação; reduzir passivo | M (O) | B | AT-38, AT-40, AT-14 | AF-22, AF-65 | A | A | M |
| AT-12 | Empregador doméstico (pessoa física) | Ator indireto | Ecossistema externo | D | E: o CPF dele e as datas do vínculo são pedidos no requerimento [FATO-SN] | Cumprir a obrigação | B | B | AT-02, AT-40 | AF-65 | A | M | B |
| AT-13 | Congresso Nacional | Organização pública | Governança/política | T | D (lei): Lei 7.998; conversão da MP 1.323 na Lei 15.399/2026; PDL 569/2026 para sustar partes da Res. 1.027 | Controle político; orçamento | A (N, V) | B | AT-16, AT-48 | AF-03, AF-97 | A | A | M |
| AT-14 | MTE – Secretaria de Proteção ao Trabalhador / Departamento de Gestão de Benefícios / CG do Seguro-Desemprego, Abono e Identificação Profissional | Organização pública | Governança/política | T (P desde 1º/11/2025) | **D**: coordena habilitação, concessão e pagamento; os atos são imputados ao órgão. **E**: área gestora do SD Transacional e do BGSD; executa o C07 (lotes, SIRCA, pedidos de bloqueio e desbloqueio); o Secretário da SPT é a instância da glosa (C07, 7.39). **I**: gov.br, 158 | Cobertura, antifraude, custo, resposta ao TCU | A (N, O, V) | M | AT-15, AT-16, AT-23, AT-26, AT-36, AT-48, AT-69, AT-71 | AF-01, AF-12, AF-16, AF-22, AF-102 | A | A | A |
| AT-15 | MTE – Secretaria-Executiva e Diretor de Logística, Orçamento e Contabilidade (signatários) | Organização pública | Governança/política | T | E (ato contratual): assinam o C07 e o D20 "consoante subdelegação do art. 4º da Portaria/MTE nº 635" | Regularidade contratual | M (O, V contratual) | B | AT-26, AT-23 | AF-10, AF-16 | A | A | A |
| AT-16 | CODEFAT (conselho tripartite) | Organização pública | Governança/política | T | **D** (norma): gere o FAT e delibera (Lei 7.998, art. 19); Res. 957/2022 e alterações; Res. 1.027/2025 (pescador); fixa prazos de processamento com objetivo de 30 dias (art. 19, XIV) | Sustentabilidade do FAT; interesses tripartites | A (N) | B | AT-14, AT-17, AT-13 | AF-03, AF-05 | A | A | A |
| AT-17 | FAT e Departamento de Gestão de Fundos (SPT) | Fundo e unidade pública | Governança/política | T | E: os recursos são "transferidos pelo FAT ao agente pagador"; recebe a Selic do saldo e os não pagos. O DGF executa a Secretaria-Executiva do CODEFAT | Equilíbrio financeiro | M (O) | B | AT-16, AT-26 | AF-02, AF-08, AF-90 | A | A | A |
| AT-18 | Técnico ou analista de back-office do MTE | Pessoa/papel | Bastidores | F | E: trata bloqueio B6 e contestações, sem contato com o cidadão (segundo S-17) | Fila de análise | M (O) | B | AT-14, AT-36, AT-30 | AF-33 | M | B | B |
| AT-19 | Superintendências Regionais do Trabalho e Emprego | Organização pública | Linha de frente | F, D | E: recebem recurso presencial (Res. 957, art. 27, § 1º) e atendimento agendado pelo 158 | Atender o público sem acesso digital | M (O) | B | AT-14, AT-21, AT-01 | AF-06, AF-75 | A | A | A |
| AT-20 | SINE / Postos de Atendimento ao Trabalhador (rede) | Organização pública (rede estadual e municipal) | Linha de frente | F, D | E: recurso presencial (Res. 957, art. 27, § 1º); usa sistemas internos do SD (TCU); seus atendentes estão no achado de base de conhecimento do 1621/2026 | Atendimento local | M (O) | B | AT-14, AT-01, AT-36, AT-70 | AF-06, AF-22, AF-75 | A | A | M |
| AT-21 | Central 158 (MTE) | Canal público | Linha de frente | F, D (outras não verificadas) | I: "dúvidas, reclamações ou sugestões"; agendamento do atendimento presencial. **Não** protocola requerimento ou recurso em fonte oficial. Operador e horário: não encontrados | Desafogar o presencial | B (O) | B | AT-14, AT-19, AT-01 | AF-23, AF-29 | A | A | M |
| AT-22 | INSS | Organização pública | Governança/Retaguarda | P (defesos até 31/10/2025) | **D/E**: "receber e processar os requerimentos, habilitar os beneficiários" dos defesos até 31/10/2025 (Lei 15.399, art. 2º). Sistemas suspensos para os novos defesos. Dono provável do CNIS [INFERÊNCIA] | Encerrar o legado | M (N, O no legado) | B | AT-04, AT-39, AT-14 | AF-60, AF-97 | A | A | M |
| AT-23 | Dataprev | Empresa pública | Retaguarda | T | **E**: opera o SD Transacional, o BGSD, a Análise de Riscos, a CTPS Digital e a Plataforma de Atendimento (D20); envia os lotes semanais à CAIXA. Sem atribuição legal específica nas normas examinadas | Cumprir o SLA; manter o contrato (R$ 816,6 mi) | A (O) | B | AT-14, AT-15, AT-68, AT-24, AT-26, AT-36, AT-37, AT-39 | AF-04, AF-16, AF-17, AF-19 | A | A | A |
| AT-24 | Serpro | Empresa pública | Retaguarda | F | E: mantém o data lake do eSocial, que a Dataprev transforma em "eSocial Negócio" (TCU) | Operar o eSocial | M (O) | B | AT-23, AT-40 | AF-19 | A | A | M |
| AT-25 | Receita Federal (base CPF) | Organização pública | Retaguarda | T | Base que o sistema CAIXA **"poderá"** usar no batimento (primeiro nome e data de nascimento). A forma de acesso não foi documentada | Integridade cadastral | M (O) | B | AT-26 | AF-87 | A | M | B |
| AT-26 | CAIXA – agente pagador (Superintendência Nacional de Benefícios Sociais) | Empresa pública | Governança/Bastidores | T | **E**: paga; abre a Poupança Social Digital; fecha os lotes; devolve não pagos; envia o movimento diário liquidado; comunica indícios à PF. **D** (só cautelar e contratual): bloqueio preventivo, reversível pelo MTE; pode suspender pagamentos sem repasse (C07, 5.8). **I**: 0207, apps, rede. Operadora LGPD | Tarifa de R$ 2,25 por parcela; risco jurídico e reputacional; antifraude | A (O, V parcial) | A | AT-14, AT-15, AT-17, AT-23, AT-25, AT-27, AT-42, AT-44, AT-56, AT-76, AT-87, AT-88 | AF-08, AF-10–13, AF-87–93 | A | A | A |
| AT-27 | CAIXA – unidades de telesserviços (Centralizadora Nacional de Atendimento em Telesserviços, centralizadora de SP, CERATs) | Unidade de empresa pública | Bastidores | URA | E: dona provável da operação do canal [INFERÊNCIA]. O canal de telesserviços era remunerado no C11/2021 até 04/2026. Nenhuma fonte primária nomeia a unidade que opera o 0207 | Custo por contato; capacidade | M (O) | A | AT-26, AT-28, AT-32, AT-31 | AF-46, AF-89 | M | B | M |
| AT-28 | URA do 0800 726 0207 ("Atendimento CAIXA Cidadão") | Sistema automatizado | Linha de frente | URA (F segundo S-17; demais não verificadas) | E: autosserviço 24h por dia, 7 dias por semana; roteamento. I: segundo S-17, "status do benefício, pendências e orientações", **ou** informação "sem detalhamento de status, motivo ou ação" (S-17 se contradiz). DTMF e CPF: segundo S-17 | — (artefato da CAIXA) | M (O) | — | AT-01–10, AT-29, AT-34, AT-35 | AF-24, AF-25, AF-30–32 | A | B | B |
| AT-29 | Operador de atendimento N1 | Pessoa/papel | Linha de frente | URA | E/I: triagem e consulta básica, com "acesso limitado a sistemas"; segundo S-17, orienta a "procurar o MTE". Vínculo (próprio ou terceirizado) não identificado | Cumprir script e tempo | B (O) | A | AT-28, AT-30, AT-34, AT-35, AT-43 | AF-33, AF-38 | M | B | B |
| AT-30 | Analista CAIXA N2 | Pessoa/papel | Bastidores | URA | E: trata exceções; "dependente de informações externas (MTE/Dataprev)" (segundo S-17). — D sobre B5 e B6 | Resolver casos complexos | B (O) | M | AT-29, AT-18, AT-35, AT-36 (H) | AF-33, AF-35 | B | B | B |
| AT-31 | Supervisão, monitoria de qualidade, treinamento e WFM | Pessoa/papel | Bastidores | URA | E: funções genéricas em S-17; cargos não nomeados | Metas operacionais | M (O) | M | AT-29, AT-32, AT-27 | AF-33 | B | B | B |
| AT-32 | Terceirizada do atendimento humano do 0207 (**não identificada**) | Organização privada | Bastidores | URA | E: o C07 permite subcontratar "atendimento ao público". Histórico: Indra (2014) e BS Tecnologia (2019–2021), segundo a imprensa | Margem; indicadores contratuais | M (O) | M | AT-27, AT-29, AT-31, AT-62 | AF-44, AF-92 | M | B | B |
| AT-33 | Fornecedores de telecom, plataforma de URA, ASR/TTS, CRM, gravação e WFM | Organização privada | Retaguarda | URA | **Não encontrados** (AF-49). Existência inferida da operação | Contratos de tecnologia | M (O) | B | AT-27, AT-28, AT-34 | AF-47, AF-49 | B | B | B |
| AT-34 | ACD/PABX da CAIXA | Sistema automatizado | Retaguarda | URA | E: fila e transbordo; segundo S-17, registra o abandono continuamente | — | M (O) | — | AT-28, AT-29 | AF-37 | M | B | B |
| AT-35 | SISDE e SIISO (sistemas CAIXA) | Sistema automatizado | Retaguarda | URA | E/I: status da parcela ("liberado, em processamento ou pendente") e base PIS/NIS, segundo S-17; definição inconsistente na fonte | — | M (O) | — | AT-28, AT-29, AT-30, AT-26 | AF-34 | B | B | B |
| AT-36 | SD Transacional e Base de Gestão (BGSD) – "sistema seguro-desemprego" | Sistema automatizado | Retaguarda | T | E (com efeito decisório): afere os requisitos "de forma automática" (Res. 957, art. 4º, § 1º); emite parcelas e lotes; BGSD com acesso restrito a até 50 usuários designados pelo MTE | — | A (O) | — | AT-23, AT-14, AT-39, AT-40, AT-38, AT-26 | AF-06, AF-16 | A | A | A |
| AT-37 | Análise de Riscos SD (regras, modelos e aprendizado de máquina) | Sistema automatizado | Retaguarda | T (contrato do SD) | E: "identificar indícios de fraude" e "integrar os sistemas transacionais para efetuar tempestivamente o bloqueio". **Quem autoriza cada bloqueio não está documentado** | — | A (O) | — | AT-23, AT-68, AT-36 | AF-18 | A | A | M |
| AT-38 | Empregador Web | Sistema automatizado | Retaguarda | F | E: requerimento eletrônico do empregador; em duplicidade com o eSocial, situação associada pelo TCU a bloqueios e recursos | — | M (O) | — | AT-11, AT-36, AT-40 | AF-22, AF-65 | A | A | A |
| AT-39 | CNIS | Sistema automatizado | Retaguarda | T | E: base de vínculos citada na aferição automática (Res. 957, art. 4º, § 1º) | — | A (O) | — | AT-23, AT-36, AT-22 | AF-06, AF-19 | A | A | A |
| AT-40 | eSocial | Sistema automatizado | Retaguarda | F, D | E: dados de vínculo e dispensa; "baixo nível de auditabilidade" (TCU) | — | A (O) | — | AT-24, AT-23, AT-11, AT-12 | AF-19, AF-21, AF-22 | A | A | A |
| AT-41 | CTPS Digital, Portal de Serviços, Emprega Brasil e gov.br | Sistema automatizado | Linha de frente | F, D, P (R: FATO-SN) | E/I: requerimento; notificação digital mediante anuência (art. 8º); recurso; resultado (art. 31) | — | M (O) | — | AT-01, AT-23, AT-14 | AF-06, AF-23, AF-98 | A | A | A |
| AT-42 | Canais digitais CAIXA (CAIXA Tem/Poupança Social Digital, app, Portal Cidadão) | Sistema automatizado | Linha de frente | T | E/I: recebimento e consulta; concorrem com a URA; alvo de tomada de conta | — | M (O) | — | AT-01, AT-26, AT-84, AT-60 | AF-56, AF-70 | A | A | A |
| AT-43 | Normativos e base do atendente (FP128, FP051, "Chat CAIXA") | Artefato | Bastidores | URA | Roteiros, segundo S-17 | — | M (O) | — | AT-29, AT-30, AT-27 | AF-39 | B | B | B |
| AT-44 | Rede física CAIXA (agências, lotéricas, CAIXA Aqui, caixas eletrônicos) | Rede pública e privada | Linha de frente | T | E: saque com Cartão Social; atendimento presencial. O interesse comercial (comissões) é [INFERÊNCIA] | Volume de transações | M (O) | B | AT-01, AT-26, AT-60 | AF-70 | A | A | M |
| AT-45 | SAC CAIXA (0800 726 0101) | Canal | Linha de frente | CAIXA-geral | I/E: canal primário de reclamação (Res. CMN 4.860, art. 3º, par. único); canal indicado para relatar golpe [FATO-SN] | Resolubilidade | M (O) | M | AT-01, AT-46, AT-51 | AF-27, AF-53, AF-58 | A | A | M |
| AT-46 | Ouvidoria CAIXA (0800 725 7474) | Canal | Controle/regulação | CAIXA-geral | E: "última instância" **interna** (Res. CMN 4.860, art. 3º, I); resposta em até 10 dias úteis; pode receber demanda sem passagem pelo SAC. Se também segue a Lei 13.460: não verificado | Índice do ranking do BC | M (O) | M | AT-45, AT-50, AT-01 | AF-53, AF-52 | A | A | M |
| AT-47 | Ouvidoria do MTE e Fala.BR | Canal público | Controle/regulação | T | E: manifestações de usuário de serviço público (Lei 13.460, art. 16: 30 dias); seguro-desemprego como 3º assunto [FATO-SN] | Prazo legal | M (O) | M | AT-14, AT-49, AT-01 | AF-52, AF-54 | A | A | M |
| AT-48 | TCU | Órgão de controle | Controle/regulação | F (os acórdãos lidos) | D (determinações): 1621/2026 (eSocial em 180 dias); 1114/2025 (DataLake em 10 dias); 135/2024. Não trata da URA CAIXA | Regularidade; evitar pagamento indevido | A (C) | B | AT-14, AT-23, AT-13 | AF-20–22 | A | A | A (com MTE) / B (com URA) |
| AT-49 | CGU | Órgão de controle | Controle/regulação | T | Órgão central de ouvidorias; NT 989/2025 sobre estatais (snippet, não aberta) | Integridade | M (C, N sobre ouvidorias) | B | AT-14, AT-47, AT-46 | AF-52, AF-77 | A | M | B |
| AT-50 | Banco Central e CMN | Órgão regulador | Controle/regulação | CAIXA-geral (conta, cartão) | D (norma de ouvidoria e relacionamento). A reclamação alimenta a supervisão: "não interfere no seu caso individual" | Conduta das instituições | A (N, C) | B | AT-26, AT-46 | AF-53, AF-55, AF-95 | A | A | M |
| AT-51 | Senacon e Procons | Órgão de defesa do consumidor | Controle/regulação | Potencial | Fiscalizador **potencial** do SAC (Decreto 13.135). A incidência sobre o benefício está PENDENTE. Ação sobre a URA: não encontrada | Defesa do consumidor | M (C latente) | B | AT-45, AT-26 | AF-50, AF-51 | A | B | B |
| AT-52 | ANPD | Órgão regulador | Controle/regulação | Potencial | Potencial: LGPD, art. 20 (decisão automatizada). **Nenhuma busca específica foi feita** | Proteção de dados | M (C latente) | B | AT-14, AT-23, AT-26, AT-78, AT-79 | AF-82 | A | B | B |
| AT-53 | Anatel | Órgão regulador | Controle/regulação | Potencial | Numeração (código 111 em 2020, segundo a imprensa); sem alerta sobre spoofing do 0207 (busca de 16/11/2026) | Telecom | M (N, C latente) | B | AT-33, AT-58 | AF-83 | A | B | B |
| AT-54 | MPF, MPT e DPU | Órgão de controle e defesa | Controle/regulação | T | ACP conjunta de 2020 (Auxílio Emergencial) como precedente; sem ação encontrada sobre a URA | Direitos coletivos | M (C latente) | B | AT-14, AT-23, AT-26, AT-03 | AF-68 | A | M | B |
| AT-55 | Poder Judiciário | Poder | Controle/regulação | T | D (caso a caso): bloqueio judicial (B5, segundo S-17); reemissão de parcela por decisão judicial (Res. 957, art. 21, § 2º); condenações | — | A (C, V) | B | AT-26, AT-14, AT-01 | AF-35, AF-69, AF-104 | A | M | M |
| AT-56 | Polícia Federal | Organização pública | Ecossistema externo | T | E (repressão): Farra Brasil 14 (CAIXA Tem); recebe comunicação de indícios da CAIXA (C07) | Repressão | A (C) | B | AT-26, AT-14, AT-59, AT-60, AT-84 | AF-12, AF-56, AF-57 | A | A | A |
| AT-57 | ICOM (intérpretes de Libras) | Organização privada | Bastidores | CAIXA-geral | E: atendimento em Libras por vídeo, "parceiro da CAIXA" [FATO-SN]. Cobertura do seguro-desemprego não verificada | Contrato com a CAIXA | B | B | AT-07, AT-26 | AF-27 | M | M | B |
| AT-58 | Engenharia social contra o cidadão (falsa central, spoofing, phishing) | Ator adverso | Ecossistema externo | CAIXA-geral; SD não verificado | Spoofing de 0800 da CAIXA com roteiro "conta CAIXA Tem bloqueada" (imprensa; os números citados divergem entre 0207 e 0101). Phishing com "seguro-desemprego" (secundário). Sem alerta oficial sobre o 0207 | Roubo de conta e de dados | M (O) | M [HIPÓTESE] | AT-01, AT-06, AT-42, AT-45 | AF-58, AF-59 | M | M | B |
| AT-59 | Fraude de habilitação (empresas de fachada, vínculos fictícios) | Ator adverso | Ecossistema externo | F | Labor Fictus (06/05/2026, imprensa; página do MTE exige login); TCU: "fraudes em contratos de trabalho" (voto do 1114/2025) | Desviar recursos do FAT | M (O) | B | AT-38, AT-40, AT-36, AT-56 | AF-20, AF-57 | A | M | B (relação com a URA) |
| AT-60 | Empregados da CAIXA e de lotéricas cooptados | Ator adverso | Bastidores | T (contas CAIXA Tem) | Viabilizam "o acesso dos criminosos a contas sociais de terceiros" (PF) | Propina | M (O) | B | AT-84, AT-42, AT-44, AT-56 | AF-56 | A | A | B (relação com a URA) |
| AT-61 | Sites de terceiros e blogs "caça-clique" | Ator indireto | Ecossistema externo | T | I (divergente): "0800 substituído pelo 158"; o meio provável de descoberta do canal é [HIPÓTESE] | Audiência | B | B | AT-01, AT-58 | AF-26, AF-31 | A | M | B |
| AT-62 | Sindicatos (trabalhadores, bancários CAIXA, telemarketing) | Ator indireto | Ecossistema externo | T | Greve da CAIXA em set/2026 (imprensa); homologação de rescisão não obrigatória desde 2017 | Direitos da categoria | M (V por greve) | B | AT-26, AT-32, AT-01 | AF-66, AF-67 | A | M | B |
| AT-63 | Vítima de uso indevido do CPF | Pessoa/papel (vulnerável) | Linha de frente | F | Pode descobrir a fraude ou o bloqueio ao consultar [INFERÊNCIA] | Reaver o direito | B | M | AT-28, AT-14, AT-59 | AF-79 | M | B | B |
| AT-64 | Advogados e despachantes | Ator indireto | Ecossistema externo | T | Contestações e casos B5: **[HIPÓTESE, sem fonte]** | Honorários | B | B | AT-01, AT-55 | AF-84 | B | B | B |
| AT-65 | Plataformas de reclamação (Reclame Aqui, consumidor.gov.br) | Ator indireto | Ecossistema externo | T | Evidência de experiência; as reclamações encontradas recaem sobre o MTE e ex-empregadores | Reputação | B | B | AT-01, AT-14, AT-26 | AF-85 | A | M | B |
| AT-66 | MJSP (ENCCLA, Aliança contra fraudes bancárias digitais) | Organização pública | Ecossistema externo | CAIXA-geral | Coordenação antifraude; documentos **não lidos** | Reduzir fraude | B | B | AT-56, AT-50 | AF-86 | M | B | B |
| AT-67 | CCAF (câmara de conciliação federal) | Organização pública | Governança/política | T | Foro de disputas financeiras MTE–CAIXA previsto no contrato (leitura v1) | — | B | B | AT-14, AT-26 | AF-15 | A | M | M |
| AT-68 | MTE – Diretoria de Tecnologia da Informação | Unidade pública | Governança/Retaguarda | T | E: área gestora da Análise de Riscos (D20, 4.24.3) e dos serviços de infraestrutura, incluído o DaaS (API) | Antifraude; infraestrutura | M (O) | B | AT-23, AT-37 | AF-18, AF-100 | A | A | A |
| AT-69 | Unidade julgadora do recurso administrativo (**PENDENTE**) | Unidade pública | Governança/política | F, D | **D**: julga "em única instância" (Res. 957, art. 28), mas a unidade citada ("Secretaria de Trabalho do MTP") não existe no Decreto 12.764/2025 | Prazo e qualidade da decisão | A (V sobre o indeferimento) | B | AT-14, AT-01, AT-41 | AF-07 | M | A | B |
| AT-70 | Agentes locais do Sine (**PENDENTE**: vínculo estadual, municipal ou conveniado) | Pessoa/papel | Linha de frente | F, D | E/I: atendem recurso presencial e orientação; o TCU os inclui no achado de base de conhecimento | — | B (O) | B | AT-20, AT-01 | AF-22, AF-75 | A | M | B |
| AT-71 | Ministério da Pesca e Aquicultura | Organização pública | Governança/Retaguarda | P | E (dependência): emite e mantém o RGP; "desenvolverá atividades que garantam" ao MTE acesso aos dados do RGP (Lei 15.265/2025). Não decide o benefício | Cadastro da pesca | M (O, V de fato via RGP) | B | AT-72, AT-14 | AF-96 | A | A | A |
| AT-72 | Registro Geral da Atividade Pesqueira (RGP) | Sistema/registro | Retaguarda | P | Requisito legal: registro "devidamente atualizado" há pelo menos 1 ano (Lei 10.779, art. 2º, § 2º, I) | — | A (O) | — | AT-71, AT-14, AT-04 | AF-96 | A | A | A |
| AT-73 | Entidades de pesca habilitadas pelo MTE | Organização (sociedade civil) | Ecossistema externo | P | Apoio na revisão de exclusões (Lei 10.779, art. 1º, § 12); voz nas normas (art. 2º, § 15); sanção em caso de fraude (art. 3º, § 1º) | Representar pescadores | B (O) | B | AT-14, AT-04 | AF-96 | A | M | M |
| AT-74 | Fundacentro | Organização pública | Ecossistema externo | P | E: entrevista presencial em cidades selecionadas (página do MTE) | — | B (O) | B | AT-04, AT-14 | AF-96 | A | M | M |
| AT-75 | MDS / CadÚnico | Organização pública e base | Retaguarda | P (exigência legal); demais não verificadas | Requisito de inscrição no CadÚnico (Lei 10.779, art. 1º, § 10); recebe comunicações de ocorrências (Lei 15.399) | — | M (O) | — | AT-14, AT-04 | AF-96, AF-97 | A | A | M |
| AT-76 | Bancos recebedores (conta indicada pelo trabalhador) | Organização privada ou pública | Ecossistema externo | F (demais não verificadas) | E (condicional): crédito "em conta de banco informado pelo próprio trabalhador"; por TED, segundo o FAQ CAIXA [FATO-SN]. Pix: não encontrado | Operar a conta | B (O) | B | AT-26, AT-01 | AF-70 | A | M | M |
| AT-77 | Central CAIXA para deficiência auditiva e de fala (0800 726 2492) | Canal | Linha de frente | CAIXA-geral; SD não verificado | I: "disponível 24 horas por dia, sete dias por semana" [FATO-SN]. Modalidade técnica (TTY ou outra): não verificada | — | B (O) | — | AT-07, AT-26 | AF-27 | M | M | B |
| AT-78 | Encarregado de dados (DPO) da CAIXA, e encarregado separado da CAIXA Cartões | Pessoa/papel | Bastidores | CAIXA-geral | Titular da DE Riscos, contato encarregado.lgpd@caixa.gov.br [FATO-SN]. Política de gravação e de autenticação por CPF na URA: não encontrada | Conformidade LGPD | M (O) | B | AT-26, AT-52, AT-79 | AF-93, AF-94 | M | M | B |
| AT-79 | Encarregado de dados do MTE | Pessoa/papel | Governança | T | Subsecretário de Análise Técnica, designado pela Portaria MTE 908/2024 [FATO-SN]. O MTE é o controlador dos dados do pagamento (C07, 5.3.24.2) | Conformidade LGPD | M (O) | B | AT-14, AT-52, AT-78 | AF-93, AF-94 | M | M | M |
| AT-80 | Pessoa com deficiência visual | Pessoa/papel (vulnerável) | Linha de frente | T | — D/E. Sem evidência específica. Riscos [HIPÓTESE]: tempo do menu e digitação do CPF | Canal acessível | B | M [HIPÓTESE] | AT-28 | — | M | B | B |
| AT-81 | Pessoa com deficiência cognitiva ou intelectual, ou neurodivergente | Pessoa/papel (vulnerável) | Linha de frente | T | — D/E. Sem evidência específica | Compreender menu e mensagens | B | M [HIPÓTESE] | AT-28, AT-10 | — | M | B | B |
| AT-82 | Pessoa com baixo letramento ou analfabetismo | Pessoa/papel (vulnerável) | Linha de frente | T | — D/E. Contexto: 20 mi de não usuários de internet têm até o ensino fundamental; para 47% dos não usuários, falta habilidade. Uso da URA não medido | Ser atendida por voz | B | A [HIPÓTESE] | AT-28, AT-10 | AF-64 | A (grupo) | B | B |
| AT-83 | Empregador público e regimes de vínculo público | Ator indireto | Ecossistema externo | F (a verificar) | **[HIPÓTESE]**: celetistas de estatais estariam cobertos e estatutários não. Não pesquisado em fonte primária. O TCU achou indícios de pagamento a servidores de entes subnacionais | Folha e regularidade | B | B | AT-36, AT-39 | AF-20 | B | B | B |
| AT-84 | Fraude bancária e tomada de conta (organizações criminosas) | Ator adverso | Ecossistema externo | T (contas que recebem a parcela) | Acesso indevido a contas CAIXA Tem; atinge valores do seguro-desemprego (PF, Farra Brasil 14) | Desvio de valores creditados | M (O) | B | AT-60, AT-42, AT-01, AT-56 | AF-56 | A | A | B (com a URA) |
| AT-85 | Agente do Sine cooptado (inserção de dados falsos) | Ator adverso | Bastidores | F | Operação RedeX (GO): **NÃO VERIFICADO em fonte primária** (imprensa) | Propina | M (O) | B | AT-20, AT-36 | AF-57 | B | B | B |
| AT-86 | Auditoria-Fiscal do Trabalho | Órgão público | Ecossistema externo | R | E: verificação do resgate "quando couber" (Res. CODEFAT 467/2005, via agregador; SINAIT) | — | M (C) | B | AT-03, AT-14 | AF-105 | A | M | B |
| AT-87 | Portal de Demandas (SIRCA) | Sistema automatizado | Bastidores | T | E: demandas e documentos MTE ↔ CAIXA; pedidos de devolução, contraordem e cancelamento (C07, 5.3.15.1; 5.3.22) | — | M (O) | — | AT-14, AT-26 | AF-15, AF-87 | A | A | A |
| AT-88 | Speedmais Soluções Ltda | Organização privada | Bastidores | CAIXA-geral | E: contrato CAIXA 07692/2026, atendimento multi-sites e multimeios (vigência a partir de 20/10/2026). **Sem evidência de cobrir o 0800 726 0207** | Contrato | M (O) | B | AT-26, AT-28 (H) | AF-42, AF-43 | A | A | B |

**Lacunas do inventário** (nenhuma "contagem" de atores implica completude):
- contratada atual do atendimento humano do 0207 (AT-32);
- operadora de telecom e plataformas (AT-33);
- operador e horário do 158;
- unidade julgadora do recurso (AT-69);
- vínculo dos agentes do Sine (AT-70);
- encarregado da Dataprev;
- gestor e fiscal do C07 do lado da CAIXA. A unidade executora no PNCP é a CG de Recursos Logísticos do MTE, mas o fiscal técnico não foi identificado.

### Matriz modalidade × canal

Status de evidência em 16/11/2026. "Não verificado" = nenhuma fonte encontrada nem descartada.

| Modalidade | Base legal | Onde requer | Quem habilita | Recurso | Pagamento | 0800 726 0207 em fonte oficial | Central 158 | Notificação digital |
|---|---|---|---|---|---|---|---|---|
| **Formal** | Lei 7.998/1990; Res. 957/2022 [FATO-R] | Portal de Serviços (Dataprev), CTPS Digital, presencial via Facilita ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) | MTE (aferição automática) | gov.br/CTPS Digital, SRTE, SINE; 120 dias | CAIXA: conta indicada (qualquer banco), poupança CAIXA, Poupança Social Digital, cartão cidadão; "não é admitida conta salário ou conjunta" | Sim, para consulta da parcela (página e FAQ CAIXA, 14/11/2026). A página gov.br do MTE não cita o número | Orientação e agendamento | "Poderão" ser exclusivamente digitais, com anuência (art. 8º) |
| **Doméstico** | LC 150/2015 (não reaberta); Res. 957 | Serviço gov.br próprio (HTTP 404 em 16/11/2026) | MTE | gov.br/CTPS Digital ("Formal ou trabalhador Doméstico") | CAIXA, 1 SM [FATO-SN] | **Não verificado** | Não verificado | Idem formal (Res. 957), não verificado na prática |
| **Resgatado** | Lei 7.998, art. 2º-C [secundário]; Res. 1.043/2026 (até 6 parcelas) [imprensa e FATO-R] | gov.br/CTPS Digital [FATO-SN] | MTE; o resgate é comprovado pela fiscalização [secundário] | Não verificado | CAIXA, 1 SM [FATO-SN] | Listado no FAQ CAIXA [FATO-SN]; **função (solicitar ou consultar) não clara** | Não verificado | Não verificado |
| **Pescador artesanal** | Lei 10.779/2003 (red. Leis 15.265/2025 e 15.399/2026); Res. CODEFAT/MTE 1.027/2025 (texto não aberto) | CTPS Digital, Emprega Brasil, posto do MTE ([MTE](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/acoes-e-programas/programas-projetos-acoes-obras-e-atividades/seguro-desemprego-do-pescador-artesanal)) | MTE (defesos desde 1º/11/2025); INSS (defesos até 31/10/2025) | Não verificado (Res. 1.027 não lida; recurso do legado no INSS não confirmado) | "pago ao pescador" (MTE); CAIXA pelo C07; disponível a partir da 2ª terça-feira após o lote | **Não encontrado** | Não consta da página do MTE | Não verificado |
| **Bolsa Qualificação** | Lei 7.998, art. 2º-A (não reaberta) | Não verificado | Não verificado | Não verificado | C07: "Formal com Bolsa Qualificação" | **Não encontrado** | Não verificado | Não verificado |

[INFERÊNCIA]: a única modalidade com evidência, ainda que de fonte única, de uso da URA é o **formal** (S-17). O pagamento pela CAIXA das cinco modalidades se apoia no C07, que é fonte primária. O atendimento pela URA das outras quatro não tem fonte.

---

## 6.3 Fichas dos atores principais

Salvo indicação, as fichas descrevem o arranjo do **trabalhador formal**.

### AT-16 CODEFAT: titular normativo que não toca o cidadão

O conselho tripartite "gere o FAT e delibera" (Lei 7.998, art. 19, caput) (AF-03).

- **DECIDE:**
  - as normas operacionais do programa: Res. 957/2022 [FATO-R], vigente com alterações das Res. 987/2023, 1.027/2025, 1.031/2025 e 1.043/2026 (AF-05);
  - a norma do pescador (Res. 1.027/2025, texto não aberto);
  - os prazos de "processamento e envio ao trabalhador da requisição", com objetivo de 30 dias (art. 19, XIV);
  - as instruções de devolução de parcelas indevidas (art. 19, X).
- **EXECUTA:** nada diretamente. A Secretaria-Executiva é exercida pela SPT (Decreto 12.764, art. 24, VI) e executada pelo DGF (art. 26, II) (AF-02).
- **INFORMA:** nada ao cidadão.
- **Risco que gera:** norma que não acompanha a estrutura do ministério. O art. 28 da Res. 957 atribui o recurso a unidade extinta (AF-07).
- **Fontes:** S-01, S-02, S-03, S-87.

### AT-14 MTE (SPT/DGB): coordena, responde e pede bloqueios

O DGB tem competência para "coordenar as ações relacionadas à habilitação, à concessão e ao pagamento" (Decreto 12.764/2025, Anexo I, art. 25, II) (AF-01).

- **DECIDE:**
  - os atos administrativos do benefício são imputados ao órgão, inclusive o resultado da aferição automática [INFERÊNCIA a partir do art. 4º, § 1º, da Res. 957];
  - suspensão e cancelamento;
  - cautelares "sem a prévia manifestação do interessado" (Res. 957, art. 23, § 4º). A unidade que pratica a cautelar está pendente;
  - pedidos de bloqueio e de desbloqueio à CAIXA, com "total responsabilidade" pelos bloqueios que pede (C07, 5.3.23.8) (AF-12).
- **Recurso:** ver AT-69 (PENDENTE).
- **EXECUTA:**
  - é área gestora do SD Transacional e do BGSD (D20, 4.1.2 e 4.2.2) (AF-16);
  - gere o C07 (lotes, SIRCA). O Secretário da SPT é a instância de recurso da CAIXA contra glosa (C07, 7.39) (AF-102).
- **INFORMA:** gov.br, CTPS Digital, 158 (orientação e agendamento) e Ouvidoria (AF-23, AF-29).
- **Dores:**
  - TCU: duplicidade Empregador Web × eSocial associada a bloqueios e recursos; recursos "demorada e imprevisível"; integração ao eSocial em 180 dias (AF-22);
  - DataLake aberto ao TCU (AF-21).
- **Riscos:** é o titular jurídico das decisões automatizadas (LGPD, art. 20, AF-82) e o controlador dos dados do pagamento (C07, 5.3.24.2) (AF-93).
- **Fontes:** S-01, S-03, S-04, S-05, S-08, S-11, S-12.

### AT-69 Unidade julgadora do recurso: o elo que a norma aponta, mas não nomeia hoje

A Res. 957 manda julgar "em única instância pela Secretaria de Trabalho do Ministério do Trabalho e Previdência" (art. 28) [FATO-R]. O Decreto 12.764/2025 não tem essa unidade nem competência recursal sobre o seguro-desemprego (AF-07). A página gov.br do recurso diz apenas que o serviço é "do Ministério do Trabalho e Emprego" e que a análise é "em regra… em torno de 30 dias" (AF-75).

- **DECIDE:** o recurso, que corrige **registro** e supera óbices dentro das bases (art. 4º, § 2º; art. 27, § 5º). Não reconhece fato não registrado nas bases (art. 27, § 6º) (AF-06).
- **[HIPÓTESE]:** a competência estaria delegada no DGB/SPT. A fonte provável, ainda não lida, é a Portaria MTE consolidada nº 1/2025 (S-91).
- **Fontes:** S-01, S-03, S-12, S-91.

### AT-23 Dataprev: executora por contrato, com efeito decisório mediado por sistema

Empresa pública contratada pelo MTE (Contrato 20/2024, R$ 816.572.163,41, de 06/09/2024 a 06/09/2027) (AF-16).

- **Base jurídica:** finalidade genérica de "processamento de dados através de computação eletrônica" (Lei 6.125/1974, art. 2º). Não há atribuição legal **específica** sobre o seguro-desemprego na Lei 7.998 nem no Decreto 12.764 (AF-04).
- **DECIDE:** nada, em sentido jurídico.
- **[INTERPRETAÇÃO]:** o sistema que ela opera afere os requisitos "de forma automática" (Res. 957, art. 4º, § 1º). O efeito decisório de fato tem, portanto, base normativa, mas o ato continua imputado ao MTE.
- **EXECUTA:**
  - SD Transacional, BGSD, Análise de Riscos, CTPS Digital e Plataforma de Atendimento (esta é SaaS para o MTE, não para a CAIXA) (AF-100);
  - envio semanal dos lotes à CAIXA "até as 06:00 horas da manhã de domingo", com desconto por atraso (D20, 14.1) (AF-11);
  - recebimento do movimento diário liquidado da CAIXA (AF-88).
- **INFORMA:** só pelos sistemas do MTE.
- **Incentivos:** SLA de 98% em regime 15x6, com glosa (AF-17, leitura v1).
- **Dores:** TCU: bases divergentes (BOSD × BGSD); alteração de dados sem registro (AF-20); acesso ao DataLake em 10 dias (AF-21).
- **Fontes:** S-05, S-07, S-67.

### AT-26 CAIXA agente pagador: executa, informa e só cautela

- **Base jurídica:** agente pagador **designado** pela Res. 957, art. 64, § 1º [FATO-R], e pelo Contrato 07/2026 (inexigibilidade 05/2026; item único "Pagamento de Parcelas", R$ 2,25; 170.366.759 parcelas; R$ 383.325.207,75; de 16/04/2026 a 16/04/2031). A lei atribui o pagamento genericamente aos "Bancos Oficiais Federais" (art. 15) (AF-03, AF-08, AF-10).
- **Signatários pela CAIXA:** o Procurador e Superintendente Nacional Benefícios Sociais.
- **DECIDE (só em caráter cautelar e contratual):**
  - bloqueio preventivo, comunicado ao MTE, que pode pedir desbloqueio (C07, 5.3.23.1-3);
  - suspensão dos pagamentos se não houver repasse, "observando o disposto no Decreto nº 8.535" (5.8).
  - Nenhum desses atos decide o direito ao benefício.
- **EXECUTA:**
  - crédito e saque;
  - Poupança Social Digital;
  - batimento CPF, quando o faz ("poderá") (AF-87);
  - fechamento dos lotes e devolução dos não pagos (AF-91);
  - movimento diário liquidado (AF-88);
  - comunicação de indícios à PF (AF-12);
  - atendimento dos bloqueados (5.3.23.5).
- **LGPD:** "OPERADOR" (AF-93).
- **INFORMA:** 0207, apps, rede física. Para concessão e valor, remete ao MTE (FAQ, AF-25).
- **Incentivos:**
  - **até 05/04/2026**, recebia por atendimento URA (item 6 do C11/2021) (AF-89);
  - desde 16/04/2026, só por parcela paga;
  - não ganha a Selic do saldo positivo, que é do FAT; recebe a Selic só sobre saldo negativo (AF-90);
  - tem direito a ressarcimento se for incluída indevidamente no polo passivo (5.3.13.3) (AF-104).
- **Dependências:** os lotes e os dados do MTE. Não responde por inconsistências vindas deles (5.3.6.8) (AF-13).
- **Fontes:** S-03, S-04, S-06, S-13, S-15, S-77.

### AT-27 e AT-28 Telesserviços CAIXA e URA do 0800 726 0207: o canal existe; o miolo é fonte única

- **O que é fato:**
  - A página oficial da CAIXA lista o **0800 726 0207, "Atendimento CAIXA Cidadão"**: atendimento eletrônico 24h por dia, 7 dias por semana; humano de segunda a sexta, 8h–21h, e aos sábados, 10h–16h (lida em 14/11/2026) (AF-24).
  - O FAQ indica o número para consultar a liberação da parcela (AF-25).
  - Até 04/2026, o MTE remunerava um "Atendimento Canal de Telesserviços – URA" dentro do contrato de pagamento (AF-89).
- **Segundo S-17** (painel corporativo URA, 01/10–29/12/2025, extraído em 21/04/2026; sem confirmação independente):
  - menu DTMF linear, mensagens pré-gravadas e CPF digitado (AF-30);
  - transbordo para N1 e N2;
  - 670.685 chamadas, com pico de 46.826 em 15/10/2025; duração média de 49,4 s (AF-32).
- **Conteúdo da resposta:** S-17 diz que a URA fornece "status do benefício, pendências e orientações" e que o SISDE "informa se benefício está liberado, em processamento ou pendente". Na tabela de jornada de elaboração própria, a mesma fonte diz "sem detalhamento de status, motivo ou ação". [INFERÊNCIA]: a URA informa a situação da parcela, mas não o motivo do bloqueio ou do indeferimento. Não há transcrição.
- **DECIDE:** nada.
- **EXECUTA:** roteamento e autosserviço.
- **Riscos e lacunas:**
  - "ausência de callback" é fricção listada por S-17 sem método (AF-37);
  - o abandono é registrado pelo ACD e não foi extraído;
  - fora do horário humano publicado, só há atendimento eletrônico [INFERÊNCIA do AF-24, AF-76];
  - se o Decreto 13.135 incidir (PENDENTE), os parâmetros do art. 14 ao art. 16 seriam a régua; a conformidade não foi verificada (AF-50).
- **AT-27, dono do canal:** [INFERÊNCIA]. Os nomes das unidades vêm de fontes secundárias (AF-46).
- **Fontes:** S-13, S-15, S-17, S-06, S-77.

### AT-29 e AT-30 Operadores N1 e analistas N2: papéis só de fonte única

Segundo S-17:
- o N1 faz triagem com "acesso limitado a sistemas";
- o N2 trata exceções e é "dependente de informações externas (MTE/Dataprev)";
- a CAIXA "não possui autonomia" para os bloqueios B5 (judicial) e B6 (MTE) (AF-33, AF-35).

Nenhum contrato dá à CAIXA acesso ao SD ou ao BGSD: o BGSD é restrito a até 50 usuários designados pelo MTE (D20, 4.2.1). A "consulta indireta" é, portanto, [HIPÓTESE] sobre o meio.

- **DECIDE:** nada.
- **EXECUTA:** consulta.
- **INFORMA:** sim. Segundo S-17, orienta a "procurar o MTE" (AF-38).
- **Vínculo empregatício:** próprio ou terceirizado, não identificado.
- **Fontes:** S-17, S-05.

### AT-32 e AT-88 Terceirizada não identificada e Speedmais: separadas na v2

- **Histórico (imprensa):** Indra (2014, centralizadora de SP) e BS Tecnologia (2019–2021, Brasília) (AF-44).
- **PE 013/5688-2024:** avisos no DOU de 12/01 e 02/02/2024; vencedor não encontrado (AF-45).
- **Speedmais (AT-88):** contrato CAIXA nº 07692/2026 (Licitação CAIXA 0328/2024), R$ 122.036.712,24, 24 meses a partir de 20/10/2026. O objeto é atendimento "multi-sites" e multimeios sobre "produtos, serviços e sistemas sob gestão da CAIXA" (DOU, AF-42). O extrato não cita o 0207, benefícios, lote nem unidade. Ligação com o canal: **[HIPÓTESE] sem evidência** (AF-43).
- **AT-32** continua sendo o papel "terceirizada do 0207", com titular desconhecido. O C07 permite subcontratar "atendimento ao público" (AF-92).
- **DECIDE:** nada sobre o direito.
- **Fontes:** S-79, S-80, S-26, S-27.

### AT-36 e AT-37 SD Transacional/BGSD e Análise de Riscos: onde o "decidir" vira processamento

- **AT-36:** afere os requisitos "de forma automática pelo sistema seguro-desemprego" com dados do CNIS, do FGTS, da GFIP, do eSocial ou de documento judicial (Res. 957, art. 4º, § 1º) (AF-06).
- **AT-37:** contratado para "identificar indícios de fraude, visando evitar a concessão indevida de benefícios e efetuar o bloqueio de pagamentos irregulares" e para "integrar os sistemas transacionais para efetuar tempestivamente o bloqueio" (D20, 4.24.1-2). Área gestora: SE/DTI (AT-68) (AF-18).
- **O que o contrato não diz:** quem autoriza cada bloqueio, nem se ele é automático ou validado por pessoa.
- **Quem responde:** juridicamente, o MTE. A Dataprev responde contratualmente ao MTE [INFERÊNCIA].
- **Riscos:**
  - bloqueio que a URA não explica [HIPÓTESE];
  - LGPD, art. 20 (AF-82).
- **Fontes:** S-03, S-05.

### AT-01 Trabalhador formal: maior público, mediador involuntário

- **Volume:** ~580 a 672 mil **requerimentos**/mês em 2025, base BGSD, via boletim do IJSN (AF-62). Não é comparável às chamadas de S-17.
- **DECIDE:** nada.
- **EXECUTA:** requer o benefício no gov.br, na CTPS Digital ou presencialmente, e não pelo 158. Recorre no gov.br, na CTPS Digital, nas SRTE ou no SINE (AF-23, AF-75).
- **Dores:**
  - **[INTERPRETAÇÃO, corpus S-17 e relatos do Reclame Aqui]:** "ping-pong" entre CAIXA e MTE. S-17: "atendentes orientam o cidadão a buscar o MTE; o MTE redireciona o cidadão à Caixa". Duas das três URLs de relatos citadas por S-17 não se referem à CAIXA (AF-38, AF-99).
  - Recontato no mesmo dia de 12,11% das chamadas, segundo S-17 (AF-32).
- **Notificação:** pode ser exclusivamente digital com anuência (AF-06). Não é regra universal.
- **Fontes:** S-11, S-12, S-17, S-51.

### AT-07 e AT-77 Pessoas surdas ou com deficiência auditiva ou de fala, e a central 0800 726 2492

Três situações distintas, com canais publicados pela CAIXA:
- **Libras:** videochamada com intérprete da ICOM, "parceiro da CAIXA" [FATO-SN].
- **Deficiência auditiva e de fala:** "Central de Atendimento a Clientes portadores de deficiência auditiva e de fala (0800 726 2492) disponível 24 horas por dia, sete dias por semana" [FATO-SN], número confirmado em contrato publicado pelo Senado (AF-27).

Pontos não verificados:
- a modalidade técnica da central (TTY, texto ou outra);
- se ela atende o seguro-desemprego;
- se há alternativa textual à URA do 0207. A barreira do menu falado é **[HIPÓTESE]**.

O Decreto 13.135 exige "acessibilidade, de forma ampla, aos canais do SAC" (art. 10), se incidir (AF-101). DECIDE/EXECUTA: nada.

- **Fontes:** S-16, S-85, S-86, S-66.

### AT-11 Empregador: dispara a jornada e condiciona a aferição

- **EXECUTA:** comunica a dispensa no Empregador Web, com certificado ICP-Brasil (Res. 957, art. 40 [FATO-R], leitura v1), e no eSocial (AF-65).
- **Achado do TCU:** a duplicidade Empregador Web × eSocial obriga o empregador a lançar os mesmos dados duas vezes e está **associada** a "bloqueios no benefício, indeferimentos de solicitações e necessidade de recursos administrativos" (AF-22). O TCU não quantifica a fração dos bloqueios atribuível a isso nem trata da URA.
- **[HIPÓTESE]:** um erro do empregador aparece ao cidadão, na URA, como bloqueio sem explicação.
- **Fontes:** S-08, S-03.

### AT-48 TCU: audita o MTE e o canal digital, não a URA

| Acórdão | Objeto | Achados e determinações | Fonte |
|---|---|---|---|
| **135/2024** (TC 006.464/2022-0, 31/01/2024) | Controles internos do formal, 2018–jun/2022 | **Indícios** em mais de 300 mil solicitações (R$ 147 mi a servidores subnacionais; R$ 544 mil em contratos fraudados) | Notícia oficial |
| **1114/2025** (21/05/2025) | Eixo eSocial | Acesso do TCU ao DataLake em **10 dias** (9.1); ciência ao MTE do dever de fiscalizar o contrato Dataprev (9.2) | Inteiro teor |
| **1621/2026** (TC 015.553/2025-6, 24/06/2026) | Serviço **digital** do formal | Determinação de integração ao eSocial em 180 dias | Notícia oficial |

Os três podem ser consultados em AF-20 a AF-22. Nenhum cita a CAIXA na parte lida.

- **DECIDE:** determinações ao MTE.
- **Inteiros teores** do 135/2024 e do 1621/2026: bloqueados por firewall (L-12).
- **Fontes:** S-07, S-08, S-09.

### AT-04 e as dependências do defeso (AT-22, AT-71 a AT-75)

**Competência pelo período do defeso:**
- Defesos até 31/10/2025: o INSS "recebe, processa e habilita" (Lei 15.399/2026, art. 2º).
- Defesos a partir de 1º/11/2025: o MTE (Lei 10.779, art. 2º, red. Lei 15.265/2025).

**Requisitos legais:**
- RGP "devidamente atualizado" emitido pelo MPA há pelo menos 1 ano;
- notas de venda ou contribuição;
- biometria;
- CadÚnico (AF-96).

**Dependências, sem poder de decidir o benefício:**
- o MPA garante ao MTE o acesso ao RGP;
- entidades de pesca habilitadas apoiam a revisão de exclusões;
- a Fundacentro faz entrevistas presenciais em cidades selecionadas.

**Transição:** de 1º/11/2025 a 31/10/2026 há regime de transição para validação biométrica, e a falta temporária de autenticação de dois fatores não impede protocolo ou pagamento (Lei 15.399, art. 7º) (AF-97).

**Pagamento e URA:** o pagamento pela CAIXA está no C07; a disponibilidade começa na 2ª terça-feira após o lote. **Nenhuma fonte liga o pescador à URA do 0207.**

- **Fontes:** S-68, S-69, S-70, S-72, S-73.

### AT-58, AT-59, AT-60 e AT-84 Adversos: quatro tipologias com evidência desigual

| Tipologia | Ator | Evidência | Momento da jornada | Relação com a URA |
|---|---|---|---|---|
| Fraude de habilitação | AT-59 | Labor Fictus (~1.200 requerimentos, 69 empresas de fachada, R$ 8 mi): **só imprensa**. TCU: "fraudes em contratos de trabalho" (voto do 1114/2025) | Antes do pagamento | [INFERÊNCIA]: o CPF usado indevidamente gera bloqueio ou indeferimento que é consultado depois (AT-63) |
| Fraude bancária e tomada de conta | AT-84 | PF, Farra Brasil 14 (primária) | Depois do crédito | [INFERÊNCIA]: o cidadão percebe o desvio ao consultar o saldo |
| Cooptação de agentes | AT-60 (CAIXA e lotéricas: PF, primária); AT-85 (Sine, RedeX: **não verificado**) | Ver colunas anteriores | Antes ou depois, conforme o agente | Nenhuma demonstrada |
| Engenharia social | AT-58 | Spoofing de 0800 da CAIXA, com roteiro "CAIXA Tem bloqueada": **só imprensa**. Os números citados divergem (0207 × 0101). **Sem alerta oficial da CAIXA ou da Anatel sobre o 0207** | — | Busca de 16/11/2026 nas bases caixa.gov.br, gov.br e anatel.gov.br, termos `golpe "0800 726 0207" falsa central Caixa` e `CAIXA alerta golpe falsa central telefone 0800 seguro-desemprego` |

A tese "a multiplicidade de números facilita a engenharia social" é **[HIPÓTESE]** sem evidência oficial (AF-56 a AF-58).

- **Fontes:** S-81, S-82, S-46, S-48, S-83.

---

## 6.4 Jornada × atores (trabalhador formal)

**Escopo:** trabalhador formal. Para as outras modalidades, ver a matriz em 6.2.

**Confiança da etapa:** A = sustentada por fonte primária; M = primária parcial ou snippet; B = depende de S-17 ou de inferência.

| Etapa | Atores ativos | Sistemas | Pontos de falha conhecidos (rótulo e fonte) | Evidência | Conf. |
|---|---|---|---|---|---|
| **1. Gatilho (demissão)** | AT-11, AT-01, AT-59 (fraude) | AT-38, AT-40 | Duplicidade Empregador Web × eSocial **associada** pelo TCU a bloqueios, indeferimentos e recursos [FATO]; retenção de documentos pelo ex-empregador [RELATO-FONTE, Reclame Aqui] | AF-22, AF-65, AF-85 | A/B |
| **1b. Requerimento e decisão** (fora da URA) | AT-01, AT-14, AT-19, AT-20, AT-21 (só orientação), AT-36, AT-69 (recurso) | AT-41, AT-36, AT-39, AT-40, AT-37 | Aferição automática (art. 4º, § 1º) [FATO-R]. Notificação que "poderá" ser só digital, com anuência (art. 8º) [FATO-R]. Recurso não reconhece fato fora das bases, mas corrige inconsistência de dados (arts. 4º, § 2º; 27, §§ 5º–6º) [FATO-R]. Bloqueio por Análise de Riscos com fluxo de autorização não documentado [AUSÊNCIA] | AF-06, AF-07, AF-18 | M |
| **2. Descoberta do canal** | AT-01, AT-61, AT-58, AT-10 | Busca na web | O gov.br do MTE lista o 158 e não o 0207; a CAIXA lista o 0207 [FATO]. Blog diz que o 0207 "foi substituído" pelo 158 [RELATO-FONTE, contradito pela página oficial] | AF-23–26 | A |
| **3. Ligação** | AT-01, AT-28, AT-33 (telecom, não identificada) | AT-34 | Pico de 46.826 chamadas em 15/10/2025 e às 9h, segundo S-17 [RELATO-FONTE]. Spoofing de 0800 da CAIXA [imprensa; sem caso verificável ligado ao seguro-desemprego] | AF-32, AF-58 | B |
| **4. Menu da URA** | AT-28 | AT-28 | DTMF linear, segundo S-17. Rótulos, níveis e opção humana: **não encontrados**. Conformidade com o art. 16 do Decreto 13.135: não verificável e de aplicabilidade PENDENTE | AF-30, AF-50 | B |
| **5. Autenticação** | AT-28, AT-01, AT-10 | AT-35 | CPF (S-17) × "opção 5" com NIS (blog de data incerta) [RELATO-FONTE em conflito]. Terceiro que digita o CPF [HIPÓTESE]. Política de autenticação e gravação da CAIXA: não encontrada (busca de 16/11/2026) | AF-31, AF-80, AF-94 | B |
| **6. Autosserviço** | AT-28 | AT-35; lotes de AT-23 | Conteúdo contraditório em S-17 ("status, pendências e orientações" × "sem detalhamento de status, motivo ou ação"). Sem transcrição. Integração em tempo real **não documentada** nos contratos; S-17 diz que há consumo de APIs. Fora do horário humano publicado, só atendimento eletrônico [INFERÊNCIA de AF-24] | AF-24, AF-30, AF-41, AF-76 | B |
| **7. Transbordo** | AT-28, AT-34 | ACD/PABX | "30-180 segundos" na coluna "Duração estimada" de elaboração própria de S-17. "Ausência de callback" é fricção listada **sem método**. O abandono **é registrado pelo ACD, mas não foi extraído** (segundo S-17) | AF-37 | B |
| **8. Atendimento humano** | AT-29, AT-30, AT-31, AT-32, AT-43 | AT-35; sistemas do MTE e CNIS (meio de acesso: HIPÓTESE) | Consulta manual sequencial e pedido de dados que já constam do CNIS, segundo S-17. **Retirado na v2:** a "falta de base de conhecimento única", que o TCU constatou nos canais do MTE e da rede Sine, e não na CAIXA | AF-33, AF-34, AF-40 | B |
| **9. Resolução ou encaminhamento** | AT-26, AT-14, AT-18, AT-55, AT-44 | AT-87 (SIRCA, entre MTE e CAIXA) | B6 → "procure o MTE"; B5 → Judiciário, segundo S-17. Recontato no mesmo dia: 81.244 chamadas (12,11%), segundo S-17; S-17 rotula esse número como "ping-pong" sem medir encaminhamentos. **[INTERPRETAÇÃO]:** o encaminhamento entre órgãos é o ponto em que a fronteira decisória aparece ao cidadão | AF-35, AF-38, AF-32, AF-12 | B (S-17) / A (base contratual do atendimento a bloqueados) |
| **10. Pós-atendimento** | AT-45, AT-46, AT-47, AT-69, AT-50, AT-51 (potencial), AT-55, AT-65 | AT-41 | Canais paralelos: SAC; Ouvidoria CAIXA como última instância interna; registro no BC, que não decide o caso; Ouvidoria MTE (Lei 13.460); recurso ao MTE em 120 dias (análise "em torno de 30 dias", gov.br; "demorada e imprevisível", TCU). O regime de cada demanda (benefício × conta) é [INTERPRETAÇÃO] | AF-07, AF-22, AF-52, AF-53, AF-75, AF-95 | A/M |

**Ressalva.** As etapas 3 a 9 dependem de S-17 em tudo o que vai além da existência do número, do horário publicado e do escopo de "consulta de parcela". A v2 não acrescentou nenhuma observação direta do canal (ligação de teste, gravação, transcrição).

---

## 6.5 Relações e fluxos

**Contratual**
- **MTE–CAIXA:**
  - Contrato 07/2026, desde 16/04/2026, com item único por parcela (AF-10).
  - Contrato 11/2021, até 05/04/2026, com seis itens, inclusive "Atendimento Canal de Telesserviços – URA" (AF-89).
  - Disputas financeiras vão à CCAF (AF-15). A glosa contestada sobe ao Secretário da SPT (AF-102).
- **MTE–Dataprev:** Contrato 20/2024 (AF-16).
- **Signatários pela União:** Secretário-Executivo e Diretor de Logística, Orçamento e Contabilidade, "consoante subdelegação" da Portaria MTE 635/2023. No D20, o segundo signatário é o Diretor de Administração, Finanças e Contabilidade, mesma pessoa e mesma portaria.
- **CAIXA–Speedmais:** contrato 07692/2026, de objeto genérico (AF-42).
- **CAIXA–terceirizada do 0207:** não identificada. O C07 admite subcontratar "atendimento ao público" (AF-92).
- **CAIXA–ICOM:** "parceiro" [FATO-SN].

**Dados**
- O eSocial (Serpro), o CNIS, o FGTS e a GFIP alimentam a aferição automática (AF-06, AF-19).
- A Dataprev envia os **lotes semanais** à CAIXA, com SLA até domingo às 6h (AF-11).
- O MTE envia o **arquivo cadastral semanal** (C07, 5.3.3.1(a)).
- A CAIXA envia diariamente à Dataprev o **movimento diário liquidado**, ou seja, os pagamentos realizados. O contrato usa a sigla legada "DATAPREV/SEPRT" (AF-88).
- O MTE devolve relatórios sintéticos e analíticos dos rejeitados (5.3.8.18-19).
- O batimento de CPF com a RFB é **possibilidade** contratual ("poderá"); a forma de acesso não foi documentada (AF-87).
- Pagos e não pagos são informados "diretamente ao sistema informatizado" do MTE (Res. 957, art. 65, § 4º).
- O MTE e a CAIXA trocam demandas pelo **SIRCA** (AT-87).
- No MTE, o BGSD é acessado por até 50 usuários designados (AF-16).
- **Integração em tempo real MTE/Dataprev → CAIXA:** não documentada nos contratos (AF-41, AF-100).
- **Pescador:** o MPA garante ao MTE acesso ao RGP. O MTE comunica ocorrências ao MPA, ao INSS e ao MDS (AF-96, AF-97).
- **LGPD:** o MTE é o controlador e a CAIXA a operadora (AF-93).

**Dinheiro**
- Os recursos do FAT são "transferidos pelo FAT ao agente pagador" e creditados em contas suprimento, 3 dias úteis antes de cada período de pagamento (Res. 957, art. 64; C07, 5.7). O caminho pelo Tesouro e pela UG do FAT **não está documentado**.
- A Selic do saldo positivo é "receita do FAT". A CAIXA recebe Selic só sobre saldo negativo (AF-90).
- Os prazos de devolução dos não pagos aparecem em **dois dispositivos com marcos distintos**:
  - Res. 957: validade de 67 dias contados da disponibilização para saque; fechamento do lote no mesmo prazo; saldo restituído ao FAT até o 1º decêndio do mês seguinte ao vencimento (art. 21; art. 65, §§ 1º e 3º);
  - C07: fechamento até 60 dias "após o vencimento das parcelas"; recursos devolvidos "até dia 10 do mês posterior" (5.3.17.1).
  - A relação entre os dois marcos não está explicitada (AF-91).
  - A parcela devolvida pode ser reemitida em até dois anos, a pedido do trabalhador ou por decisão judicial (art. 21, § 2º).
- O MTE paga à CAIXA a tarifa por parcela. A dotação do C07 é fonte 1000, ação 00M4 (AF-103).
- O MTE paga a Dataprev (AF-16).

**Prestação de contas**
- O MTE responde ao TCU (determinações, AF-20 a AF-22), à CGU e ao Congresso.
- A CAIXA presta contas ao MTE: extratos mensais das contas suprimento (art. 64, § 4º) e IMR (o leiaute do Anexo V não foi publicado, AF-14). Também responde ao BC como banco.

**Reclamação** (canais **paralelos**, não sequenciais)
- SAC CAIXA (canal primário).
- Ouvidoria CAIXA (última instância **interna**; 10 dias úteis; pode receber demanda direta).
- Registro no BC: alimenta a supervisão e "não interfere no seu caso individual".
- Procon e consumidor.gov.br (incidência sobre o benefício PENDENTE).
- Ouvidoria do MTE e Fala.BR (Lei 13.460, 30 dias).
- **Recurso administrativo ao MTE**: é a única via sobre o direito ao benefício (AF-52, AF-53, AF-95).

**Repressão**
- A CAIXA comunica indícios à PF (C07, AF-12). A PF agiu na Farra Brasil 14 (AF-56).
- A inteligência do MTE (CGINT) atuou na Labor Fictus, segundo a imprensa (AF-57).

### Diagrama (certeza por aresta)

**Legenda:**
- `-->` sólida = **documentada** em fonte primária;
- `-.->` com rótulo "INF" = **inferida**;
- `-.->` com rótulo "S17" = **fonte única** (S-17);
- `-.->` com rótulo "H" = **hipótese**.

```mermaid
graph LR
  AT13[AT-13 Congresso] -->|Lei 7.998; Lei 15.399| AT16[AT-16 CODEFAT]
  AT16 -->|Res. 957 - norma| AT14[AT-14 MTE SPT/DGB]
  AT16 -->|gere| AT17[AT-17 FAT/DGF]
  AT15[AT-15 MTE SE + Dir. DLOC signatarios] -->|assina C07 - subdelegacao Port. 635/2023| AT26[AT-26 CAIXA agente pagador]
  AT15 -->|assina D20| AT23[AT-23 Dataprev]
  AT14 -->|gestora SD/BGSD| AT36[AT-36 SD Transacional/BGSD]
  AT14 -->|pede bloqueio/desbloqueio; demandas| AT87[AT-87 SIRCA]
  AT87 --> AT26
  AT68[AT-68 MTE DTI] -->|gestora Analise de Riscos| AT37[AT-37 Analise de Riscos]
  AT23 -->|opera| AT36
  AT23 -->|opera| AT37
  AT37 -.->|INF: integracao p/ bloqueio - autorizacao nao documentada| AT36
  AT39[AT-39 CNIS] -->|afericao automatica| AT36
  AT40[AT-40 eSocial] -->|afericao automatica| AT36
  AT24[AT-24 Serpro] -->|data lake eSocial| AT23
  AT11[AT-11 Empregador] -->|comunica dispensa| AT38[AT-38 Empregador Web]
  AT38 --> AT36
  AT23 -->|lotes semanais - ate dom 6h| AT26
  AT26 -->|movimento diario liquidado| AT23
  AT25[AT-25 RFB base CPF] -.->|INF: batimento - poderá| AT26
  AT17 -->|recursos -> contas suprimento| AT26
  AT26 -->|Selic do saldo + nao pagos| AT17
  AT14 -->|tarifa R$ 2,25/parcela| AT26
  AT26 -->|paga| AT01[AT-01 Trabalhador formal]
  AT26 -->|TED conta indicada| AT76[AT-76 Banco recebedor]
  AT76 --> AT01
  AT26 -.->|INF: canal remunerado no C11 ate 04/2026| AT27[AT-27 Telesservicos CAIXA]
  AT27 -.->|H: contratacao| AT32[AT-32 Terceirizada ?]
  AT26 -->|contrato 07692/2026 multimeios| AT88[AT-88 Speedmais]
  AT88 -.->|H: opera o 0207?| AT28
  AT01 -->|liga 0800 726 0207| AT28[AT-28 URA]
  AT28 -.->|S17: consulta| AT35[AT-35 SISDE/SIISO]
  AT28 -.->|S17: transbordo| AT29[AT-29 Operador N1]
  AT29 -.->|S17| AT30[AT-30 Analista N2]
  AT30 -.->|H: consulta indireta| AT36
  AT29 -.->|S17: procure o MTE| AT14
  AT01 -->|requer/recorre| AT41[AT-41 CTPS Digital/gov.br]
  AT41 --> AT36
  AT69[AT-69 Unidade julgadora ?] -.->|H: delegacao a confirmar| AT14
  AT01 -->|orientacao/agendamento| AT21[AT-21 Central 158]
  AT21 -->|agenda presencial| AT19[AT-19 SRTE]
  AT01 -->|reclama| AT45[AT-45 SAC CAIXA]
  AT01 -->|reclama| AT46[AT-46 Ouvidoria CAIXA]
  AT01 -->|registra - nao decide| AT50[AT-50 BC]
  AT01 -->|manifesta| AT47[AT-47 Ouvidoria MTE]
  AT01 -.->|H: se relacao de consumo| AT51[AT-51 Senacon/Procons]
  AT48[AT-48 TCU] -->|1621: eSocial 180 d| AT14
  AT48 -->|1114: DataLake 10 d| AT23
  AT26 -->|comunica indicios| AT56[AT-56 PF]
  AT55[AT-55 Judiciario] -.->|S17: bloqueio B5| AT26
  AT71[AT-71 MPA] -->|acesso RGP| AT14
  AT22[AT-22 INSS] -->|habilita defesos ate 31/10/2025| AT04[AT-04 Pescador]
  AT60[AT-60 Empregados CAIXA/loterica cooptados] -->|PF: acesso a contas| AT42[AT-42 CAIXA Tem]
  AT58[AT-58 Engenharia social] -.->|INF: imprensa - spoofing 0800 CAIXA| AT01
  AT59[AT-59 Fraude de habilitacao] -.->|INF: imprensa - vinculos ficticios| AT38
```

### Tabela de arestas (fonte, escopo, data, método, status)

| Aresta | Status | Fonte | Escopo | Data da fonte | Método | Observação |
|---|---|---|---|---|---|---|
| AT-15 → AT-26 assina C07 | Documentada | C07/PNCP (S-04) | T | 16/04/2026 | Leitura integral do PDF | Corrige a v1: a DTI **não** assina |
| AT-15 → AT-23 assina D20 | Documentada | D20 (S-05) | T | 06/09/2024 | Leitura integral do PDF | — |
| AT-16 → AT-14 norma | Documentada | Lei 7.998, art. 19 (S-02); Res. 957 (S-03) | T | consulta 16/11/2026 | Planalto; reprodução não oficial | — |
| AT-14 → AT-36 área gestora | Documentada | D20, 4.1.2 e 4.2.2 | T | 06/09/2024 | Leitura integral do PDF | — |
| AT-68 → AT-37 área gestora | Documentada | D20, 4.24.3 | T | 06/09/2024 | Leitura integral do PDF | — |
| AT-37 ⇢ AT-36 bloqueio | Inferida (a capacidade é documentada) | D20, 4.24.1-2 | T | 06/09/2024 | Leitura integral do PDF | O fluxo de autorização **não é documentado** |
| AT-39/AT-40 → AT-36 | Documentada | Res. 957, art. 4º, § 1º | T (Res. 957) | 2022 | Reprodução não oficial | — |
| AT-23 → AT-26 lotes | Documentada | C07, 5.3.6.2; D20, 14.1 | F, P, D, R | 2024; 2026 | Leitura integral do PDF | Arquivo semanal |
| AT-26 → AT-23 movimento liquidado | Documentada | C07, 5.3.8.17 | T | 16/04/2026 | Leitura integral do PDF | Destinatário jurídico: MTE |
| AT-25 ⇢ AT-26 batimento | Inferida (possibilidade contratual) | C07, 5.3.5.1 ("poderá") | T | 16/04/2026 | Leitura integral do PDF | A forma de acesso não foi documentada |
| AT-17 → AT-26 recursos; AT-26 → AT-17 Selic e não pagos | Documentada | Res. 957, arts. 64–65; C07, 5.7–5.12 | T | 2022; 2026 | Reprodução não oficial; PDF | O caminho pelo Tesouro não foi documentado |
| AT-14 → AT-26 tarifa | Documentada | C07, 1.1 e 11.2 | T | 16/04/2026 | Leitura integral do PDF | Fonte 1000 |
| AT-26 → AT-76 → AT-01 | Documentada (gov.br) / FATO-SN (TED) | S-11; S-15 | F | 25/09/2026 | Página aberta; snippet | Pix não encontrado |
| AT-26 ⇢ AT-27 | Inferida | AP7, AP8 (item URA) | URA | 2025–2026 | Leitura integral do PDF | A relação interna da CAIXA não é descrita |
| AT-27 ⇢ AT-32; AT-88 ⇢ AT-28 | Hipótese | Imprensa; DOU | URA | 2014–2026 | Imprensa; extrato | Não há evidência de que a Speedmais cubra o 0207 |
| AT-01 → AT-28 | Documentada | Página CAIXA (S-13) | F (demais não verificadas) | acesso 14/11/2026 | Página aberta (v1) | Em 16/11/2026 houve loop de redirecionamento |
| AT-28 ⇢ AT-35; AT-28 ⇢ AT-29 ⇢ AT-30 | Fonte única | S-17 | URA/F | painel 10–12/2025 | S-17 | Sem confirmação independente |
| AT-30 ⇢ AT-36 | Hipótese | S-17 ("consulta indireta"); D20, 4.2.1 (acesso restrito) | URA | 2026 | S-17; PDF | Nenhum contrato dá esse acesso à CAIXA |
| AT-29 ⇢ AT-14 "procure o MTE" | Fonte única | S-17, Tabela 2 e Tabela 5, seção 1.2.3 | URA/F | 2026 | S-17 | Corrige a v1: o destino **não** é o 158 (S-17 não cita o 158) |
| AT-21 → AT-19 agendamento | Documentada | gov.br, recurso (S-12) | F, D | 25/09/2026 | Página aberta | — |
| AT-01 → AT-45/46/50/47 | Documentada (canais paralelos) | Res. CMN 4.860; gov.br/BC; Lei 13.460 | Conta, cartão / benefício | 2020–2026 | BCB oficial; Planalto | Não é cadeia obrigatória |
| AT-01 ⇢ AT-51 | Hipótese | Decreto 13.135, art. 1º | Potencial | 09/10/2026 | Planalto | Incidência PENDENTE |
| AT-48 → AT-14/AT-23 | Documentada | S-07, S-08 | F | 2025; 2026 | PDF; notícia oficial | — |
| AT-26 → AT-56 | Documentada | C07, cláusula 5.3.23 (leitura v1) | T | 16/04/2026 | Leitura v1 | — |
| AT-55 ⇢ AT-26 B5 | Fonte única | S-17 | URA | 2026 | S-17 | A reemissão judicial (art. 21, § 2º) é documentada |
| AT-71 → AT-14 | Documentada | Lei 10.779, § 4º (red. Lei 15.265) | P | 21/11/2025 | Planalto | — |
| AT-22 → AT-04 | Documentada | Lei 15.399, art. 2º | P (defesos até 31/10/2025) | 04/05/2026 | Planalto | — |
| AT-60 → AT-42 | Documentada | PF, Farra Brasil 14 (S-81) | T | 15/04/2025 | Notícia oficial | Sem relação com a URA |
| AT-58 ⇢ AT-01; AT-59 ⇢ AT-38 | Inferida (imprensa) | S-48; S-46 | CAIXA-geral; F | 2024–2026 | Imprensa | Sem fonte primária |

---

## 6.6 Matriz poder × interesse (avaliação preliminar dos pesquisadores)

**Natureza.** Esta matriz é **juízo de modelagem**, não resultado empírico. Nenhuma fonte mede poder ou interesse.

**Dimensões de poder:**
- **N**, normativo: cria ou altera regra do benefício ou do canal;
- **O**, operacional: opera sistema, dinheiro ou atendimento de que o serviço depende;
- **C**, coercitivo ou sancionador: pode determinar, multar, investigar ou punir;
- **V**, de veto: pode bloquear ou suspender o fluxo, o pagamento ou o direito.

O poder é **A** quando o ator tem pelo menos uma dimensão com efeito direto e documentado sobre o benefício ou o canal; **M** quando o efeito é indireto ou latente; **B** nos demais casos.

**Interesse** é o interesse **no atendimento pela URA**, e não no programa em geral. É **A** se o resultado da URA afeta diretamente os objetivos do ator, **M** se afeta indiretamente e **B** se é periférico.

| Quadrante | Atores | Justificativa por posição |
|---|---|---|
| **Gerenciar de perto** (poder A, interesse A ou M) | AT-26 CAIXA agente pagador (O, V parcial; int. A); AT-14 MTE SPT/DGB (N, O, V; int. M) | A CAIXA opera o canal e responde contratualmente pelo atendimento aos bloqueados (5.3.23.5). O MTE detém a coordenação e os atos que geram a demanda. O interesse do MTE é M porque a URA não é canal dele |
| **Manter satisfeito** (poder A ou M, interesse B): núcleo | AT-16 CODEFAT (N); AT-23 Dataprev (O); AT-15 SE e DLOC (O e V contratual); AT-68 DTI (O); AT-69 unidade julgadora (V); AT-22 INSS (N, O no legado); AT-71 MPA (O, V de fato via RGP); AT-11 empregador (O sobre o dado que alimenta a aferição); AT-48 TCU (C); AT-56 PF (C); AT-50 BC/CMN (N, C); AT-55 Judiciário (C, V); AT-13 Congresso (N, V); AT-24 Serpro e AT-25 RFB (O); AT-33 fornecedores de tecnologia (O, não identificados) | Atores que condicionam o resultado sem acompanhar a URA. A PF foi para cá (na v1 estava em "gerenciar de perto"): tem poder C sobre fraude, mas não há evidência de interesse no atendimento. O TCU tem C, mas os acórdãos lidos não tratam da URA. O empregador tem poder O sobre o dado, mas interesse baixo no canal |
| **Manter satisfeito**: poder M periférico ao canal | AT-17 FAT/DGF (O financeiro); AT-19 SRTE e AT-20 SINE (O presencial); AT-62 sindicatos (V episódico por greve, AF-67); AT-75 MDS/CadÚnico (O, pescador); AT-78 e AT-79 encarregados LGPD (O sobre dados); AT-86 Auditoria-Fiscal (C, resgatado); AT-88 Speedmais (O em contrato genérico) | Poder real fora da URA ou condicionado a modalidade ou evento. Para AT-88, a posição vale só se a hipótese AF-43 for confirmada |
| **Manter satisfeito, com poder latente** | AT-51 Senacon/Procons; AT-52 ANPD; AT-53 Anatel; AT-54 MPF, MPT e DPU; AT-49 CGU | O poder C ou N é **latente**: ação sobre este serviço não encontrada (Senacon, MP) ou não pesquisada (ANPD). Para Senacon e Procons, depende da incidência do Decreto 13.135 (PENDENTE) |
| **Manter informado** (poder B ou M, interesse A ou M) | AT-27 Telesserviços CAIXA (O; int. A; no limite superior de poder, porque é o dono provável do canal [INFERÊNCIA]); AT-01, AT-02, AT-03, AT-06 a AT-10, AT-63, AT-80 a AT-82 (cidadãos e vulneráveis; int. A ou M, vários como [HIPÓTESE]); AT-29 N1, AT-30 N2, AT-31 supervisão, AT-32 terceirizada (O, poder B ou M); AT-45 SAC e AT-46 Ouvidoria CAIXA; AT-47 Ouvidoria MTE | Alto interesse e pouco poder sobre o direito. Operadores e supervisores têm poder operacional sobre a experiência, mas nenhum sobre o resultado do benefício |
| **Monitorar** (poder e interesse B) | AT-04 pescador e AT-05 bolsa qualificação (sem vínculo com a URA em fonte); AT-12; AT-21 158; AT-57 ICOM; AT-61 blogs; AT-64; AT-65; AT-66; AT-67 CCAF; AT-70; AT-73 entidades de pesca; AT-74 Fundacentro; AT-76 bancos recebedores; AT-77 central 2492; AT-83 | Participação periférica ao canal, ou só condicional. O pescador e o beneficiário da BQ têm interesse alto no **benefício**, mas sem evidência de uso da URA, e por isso o interesse **no canal** foi marcado B. A posição muda se a matriz modalidade × canal for confirmada |
| **Adversos** (dentro da matriz, com sinal invertido) | AT-58 engenharia social (O; int. M [HIPÓTESE]); AT-59 fraude de habilitação (O; int. B); AT-60 e AT-85 cooptados (O; int. B); AT-84 fraude bancária (O; int. B) | Têm poder operacional para desviar o fluxo, mas **o interesse deles não é o atendimento**. Só a engenharia social pode ter interesse no canal telefônico, porque imita a central, e isso é [HIPÓTESE] com base em imprensa. Ficam como "monitorar com sinal adverso". Não há evidência de uso da URA como vetor (AF-58) |
| **Sistemas** (condicionantes sem interesse próprio) | Poder O alto: AT-36, AT-37, AT-39, AT-40, AT-72 (RGP). Poder O médio: AT-28, AT-34, AT-35, AT-38, AT-41, AT-42, AT-43, AT-87 | **Incluídos** com poder operacional e **sem eixo de interesse**: interesse é atributo de quem os opera ou governa (AT-23, AT-14, AT-26, AT-68). AT-36 e AT-37 têm efeito decisório mediado (art. 4º, § 1º; D20, 4.24). Ver D-01 |

---

## 6.7 Registro de afirmações

**Legenda da coluna "v2":** = mantida; C = corrigida; R = rebaixada ou relabeled; N = nova; X = retirada como fato.

**Métodos:**
- PDF = leitura integral do PDF;
- PL = Planalto ou BCB, com trechos literais curtos;
- RNO = reprodução não oficial;
- SN = snippet;
- NO = notícia oficial;
- IMP = imprensa;
- S17 = fonte única S-17;
- v1 = leitura de 14/11/2026, não reaberta em 16/11/2026.

**Classes:** FATO, FATO-R, FATO-SN, RELATO-FONTE, INFERÊNCIA, HIPÓTESE, INTERPRETAÇÃO, AUSÊNCIA.

| ID | Afirmação | Classe | Fonte(s) | Data da fonte | Escopo | Método | Conf. | Como poderia ser refutada | v2 |
|---|---|---|---|---|---|---|---|---|---|
| AF-01 | Decreto 12.764/2025, Anexo I, art. 25, II: o DGB/SPT tem competência para "coordenar as ações relacionadas à habilitação, à concessão e ao pagamento de benefícios do Programa do Seguro-Desemprego" | FATO | S-01 | DOU 01/12/2025 | T | PL | A | Decreto posterior que altere a estrutura | C (citação literal; retirada a "integração com o SINE", não reverificada) |
| AF-02 | A SPT exerce a Secretaria-Executiva do CODEFAT (art. 24, VI); o DGF tem a competência de "coordenar e executar as atividades de Secretaria-Executiva" (art. 26, II) | FATO | S-01 | DOU 01/12/2025 | T | PL | A | Texto do decreto | C |
| AF-03 | Lei 7.998: o art. 19 diz que "Compete ao Codefat gerir o FAT e deliberar". O art. 15 diz "Compete aos Bancos Oficiais Federais o pagamento" (redação original; a da MP 905/2019 foi revogada pela MP 955/2020). O art. 19, XIV, dá competência para "fixar prazos para processamento e envio ao trabalhador da requisição", com "objetivo" de 30 dias. A página do Planalto tem dois incisos "XIV" | FATO | S-02 | consulta 16/11/2026 | T | PL | A (remissão) / M (inciso vigente) | Redação vigente diversa no DOU da lei alteradora | C ("objetivo", não "meta") |
| AF-04 | Nas normas examinadas (Lei 7.998, Decreto 12.764/2025, Lei 6.125/1974) não há atribuição **específica** à Dataprev sobre o seguro-desemprego. A Lei 6.125, art. 2º, dá finalidade genérica de "processamento de dados". A atuação no SD decorre de contrato (D20) | FATO + AUSÊNCIA (busca textual "Dataprev" na Lei 7.998: zero ocorrências, 16/11/2026) | S-02, S-01, S-67, S-05 | 1974–2025 | T | PL | A (normas examinadas) / M (outras normas) | Norma ou delegação que atribua função específica | C |
| AF-05 | A Res. CODEFAT 957/2022 está vigente com alterações das Res. 987/2023 (art. 54, art. 59-A), 1.027/2025 (revogou arts. 3º, § 5º, 12, V, e 14, par. único), 1.031/2025 (art. 51) e 1.043/2026 (art. 50). A Res. 1.036/2026 não foi verificada | FATO-R | S-03, S-87 | 21/09/2022; alterações 2023–2026 | Modalidades da Res. 957 | RNO | M | Texto do DOU ou compilação oficial do CODEFAT | C |
| AF-06 | Res. 957, art. 4º, § 1º: os requisitos "serão aferidos de forma automática pelo sistema seguro-desemprego" (CNIS, FGTS, GFIP, eSocial, documento judicial). Art. 8º: as notificações "poderão ser realizadas exclusivamente por meio digital, mediante anuência do segurado". Art. 27, § 5º: as razões ficam "restritas aos requisitos analisados". Art. 27, § 6º: "Não será analisado o mérito" quando o provimento exigir "o reconhecimento de situações de fato não registradas nas bases". Art. 4º, § 2º: "fica assegurado [...] o direito de revisão" quando há inconsistência de dados. Art. 28, § 1º: o indeferimento indica providências e documentos | FATO-R | S-03, S-87 | 2022 | F, D, R, BQ (Res. 957); P não verificado | RNO | M | Texto do DOU; alteração posterior | C (falhas 6 e 31) |
| AF-07 | O recurso é interposto em até 120 dias (art. 27, § 2º) e julgado "em única instância pela Secretaria de Trabalho do Ministério do Trabalho e Previdência" (art. 28). Essa unidade não existe no Decreto 12.764/2025, que não traz competência recursal. A unidade julgadora atual é PENDENTE. **[HIPÓTESE]:** DGB/SPT | FATO-R + AUSÊNCIA + HIPÓTESE | S-03, S-01, S-12, S-91 (não lida) | 2022; 2025; 25/09/2026 | F, D | RNO; PL | M (norma) / B (unidade) | Portaria de delegação ou regimento interno | C |
| AF-08 | Res. 957, art. 64: recursos "transferidos pelo FAT ao agente pagador". § 1º: "A Caixa Econômica Federal é o agente pagador das modalidades". § 2º: a Selic é "receita do FAT". Art. 21: a parcela fica disponível por 67 dias "a contar de sua disponibilização para saque" e depois é devolvida ao FAT. Art. 66, par. único: a tarifa é apurada por documentos pagos no mês | FATO-R | S-03 | 2022 | Modalidades da Res. 957 | RNO | M | Alteração normativa; DOU | C ("único" limitado ao arranjo) |
| AF-09 | Art. 23, § 4º: cautelares "sem a prévia manifestação do interessado", por ato fundamentado, em suspeita de fraude; quem pratica a cautelar: pendente. A compensação de valores indevidos (art. 25 da Res. 957; art. 25-A da Lei 7.998) vem da leitura v1 | FATO-R / FATO (v1) | S-03, S-02 | 2022 | T | RNO; v1 | M | Texto integral | C |
| AF-10 | C07: inexigibilidade 05/2026; **item único** "Pagamento de Parcelas", CATSER 20362, R$ 2,25; 170.366.759 parcelas; R$ 383.325.207,75; vigência de 16/04/2026 a 16/04/2031. Modalidades: Formal com Bolsa Qualificação, Pescador, Doméstico e Resgatado. Pela União assinam o Secretário-Executivo e o Diretor de Logística, Orçamento e Contabilidade (subdelegação da Portaria MTE 635/2023); pela CAIXA, o Superintendente Nacional Benefícios Sociais | FATO | S-04 | 16/04/2026 | T | PDF | A | Termo aditivo | C (signatários) |
| AF-11 | C07: parcelas emitidas pelo sistema do MTE e transmitidas por arquivo (5.3.4.1); "semanalmente, arquivo com lotes" (5.3.6.2); arquivo cadastral semanal (5.3.3.1(a)); retornos (5.3.18–5.3.21). Os anexos de integração são leiautes de arquivo (11.4). "API", "webservice" e "tempo real" não aparecem. D20, 14.1: lotes "semanalmente, até as 06:00 horas da manhã de domingo". Abertura automática da Poupança Social Digital (leitura v1) | FATO | S-04, S-05 | 2024; 2026 | F, P, D, R | PDF | A | Acordo técnico (ACT) ou leiaute com API | C |
| AF-12 | C07, 5.3.23: a CAIXA faz bloqueio preventivo e comunica o MTE, que "poderá, a qualquer tempo, solicitar o não bloqueio ou desbloqueio". 5.3.23.5: "se responsabilizará pelo atendimento a beneficiários que tenham seus benefícios eventualmente bloqueados". 5.3.23.8: "total responsabilidade" do MTE pelos bloqueios que pede. A CAIXA comunica indícios à PF | FATO | S-04 | 16/04/2026 | T | PDF | A | Aditivo | = |
| AF-13 | A CAIXA não responde por pagamento indevido ou atrasado que decorra de inconsistência nas informações do MTE (5.3.6.8) | FATO | S-04 | 16/04/2026 | T | v1 | A | Texto contratual | = (não reverificada) |
| AF-14 | O C07 não tem item nem SLA de atendimento; "URA" e "Telesserviços" não aparecem no texto. Os Anexos I–V do TR **não integram o PDF publicado** (32 páginas, todas com texto). O Anexo V é o "Leiaute do Arquivo Instrumento de Medição de Resultado (IMR)" | FATO + AUSÊNCIA | S-04 | 16/04/2026 | T | PDF | A | Anexos via SEI 19965.202436/2025-28 ou LAI | C ("não publicado", e não "ilegível") |
| AF-15 | Demandas e documentos MTE ↔ CAIXA tramitam pelo Portal de Demandas (SIRCA) (5.3.22). Prazos de 15 dias corridos ou 30 dias úteis e foro na CCAF vêm da leitura v1 | FATO | S-04 | 16/04/2026 | T | PDF; v1 | A | Texto contratual | = |
| AF-16 | D20: R$ 816.572.163,41; de 06/09/2024 a 06/09/2027. Cobre SD Transacional, BGSD (acesso "a pessoas previamente designadas pelo MTE [...] até 50 usuários"), Análise de Riscos, Plataforma de Atendimento e CTPS Digital. Área gestora do SD e do BGSD: SPT/DGB/CG do Seguro-Desemprego, Abono e Identificação Profissional | FATO | S-05 | 06/09/2024 | T | PDF | A | Termo aditivo | = |
| AF-17 | SLA de 98% de disponibilidade para SD e BGSD em regime 15x6 (segunda a sábado, 7h–22h), TMRI de 2h, com glosa | FATO | S-05 | 06/09/2024 | T | v1 | A | ANS revisado | = |
| AF-18 | D20, 4.24.1: a Análise de Riscos permite "identificar indícios de fraude [...] e efetuar o bloqueio de pagamentos irregulares". 4.24.2: "integrar os sistemas transacionais para efetuar tempestivamente o bloqueio". 4.24.3: área gestora SE/DTI. Usa motor de regras e aprendizado de máquina (v1). **O contrato não descreve quem autoriza cada bloqueio** | FATO + AUSÊNCIA | S-05 | 06/09/2024 | T | PDF | A (capacidade) / B (fluxo) | Plano de trabalho ou nota técnica SPT/DTI | C |
| AF-19 | TCU (relatório do 1114/2025): processamento contínuo com bases da Dataprev, encerrado no envio de lotes à CEF; CNIS usado; data lake do eSocial mantido pelo Serpro e transformado pela Dataprev em "eSocial Negócio" | FATO | S-07 | 21/05/2025 | F | PDF | A | Manifestação da Dataprev | = |
| AF-20 | Acórdão 135/2024 (TC 006.464/2022-0; 31/01/2024; 2018–jun/2022): **indícios** em mais de 300 mil solicitações; a notícia oficial destaca R$ 147 mi e R$ 544 mil. O voto do 1114/2025 resume "pagamentos indevidos que ultrapassavam R$ 1 bilhão". A imprensa soma ~R$ 1,9 bi em indícios por tipologia. **Não há conflito demonstrado:** são níveis de agregação diferentes | FATO (NO, voto) + RELATO-FONTE (imprensa) + INFERÊNCIA (compatibilidade) | S-09, S-07, S-10 | 2024; 2025 | F | NO; PDF; IMP | A (indícios) / M (valor consolidado) | Inteiro teor do 135/2024 | C |
| AF-21 | Acórdão 1114/2025 (21/05/2025): auditoria da consistência de dados (eSocial). Item 9.1: acesso do TCU ao DataLake "eSocial Negócio" "no prazo de dez dias". Item 9.2: ciência ao MTE do dever de fiscalizar o contrato Dataprev (art. 23 da Lei 7.998) | FATO | S-07 | 21/05/2025 | F | PDF | A | Monitoramento | C (era "plano em 30 dias") |
| AF-22 | Acórdão 1621/2026 (TC 015.553/2025-6; rel. Bruno Dantas; 24/06/2026): objeto é o serviço **digital** do formal (Emprega Brasil, CTPS Digital, Empregador Web, sistemas do Sine). Duplicidade Empregador Web × eSocial **associada** a bloqueios, indeferimentos e recursos. Recursos "demorada e imprevisível". Falta base de conhecimento aos atendentes, "incluindo os da rede Sine". Integração ao eSocial em 180 dias. **A notícia não cita a CAIXA, o 158 nem o "31,6%"** | FATO | S-08 | notícia de 02/07/2026 | F (canal digital do MTE) | NO (inteiro teor bloqueado) | A (notícia) | Inteiro teor | C |
| AF-23 | gov.br "Solicitar": serviço "do Ministério do Trabalho e Emprego". Canais: Portal de Serviços, CTPS Digital e presencial (Facilita). O 158 aparece como "teleatendimento" para "dúvidas, reclamações ou sugestões". O 0800 726 0207 não aparece | FATO | S-11 | modificada em 25/09/2026 | F | Página aberta | A | Atualização da página | C |
| AF-24 | A página da CAIXA lista o **0800 726 0207, "Atendimento CAIXA Cidadão"**: atendimento eletrônico 24h por dia, 7 dias por semana; humano de segunda a sexta, 8h–21h, e aos sábados, 10h–16h | FATO | S-13 | acesso 14/11/2026 | CAIXA-geral (PIS, benefícios, FGTS) | v1 (em 16/11/2026, loop de redirecionamento) | M-A | Nova leitura; ligação de teste | = |
| AF-25 | O FAQ da CAIXA indica o 0800 726 0207 para consultar a liberação da parcela, remete as dúvidas de concessão e valor ao MTE e qualifica a CAIXA como "Agente Pagador" | FATO / FATO-SN | S-15 | acesso 14/11/2026 | F (FAQ geral) | v1; SN | M | Idem | = |
| AF-26 | Um blog afirma que o 0207 "foi utilizado no passado" e que o atendimento passou ao 158. A afirmação é contradita por AF-24 | RELATO-FONTE (blog) | S-18 | sem data | — | SN | B | — | = |
| AF-27 | Números da CAIXA: Alô CAIXA 4004 0104 / 0800 104 0104 (também usado no WhatsApp); SAC 0800 726 0101; Ouvidoria 0800 725 7474; Denúncias 0800 721 0738; 111. Libras por vídeo via ICOM [FATO-SN]. **Central para deficiência auditiva e de fala, 0800 726 2492, 24h por dia, 7 dias por semana** [FATO-SN], número também presente em contrato publicado pelo Senado. Modalidade TTY e cobertura do seguro-desemprego não verificadas | FATO / FATO-SN | S-13, S-16, S-85, S-86 | 14/11 e 16/11/2026 | CAIXA-geral | v1; SN; PDF (Senado) | A (números) / M (2492) / B (TTY) | Página oficial aberta | C |
| AF-28 | Em 2012 a CAIXA lançou o 0207 (PIS, seguro-desemprego, FGTS, Cartão Social) com 1.500 operadores e expectativa de 250 mil ligações por dia | RELATO-FONTE (imprensa antiga) | S-22, S-23 | 10/2012 | CAIXA-geral | IMP | M | Release da CAIXA | = |
| AF-29 | O 158 é canal de **orientação** ("dúvidas, reclamações ou sugestões") e de **agendamento** do presencial ("deverá ser feito pela central 158"). Nenhuma fonte oficial diz que ele protocola requerimento ou recurso. Horário e operador: não encontrados (página gov.br "Buscar orientação trabalhista" exigiu login em 14/11/2026; blogs divergem) | FATO + AUSÊNCIA | S-11, S-12 | 25/09/2026 | F, D | Página aberta | A (função) / B (horário) | Página oficial do 158 | C |
| AF-30 | Segundo S-17: URA DTMF linear, mensagens pré-gravadas, CPF digitado; "não acessa informações consolidadas em tempo real". Sobre o conteúdo, S-17 é contraditório: "status do benefício, pendências e orientações" (seção 1.1); o SISDE "Informa se benefício está liberado, em processamento ou pendente" (Tabela 5); "sem detalhamento de status, motivo ou ação" (Tabela 2, elaboração própria). Nenhuma transcrição | RELATO-FONTE (S-17) | S-17 | 2026/1 | URA/F | S17 | B | Gravação ou transcrição datada; roteiro FP128 via LAI | C (falha 32) |
| AF-31 | Conflito de identificação na URA: CPF (S-17) × "opção 5" com NIS (blog de data incerta) | RELATO-FONTE | S-17, S-19 | 2026; incerta | URA | S17; SN | B | Ligação de teste | = |
| AF-32 | Segundo S-17 (painel corporativo URA, 01/10–29/12/2025, extraído em 21/04/2026; sem confirmação independente): 670.685 **chamadas**; pico de 46.826 em 15/10/2025; duração média de 49,4 s ("estimativa parcial"); **81.244 chamadas** repetidas pelo mesmo CPF no mesmo dia (contagem declarada), ou 12,11% (taxa derivada; não capta recontato em dias seguintes); custo de R$ 0,0414, atribuído a "comunicação oficial" GEDEM/GEFET. "Até 250 mil chamadas diárias" é afirmação de S-17 **sem fonte nem escopo**. Não há contagem de CPFs distintos. Chamadas **não são comparáveis** a requerimentos (AF-62) nem a atendimentos projetados (AF-89) | RELATO-FONTE (S-17) + INFERÊNCIA (aritmética) | S-17 | 2026/1 | URA/F | S17 | B | Dados oficiais da CAIXA via LAI; dataset de S-17 | C (falha 18) |
| AF-33 | Segundo S-17: N1 (triagem, acesso limitado); N2 ("dependente de informações externas"); técnico do MTE de back-office; Ouvidoria com "atuação reativa"; treinamento e monitoria | RELATO-FONTE (S-17) | S-17 | 2026/1 | URA/F | S17 | B | TR do contrato de atendimento | R |
| AF-34 | Segundo S-17: sequência de consulta SISDE → SIISO → sistemas do MTE → CNIS; SISDE com definição inconsistente; PABX/ACD | RELATO-FONTE (S-17) | S-17 | 2026/1 | URA | S17 | B | Documentação da CAIXA | R |
| AF-35 | Segundo S-17: códigos B1 (CAIXA), B5 (Judiciário) e B6 (MTE); a CAIXA "não possui autonomia" para B5 e B6 | RELATO-FONTE (S-17) | S-17 | 2026/1 | URA | S17 | B | Normativo FP128/FP051; LAI | R |
| AF-36 | B1 corresponde ao bloqueio preventivo do 5.3.23 e B6 ao bloqueio pedido pelo MTE | HIPÓTESE | S-17, S-04 | — | URA | — | B | Tabela oficial de códigos | = |
| AF-37 | Segundo S-17: "ausência de callback" listada como fricção, **sem método**; espera de "30-180 segundos" na coluna "Duração estimada" de elaboração própria; abandono "registrado continuamente pelo ACD [...] mas não é hoje extraído"; FCR proxy de 87,89%, "podendo superestimar". S-17 não relata ligação de teste | RELATO-FONTE (S-17) | S-17 | 2026/1 | URA | S17 | B | Relatórios de ACD; ligação de teste | C (falha 28) |
| AF-38 | Segundo S-17: "atendentes orientam o cidadão a buscar o MTE; o MTE redireciona o cidadão à Caixa" (seção 1.2.3); relatos do Reclame Aqui, sendo que 2 de 3 URLs não se referem à CAIXA. **[INTERPRETAÇÃO]:** "ping-pong" | RELATO-FONTE + INTERPRETAÇÃO | S-17 | 2026/1 | URA/F | S17 | B (prevalência) | Pesquisa com usuários | R |
| AF-39 | Segundo S-17: normativos FP128 e FP051 e repositório "Chat CAIXA" | RELATO-FONTE (S-17) | S-17 | 2026/1 | URA | S17 | B | Confirmação da CAIXA | = |
| AF-40 | Segundo S-17: 7 de 12 dados (58%) violam em algum grau o princípio once-only | RELATO-FONTE (S-17) | S-17 | 2026/1 | URA | S17 | B | Observação de atendimento | R |
| AF-41 | A URA só vê dados já presentes na CAIXA e não tem acesso ao motivo do indeferimento. A ausência de integração em tempo real é **não documentada** nos contratos. S-17 diz que a CAIXA "já consome APIs internas e externas no canal URA" (caso SIISO → SISDE) | HIPÓTESE (com base em FATO contratual e RELATO-FONTE) | S-04, S-05, S-17 | 2024–2026 | URA | PDF; S17 | B | Leiautes dos Anexos I–IV; ACT; Conecta gov.br | C (falha 11) |
| AF-42 | DOU de 28/08/2026: contrato CAIXA nº 07692/2026 (Processo 0971/2024; Licitação CAIXA 0328/2024) com a SPEEDMAIS SOLUÇÕES LTDA (CNPJ 22.148.707/0001-82). Objeto: atendimento "multi-sites", multimeios, sobre "produtos, serviços e sistemas sob gestão da CAIXA". R$ 122.036.712,24; 24 meses a partir de 20/10/2026. Contratante com CNPJ /5614-83 (filial ou unidade de compras, não nomeada) | FATO | S-79 | 28/08/2026 | CAIXA-geral | Extrato DOU | A | Retificação no DOU | C (fonte primária) |
| AF-43 | O contrato da Speedmais cobre o 0800 726 0207 | HIPÓTESE (sem evidência) | S-79 (sem menção ao canal) | — | URA | — | B | Edital ou TR da Licitação 0328/2024; LAI | = (marcação defendida) |
| AF-44 | Histórico de contratadas: Indra (R$ 71 mi em 2 anos, 2014, SP; mais de 1.400 profissionais); BS Tecnologia (Brasília, 2019–2021) | RELATO-FONTE (imprensa antiga) | S-26, S-27 | 2014; 2020 | CAIXA telesserviços | IMP | M | Extratos no DOU | R |
| AF-45 | PE 013/5688-2024 (atendimento multicanal, 12 meses): avisos no DOU de 12/01/2024 e 02/02/2024. Vencedor não encontrado (busca no DOU por "013/5688-2024", 16/11/2026: só avisos). Os números e prazos diferem dos do contrato Speedmais | FATO + AUSÊNCIA | S-80, S-25 | 01–02/2024 | CAIXA-geral | Página DOU | A (aviso) | Portal de licitações da CAIXA | C |
| AF-46 | Unidades da CAIXA: Centralizadora Nacional de Atendimento em Telesserviços, centralizadora de SP, CERATs | RELATO-FONTE (secundárias e cadastros) | S-26, S-27 | vários | CAIXA | IMP | M (existência) / B (dono do 0207) | Organograma oficial | R |
| AF-47 | Em 2024 a CAIXA "estava contratando" contact center SaaS com IA, assistente cognitivo e speech-to-text; fornecedor não identificado | RELATO-FONTE (imprensa especializada) | S-29 | 24/04/2024 | CAIXA-geral | IMP | M | Contrato | R |
| AF-48 | Não há evidência pública de voicebot ou IA na URA do seguro-desemprego até 11/2026 | INFERÊNCIA (+ AUSÊNCIA: "comunicados da CAIXA sobre IA na URA 2025–2026", imprensa e Agência CAIXA de Notícias, 14/11/2026) | S-17, S-30, S-31 | 2026 | URA | IMP | M | Anúncio oficial | = |
| AF-49 | Operadora de telecom, plataforma de URA, ASR/TTS, CRM, gravação e WFM do canal: **não encontrados**. Buscas: imprensa, alertalicitacao, Atlas Público; termos com Embratel, Claro, Oi e Algar Telecom; 14/11/2026. **Não pesquisados:** PNCP, licitacoes.caixa.gov.br | AUSÊNCIA | notas v1 | 14/11/2026 | URA | Busca | — | Contratos no portal da CAIXA | C (busca registrada) |
| AF-50 | Decreto 13.135/2026 (09/10/2026; DOU de 13/10/2026; vigência "vinte dias após a data de sua publicação", ~02/11/2026; revoga o Decreto 11.034/2022). Parâmetros do atendimento telefônico: espera de "até vinte segundos para, no mínimo, 80%" e "até trezentos segundos para as demais" (art. 15, I), salvo norma do regulador (art. 15, § 1º); humano "no período das oito às vinte horas, de forma ininterrupta, sete dias por semana" (art. 14, § 1º); se a chamada for interrompida, "retornar a chamada no prazo de até trezentos segundos" (art. 14, § 3º); no máximo "cinco níveis de atendimento para finalizar a demanda" (art. 16), com informação da opção humana e do retorno no 1º nível (§ 1º) e opção humana e de cancelamento em todos os níveis (§ 2º; art. 15) | FATO | S-66 | 09/10/2026 | Potencial (ver AF-51) | PL (DOU não aberto) | A | Divergência com o texto no DOU | C (texto integral lido) |
| AF-51 | Âmbito: o decreto regula o SAC "nas relações de consumo" (art. 1º). Alcança (I) fornecedores "de produtos e serviços regulados pelo Poder Executivo federal", segundo critérios do regulador, e (II) quem presta serviços financeiros "por meio de plataformas ou outros meios digitais" sob supervisão do BC. Não usa "serviço público" nem "benefício". **A incidência sobre a consulta e o pagamento do benefício está PENDENTE.** Precedente do STJ: não encontrado (termos "Código de Defesa do Consumidor" FGTS Caixa agente operador; stj.jus.br, scon.stj.jus.br, processo.stj.jus.br; 16/11/2026). A Súmula 297 não foi conferida (HTTP 403). **[INTERPRETAÇÃO]:** regime misto por demanda (conta, cartão ou senha × direito ao benefício) | FATO + AUSÊNCIA + INTERPRETAÇÃO | S-66, S-37, S-03, S-94 | 2026 | — | PL; busca | A (texto) / B (incidência) | Manifestação da Senacon ou do BC; precedente | C (falha 1) |
| AF-52 | Lei 13.460/2017: aplica-se à administração direta e indireta (art. 1º, § 1º); protege o "usuário" de "serviço público" (art. 2º, I e II); a ouvidoria encaminha a "decisão administrativa final" em 30 dias prorrogáveis (art. 16); "não afasta" as normas setoriais nem o CDC (art. 1º, § 2º). O Decreto 9.492/2018, art. 2º, II, alcança empresas públicas "incluídas aquelas que explorem atividade econômica". A NT CGU 989/2025 não foi aberta (snippet) | FATO + FATO-SN | S-37, S-74, S-93 | 2017; 2018/2021 | T | PL; SN | A | Orientação da CGU; precedente | C (falha 15) |
| AF-53 | Res. CMN 4.860/2020 (alterada pelas Res. 5.117/2024 e 5.182/2024): a ouvidoria atua "em última instância" sobre demandas não resolvidas nos canais primários (art. 3º, I); o SAC é canal primário (par. único); "excepcionalmente" trata demanda que não passou por eles (art. 6º, § 1º, III, a); responde em até 10 dias úteis (art. 6º, § 2º). Res. CMN 4.949/2021 (relacionamento): só em reprodução | FATO / FATO-R (4.949) | S-75, S-39 | 2020–2024 | CAIXA-geral | PL (BCB); RNO | A / M | Versão consolidada | C |
| AF-54 | Ouvidoria do MTE, 2º semestre de 2025: o seguro-desemprego foi o 3º assunto, com 3.444 manifestações | FATO-SN (PDF não conferido) | S-42 | 2025 | T | SN | M-B | Leitura do PDF | R |
| AF-55 | Ranking de reclamações do BC, 2º tri/2025: a CAIXA aparece em 11º segundo agregador. O índice de 24,82 e as 3.546 reclamações **não foram confirmados** (busca de 16/11/2026; painel do BCB não consultado) | RELATO-FONTE (agregador) | S-43 | 2025 | CAIXA-geral | SN | B | Painel do BCB | R |
| AF-56 | Operação Farra Brasil 14 (PF): 1ª fase em 15/04/2025 (23 mandados, 7 municípios do RJ); a organização "cooptava funcionários da Caixa Econômica e de Lotéricas" para acessar contas sociais no CAIXA Tem; as fraudes "também atingem o FGTS e o Seguro Desemprego". A PF informa, **como contexto**, que a CAIXA ressarciu "cerca de 2 bilhões" em ~749 mil contestações desde abr/2020. 2ª fase em set/2025: 6 prisões [snippet]. "Demissões pela CAIXA": **não verificado** | FATO (NO) + FATO-SN (2ª fase) | S-81, S-82 | 15/04/2025; 09/2025 | T (contas) | NO; SN | A | — | C (R$ 2 bi) |
| AF-57 | Labor Fictus (06/05/2026): ~1.200 requerimentos fraudulentos, 69 empresas de fachada, R$ 8 mi, inteligência do MTE (CGINT), mandados no PR. **Só imprensa**: a página do MTE exige login e o release da PF não foi encontrado (busca "Labor Fictus" Polícia Federal seguro-desemprego, 16/11/2026). RedeX (GO, servidores temporários do Sine): **NÃO VERIFICADO** | RELATO-FONTE (imprensa convergente) | S-46, S-83, S-47 | 06/05/2026; incerta | F | IMP | M (Labor Fictus) / B (RedeX) | Release da PF ou MTE | R |
| AF-58 | Spoofing de 0800 da CAIXA com roteiro "conta CAIXA Tem bloqueada" (imprensa de 2024–2026; os números divergem entre 0207 e 0101). A CAIXA orienta relatar golpe ao SAC 0800 726 0101 e diz não pedir senha por telefone [FATO-SN]. **Nenhum alerta oficial da CAIXA ou da Anatel nem caso verificável que cite o 0207 em golpe ligado ao seguro-desemprego** (buscas `golpe "0800 726 0207" falsa central Caixa`, na web aberta, e `CAIXA alerta golpe falsa central telefone 0800 seguro-desemprego`, em caixa.gov.br, gov.br e anatel.gov.br; 16/11/2026). Alerta oficial da CAIXA (set/2024) sobre golpes envolvendo o **Bolsa Família** | RELATO-FONTE + FATO-SN + AUSÊNCIA | S-48, S-15, S-84 | 2024–2026 | CAIXA-geral | IMP; SN; busca | M (golpe existe) / B (ligação com o SD) | Alerta oficial | C (falha 22) |
| AF-59 | Phishing que usa "seguro-desemprego" e imita gov.br/MTE (secundário). Alerta oficial do eSocial sobre golpe (06/06/2025) | RELATO-FONTE + FATO | S-49, S-64 | 2025 | F | IMP; página | M | Alerta do MTE | R |
| AF-60 | **Defesos até 31/10/2025:** compete ao INSS "receber e processar os requerimentos, habilitar os beneficiários" (Lei 15.399/2026, art. 2º). **Defesos a partir de 1º/11/2025:** "Compete ao Ministério do Trabalho e Emprego (MTE) receber e processar" (Lei 10.779, art. 2º, red. Lei 15.265/2025). O INSS suspendeu os sistemas para os novos requerimentos. A MP 1.323/2025 foi convertida na Lei 15.399, de 04/05/2026. Os 998.706 requerimentos entre 1º/11/2025 e 21/02/2026 vêm da imprensa. **O snippet sem URL foi retirado** | FATO + RELATO-FONTE | S-68, S-69, S-70, S-71, S-72, S-73, S-50 | 2025–2026 | P | PL; página aberta; IMP | A (competência) / M (volume) | Texto dos vetos; DOU | C (falha 8) |
| AF-61 | Para o pescador, a validade começa "a partir da segunda terça-feira" após o lote (C07, 5.3.4.1 e 5.3.6.1). Em jul/2026, a CAIXA pagou R$ 874,5 mi retroativos a 149 mil pescadores (imprensa) | FATO + RELATO-FONTE | S-04, S-50 | 2026 | P | PDF; IMP | A / M | Dados do MTE | R (parte de imprensa) |
| AF-62 | Formal: ~580 a 672 mil **requerimentos**/mês em 2025 e 7,44 mi em 2024, base BGSD, via boletim do IJSN-ES | RELATO-FONTE (técnica, órgão estadual) | S-51 | 2025 | F | PDF | M | Painel do MTE | R |
| AF-63 | 2.772 resgatados em 2025 (Agência Gov). A Res. 1.043/2026 alterou o art. 50 da Res. 957 [FATO-R]. A ampliação do SDTR para até 6 parcelas vem da imprensa; a data de corte diverge entre as fontes | FATO + FATO-R + RELATO-FONTE | S-52, S-53, S-03 | jan/2026; 2026 | R | Página oficial; RNO; IMP | A / M | Texto da Res. 1.043 | R |
| AF-64 | TIC Domicílios 2025 (pessoas de 10 anos ou mais; entrevistas de mar a set/2025): ~28 mi de não usuários (16 mi com 60 anos ou mais; 20 mi com até o ensino fundamental; para 47% falta habilidade); entre usuários de internet, 65% acessam exclusivamente pelo celular (83% em área rural); **39%** dos usuários pelo celular "viram seu pacote de dados esgotar" em 3 meses; 56% usaram o gov.br, 18% para outra pessoa e 12% pediram a outra pessoa. **"77% rural" não encontrado.** É **contexto populacional**, sem cruzamento com beneficiários ou com a URA | FATO (primária do próprio Cetic.br) + AUSÊNCIA | S-54 | publ. 2026 (coleta 2025) | População geral | PDF | A (números) / B (como evidência de ator) | Microdados | C (falha 17) |
| AF-65 | O empregador transmite a dispensa pelo Empregador Web com certificado ICP-Brasil (Res. 957, art. 40) [FATO-R, v1]. O pedido do doméstico exige o CPF do empregador [FATO-SN: página gov.br do doméstico com HTTP 404 em 16/11/2026] | FATO-R + FATO-SN | S-03; snippet gov.br | 2022; 2026 | F; D | RNO; SN | M / B | Integração ao eSocial (AF-22) | R |
| AF-66 | A homologação sindical da rescisão deixou de ser obrigatória (Lei 13.467/2017) | FATO (texto não reaberto) | S-57 | 2017 | F | v1 | M | CLT vigente | = |
| AF-67 | Greve dos empregados da CAIXA desde 10/09/2026; o TST fixou efetivo mínimo de 60% e julgou a greve não abusiva; o MPT pediu mediação | RELATO-FONTE (imprensa) | S-58 | 15/09/2026 | CAIXA-geral | IMP | M | Decisão do TST | R |
| AF-68 | Em 2020, MPF, MPT e DPU ajuizaram ACP contra União, Dataprev e CAIXA (Auxílio Emergencial), com deferimento parcial | FATO (documento judicial, antigo) | S-44 | 2020 | Outro programa | PDF | A | — | = |
| AF-69 | A União foi condenada a indenizar vítima de fraude no saque (JEF/TRF3), e a CAIXA por negar saque com PIS vinculado a outra pessoa. **Datas pendentes** | FATO (notícia judicial; datas não confirmadas) | S-41, S-40 | incerta | F | v1 | M | Inteiro teor | R |
| AF-70 | Pagamento: "Depósito em conta de banco informado pelo próprio trabalhador"; poupança CAIXA; Poupança Social Digital; cartão cidadão para quem não tem conta; "não é admitida conta salário ou conjunta". Crédito por TED em outro banco [FATO-SN]. Pix não encontrado (gov.br e caixa.gov.br, 16/11/2026). Rede: mais de 9 mil CAIXA Aqui e 55 mil terminais (página CAIXA, v1) | FATO + FATO-SN + AUSÊNCIA | S-11, S-14, S-15 | 25/09/2026; 14/11/2026 | F | Página aberta; SN | A / M | Atualização das páginas | C (bancos recebedores) |
| AF-71 | O SAC da CAIXA usa CSAT e metas de resolubilidade; resposta em 7 dias corridos (2024) | RELATO-FONTE (imprensa especializada) | S-29 | 24/04/2024 | CAIXA-geral | IMP | M-B | Relatório da CAIXA | R |
| AF-72 | Textos vigentes ainda usam nomenclatura legada: "Ministério do Trabalho e Previdência" e "Secretaria de Trabalho" (Res. 957); "DATAPREV/SEPRT" (C07 de 2026); "SEPRT" (página da CAIXA) | INFERÊNCIA (com base em FATOS) | S-03, S-04, S-14 | 2022–2026 | T | PDF; RNO | A | — | = |
| AF-73 | Personas "José", "Carla" e "Dona Marlene" (S-17), construídas "a partir das evidências [...] (manifestações em ouvidoria e Reclame Aqui)", que "não substituem pesquisa primária com usuários" | HIPÓTESE ilustrativa | S-17 | 2026/1 | URA | S17 | B | Pesquisa com usuários | = |
| AF-74 | A BS Tecnologia e Serviços estaria "em recuperação judicial" | RELATO-FONTE (snippet) | S-28, S-60 | incerta | — | SN | B | Consulta processual | = |
| AF-75 | Recurso: "no portal de serviços ou no aplicativo da Carteira de Trabalho Digital" ou presencialmente "nas unidades das Superintendências Regionais do Trabalho" (e no SINE). Prazo de "120 dias contados da data da notificação"; análise "em regra… em torno de 30 dias"; agendamento presencial "pela central 158" (ou Facilita) | FATO | S-12 | 25/09/2026 | F, D | Página aberta | A | Atualização | = |
| AF-76 | Fora do horário humano publicado (AF-24), o 0207 oferece só atendimento eletrônico. A existência de callback ou de fila fora do horário não foi verificada. **Não deriva de S-17**, que não trata de horário (busca textual por "horário", "noite", "sábado", "domingo" e "24h" sem ocorrência) | INFERÊNCIA | S-13, S-17 | — | URA | Inferência | M | Ligação de teste fora do horário | X/C (retirada como fato) |
| AF-77 | A CGU teria apontado R$ 149 mi em possíveis pagamentos irregulares (2018) | RELATO-FONTE (agregador antigo) | S-63 | ~2019 | F | IMP | B | Relatório da CGU | = |
| AF-78 | *(reservado, não usado)* | — | — | — | — | — | — | — | — |
| AF-79 | A pessoa cujo CPF foi usado em fraude de habilitação pode descobrir isso ao consultar a URA ou o app | INFERÊNCIA | S-46 | — | F | — | B | Casos documentados | = |
| AF-80 | Familiares ligam no lugar do beneficiário, digitando o CPF dele | HIPÓTESE | S-54 (contexto) | — | URA | — | B | Regra da CAIXA para atendimento a terceiros | = |
| AF-81 | Refugiados podem obter CPF e CTPS e trabalhar formalmente; as barreiras de idioma e documento na URA são hipótese | FATO (organismo internacional) + HIPÓTESE | S-56 | s.d. | F | v1 | M / B | Relatos | = |
| AF-82 | O art. 20 da LGPD garante revisão de decisão automatizada (texto não reverificado). Ação da ANPD sobre o seguro-desemprego: **não pesquisada especificamente** (notas v1: "Nenhuma busca específica foi feita") | FATO + AUSÊNCIA (busca não feita) | S-37b | 2018 | T | v1 | M / — | Busca em anpd.gov.br | C (natureza da ausência) |
| AF-83 | Em 2020 a Anatel liberou o código 111 para a CAIXA (imprensa antiga). Ação da Anatel sobre spoofing do 0207: nenhuma encontrada (ver busca em AF-58) | RELATO-FONTE + AUSÊNCIA | S-27b | 2020; 16/11/2026 | CAIXA-geral | IMP; busca | M / B | Ato da Anatel | C |
| AF-84 | Advogados e despachantes atuam em contestações e em casos B5 | HIPÓTESE (**sem fonte**) | — | — | — | — | B | Busca em tribunais e anúncios | R |
| AF-85 | No Reclame Aqui, as reclamações encontradas recaem sobre o MTE (divergência cadastral) e sobre ex-empregadores, e não nominalmente sobre a URA da CAIXA. Amostra não sistemática | RELATO-FONTE (relato) | S-59 | 2025–2026 | F | Página | B (prevalência) | Busca sistemática | = |
| AF-86 | A ENCCLA 2025 e a Aliança contra Fraudes Bancárias Digitais (MJSP) têm produtos sobre fraude bancária digital; menção ao seguro-desemprego não confirmada (**documentos não lidos**) | RELATO-FONTE (documento não lido) | S-65 | 2025 | — | SN | B | Leitura dos produtos | R |
| AF-87 | C07, 5.3.5.1: o sistema da CAIXA "poderá executar batimentos" com a base CPF da RFB (primeiro nome e data de nascimento). Havendo incompatibilidade ou CPF "CANCELADO POR MULTIPLICIDADE", "NULA" ou "CANCELADA DE OFÍCIO", as parcelas são "devolvidas ao Ministério" (5.3.5.2). A devolução é "automaticamente pelo sistema" ou a pedido do MTE pelo Portal de Demandas (5.3.15.1). A forma de acesso à base não é dita | FATO | S-04 | 16/04/2026 | T | PDF | A | Convênio RFB/Serpro–CAIXA | N |
| AF-88 | C07, 5.3.8.17: "Diariamente, em dias úteis, a CONTRATADA enviará à DATAPREV/SEPRT arquivos de movimento diário liquidado [...] contendo os registros de pagamentos realizados". O MTE devolve relatório sintético (5.3.8.18) e analítico dos rejeitados (5.3.8.19) | FATO | S-04 | 16/04/2026 | T | PDF | A | Leiaute | N |
| AF-89 | Contrato 11/2021 MTE–CAIXA (mesmo objeto; 60 meses; até 05/04/2026). Item 6, "Atendimento Canal Telesserviços - URA": R$ 0,68 × 48.974.350 = R$ 33.302.558,00 (AP7, 4º reajuste, assinado em 08/07/2025); R$ 34.771.788,50, ou R$ 0,71 por unidade, a partir de 16/12/2025 (AP8, assinado em 26/02/2026). 48,97 mi é **projeção** para 60 meses (~816 mil por mês), e não volume observado. A definição de "atendimento" no item: não localizada | FATO + AUSÊNCIA | S-06, S-77, S-78 | 2025–2026 | URA (todas as modalidades do contrato) | PDF | A | Texto do Contrato 11/2021 | N |
| AF-90 | Contas suprimento remuneradas pela Selic; "A remuneração prevista no subitem c será repassada ao CONTRATANTE" (C07, 5.11); a Selic é "receita do FAT" (Res. 957, art. 64, § 2º). A CAIXA recebe Selic sobre "saldo negativo" quando adianta recursos próprios (5.18). Recursos transferidos "com 3 (três) dias úteis de antecedência" (5.7) | FATO + FATO-R | S-04, S-03 | 2022; 2026 | T | PDF; RNO | A | — | N |
| AF-91 | C07, 5.3.17.1: o lote é fechado "até 60 (sessenta) dias após o vencimento das parcelas", que são devolvidas "com a situação de não pagas"; os recursos voltam "até dia 10 do mês posterior ao mês de vencimento do lote". Res. 957, art. 65, § 1º: fechamento em até 67 dias da disponibilização para saque. **A relação entre os marcos não é explicitada.** [INFERÊNCIA]: se "vencimento" for o fim da validade de 67 dias, o fechamento contratual pode chegar a ~127 dias e colidir com o art. 65, § 1º | FATO + FATO-R + INFERÊNCIA | S-04, S-03 | 2022; 2026 | T | PDF; RNO | A (textos) / B (conciliação) | Definição de "vencimento" nos leiautes | N |
| AF-92 | C07, 4.6.1.1: a subcontratação é "limitada aos serviços acessórios como exemplo, serviços jurídicos, cobrança, atendimento ao público, serviços de tecnologia da informação", que "não integram o objeto do contrato" (4.6.1.2) | FATO | S-04 | 16/04/2026 | T | PDF | A | — | N |
| AF-93 | C07, 5.3.24.2: a CAIXA atua como "OPERADOR" e o contratante como "CONTROLADOR" (LGPD), com tratamento "apenas para a finalidade [...] operacionalização de pagamentos" | FATO | S-04 | 16/04/2026 | T | PDF | A | — | N |
| AF-94 | Encarregados LGPD: **CAIXA**, titular da DE Riscos, encarregado.lgpd@caixa.gov.br [FATO-SN]; a CAIXA Cartões tem encarregado separado [FATO-SN]. **MTE**: Subsecretário de Análise Técnica, Portaria MTE 908/2024, encarregadolgpd@trabalho.gov.br [FATO-SN]. Política de gravação, base legal, retenção e autenticação por CPF na URA: **não encontradas** (busca "CAIXA encarregado tratamento dados pessoais LGPD privacidade gravação ligações", em caixa.gov.br e gov.br, 16/11/2026; o aviso de privacidade deu "too many redirects") | FATO-SN + AUSÊNCIA | S-88, S-89, S-90 | 2024–2026 | T / URA | SN; busca | M / — | Página aberta; cláusula do C07 | N |
| AF-95 | Serviço do BC (modificado em 30/01/2026): "O Banco Central não interfere no seu caso individual"; "A resposta à reclamação é dada pelos bancos". A página apenas orienta que se "procure" SAC, ouvidoria ou Procon, sem exigir. Prazo de "10 (dez) dias úteis", com divergência interna ("10 dia(s) corrido(s)") | FATO | S-76 | 30/01/2026 | CAIXA-geral | Página aberta | A | Atualização | N |
| AF-96 | Pescador: RGP "devidamente atualizado", emitido pelo MPA, há pelo menos 1 ano (Lei 10.779, art. 2º, § 2º, I); notas de venda de 6 dos 12 meses anteriores ou contribuição (II); biometria e CadÚnico (art. 1º, § 10); apoio das "entidades de pesca habilitadas pelo Ministério do Trabalho e Emprego" (art. 1º, § 12); o MPA "desenvolverá atividades que garantam" ao MTE acesso ao RGP (red. Lei 15.265). Entrevista presencial pela Fundacentro em cidades selecionadas (página do MTE) | FATO | S-69, S-70, S-73 | 2025–2026 | P | PL; página aberta | A | — | N |
| AF-97 | Lei 15.399/2026: art. 3º (o CODEFAT define transição e validação para defesos desde 1º/11/2025); art. 7º (transição de 1º/11/2025 a 31/10/2026, biometria presencial ou por bases, a falta de 2 fatores não impede protocolo ou pagamento); art. 9º (REAP até 31/12/2026); art. 10 (pagamento excepcional de defesos anteriores a 2026). O MTE comunica ocorrências ao MPA, ao INSS e ao MDS. A lei **não menciona a CAIXA** | FATO | S-68 | 04/05/2026 | P | PL | A | Texto dos vetos | N |
| AF-98 | gov.br "Cadastrar recurso": serviço para as modalidades "Formal ou trabalhador Doméstico". A página do doméstico ("solicitar...empregado-domestico") deu HTTP 404 em 16/11/2026 | FATO + AUSÊNCIA | S-12 | 25/09/2026 | F, D | Página aberta | A | — | N |
| AF-99 | Metadados de S-17: dados de "Painel corporativo de atendimentos URA — Seguro-Desemprego, período 01/10/2025 a 29/12/2025. Extração operacional em 21/04/2026. Dataset anexo", que **não foi publicado**. Figura 2 (jan–mai/2025) só em imagem. Personas baseadas em ouvidoria e Reclame Aqui. Figura de jornada feita "com uso do NotebookLM". 81.244 rotulado como "ping-pong" na Tabela 3 | RELATO-FONTE (sobre a fonte) | S-17 | 2026/1 | URA | S17 | A (o que a fonte diz) | — | N |
| AF-100 | D20: item "DaaS (API) - Dados como Serviço" (18 mi de requisições; R$ 215.050,00), "via tecnologia de Web Services", com gateway e regime 24x7, sob gestão da DTI. **Consumidor não identificado; a CAIXA não é mencionada.** A "Plataforma de Atendimento" é SaaS para o MTE (Área do Cidadão, agendamento, back office) | FATO + AUSÊNCIA | S-05 | 06/09/2024 | T | PDF | A | Plano de trabalho ou ordem de serviço da DTI | N |
| AF-101 | Decreto 13.135/2026: "É obrigatória a acessibilidade, de forma ampla, aos canais do SAC" (art. 10); IA permitida na triagem "desde que assegurada [...] a opção de atendimento em tempo real por pessoa humana" (art. 3º, § 3º); demandas "respondidas no prazo de até sete dias corridos" (art. 21); ao menos um canal eletrônico 24h (art. 12). Não menciona Libras | FATO | S-66 | 09/10/2026 | Potencial | PL | A | DOU | N |
| AF-102 | C07, 7.39: contra glosa julgada improcedente, a CAIXA "poderá recorrer ao Secretário de Proteção ao Trabalhador" em 30 dias | FATO | S-04 | 16/04/2026 | T | PDF | A | — | N |
| AF-103 | Dotação do C07: "Gestão/unidade: 71104; Fonte de recursos: 1000; Programa de trabalho: 0911; Ação: 00M4" (11.2). Contrato 11/2021: UGR 400045; PTRES 89287; ND 339039. A fonte 1000 (Tesouro) **não é identificada como fonte do FAT** | FATO + INFERÊNCIA (classificação da fonte) | S-04, S-78 | 2025–2026 | T | PDF | A / M | Tesouro Gerencial ou SIAFI | N |
| AF-104 | C07, 5.3.13.3: a CAIXA tem "ressarcimento administrativo integral" quando é "incluída indevidamente no polo passivo de ação judicial relacionada ao objeto do contrato" | FATO | S-04 | 16/04/2026 | T | PDF | A | — | N |
| AF-105 | Resgatado: a verificação, "quando couber", cabe à Auditoria-Fiscal do Trabalho (Res. CODEFAT 467/2005, via LegisWeb; artigo do SINAIT) | FATO-R + RELATO-FONTE | S-96 | 2005 | R | RNO | M | Norma vigente do resgatado | N |

---

## 6.8 Lacunas, tensões e decisões em aberto

> **Prioridade da próxima verificação.** Três pontos sustentam conclusões centrais sem confirmação independente. Primeiro, o conteúdo da URA (AF-30 a AF-40), que vem de S-17. Segundo, a unidade julgadora do recurso (AF-07). Terceiro, a incidência do Decreto 13.135 (AF-51). Os itens marcados com ★ exigem **navegador humano** ou **pedido via LAI**, porque as ferramentas automáticas foram bloqueadas ou os documentos não estão publicados.

### Lacunas de informação

| # | Lacuna | Onde provavelmente está a resposta | Acesso |
|---|---|---|---|
| L-01 | Árvore real da URA: teclas, rótulos, níveis, opção humana, autenticação (CPF × NIS) e mensagens transcritas, com data e hora | Ligação de teste documentada; normativos FP128 e FP051; LAI à CAIXA (roteiro da URA) | ★ |
| L-02 | Confirmação independente de volumes, recontato, abandono (extraído do ACD) e FCR; dataset de S-17 | LAI à CAIXA (GEDEM); relatório da Ouvidoria CAIXA | ★ |
| L-03 | Contratada atual do atendimento humano do 0207; se a Licitação CAIXA 0328/2024 tem lotes e se algum cobre o 0207 | **Edital e TR da Licitação CAIXA 0328/2024** em licitacoes.caixa.gov.br (interface dinâmica, não consultada); LAI | ★ |
| L-04 | Telecom, plataforma de URA, ASR/TTS, CRM, gravação e WFM | Portal de licitações da CAIXA; extratos no DOU; PNCP (não pesquisados) | ★ |
| L-05 | **ETP 2/2026** (metodologia do preço de R$ 2,25: incorpora o custo da URA?) e **Anexos I–V do C07** (leiautes; IMR) | **SEI 19965.202436/2025-28** (MTE) ou LAI | ★ |
| L-06 | Integração por API MTE/Dataprev → CAIXA; consumidores do DaaS (D20) | ACT MTE–CAIXA (plano de trabalho não aberto, S-04b); ordem de serviço da DTI; Conecta gov.br; LAI | ★ |
| L-07 | Unidade e servidor que julgam e assinam o recurso hoje | **Portaria de julgamento ou delegação** (Portaria MTE consolidada nº 1/2025, S-91, não lida; Portarias SPT/MTE no DOU) | Leitura pendente |
| L-08 | Incidência do Decreto 13.135 sobre o 0207; critérios do BC/CMN para o art. 1º, par. único, I; nota do MJSP sobre o âmbito | DOU (texto oficial: "socket hang up" em 16/11/2026); nota do MJSP; manifestação da Senacon ou do BC | ★ (DOU) |
| L-09 | Se a URA atende pescador, doméstico, resgatado e BQ; regras de notificação e recurso do pescador (Res. 1.027/2025) | Páginas da CAIXA (loop de redirecionamento); texto da Res. 1.027 no DOU; restante da página do INSS (acima de 100 mil caracteres) | ★ |
| L-10 | Operador e horário oficial do 158 | gov.br "Buscar orientação trabalhista" (exigiu login) | ★ |
| L-11 | Tabela oficial dos códigos B1, B5 e B6 e fluxo de autorização dos bloqueios da Análise de Riscos | Normativo da CAIXA; nota técnica SPT/DTI; LAI | ★ |
| L-12 | **Inteiro teor do Acórdão TCU 1621/2026** (menção ao 158? à CAIXA? "31,6%"?) e **do 135/2024** (valor consolidado); Figura 2 do relatório do 1114/2025 | pesquisa.apps.tcu.gov.br **por navegador humano** (o WAF bloqueou a API em 16/11/2026); relatório da AudBenefícios | ★ |
| L-13 | Regras da CAIXA para atendimento telefônico a terceiros e procuradores | Normativos da CAIXA; LAI | ★ |
| L-14 | Ações de Senacon, ANPD, Anatel, MPF, DPU ou Procons sobre a URA (a busca da ANPD nunca foi feita) | Sites dos órgãos; consumidor.gov.br | Busca pendente |
| L-15 | **Texto oficial da Res. CODEFAT 957/2022 no DOU** (23/09/2022) e das alterações (987, 1.027, 1.031, 1.036, 1.043) | DOU; Portal FAT (compilação) | ★ (DOU) |
| L-16 | Ranking do BC (índice e reclamações da CAIXA); MP 1.323/2025 no Planalto; textos dos vetos (Mensagem 369/2026) | Painel do BCB (SPA); Planalto | Leitura pendente |
| L-17 | Política de gravação de chamadas, base legal, retenção e autenticação por CPF; nome atual do encarregado da CAIXA; encarregado da Dataprev | Aviso de privacidade da CAIXA ("too many redirects"); mensagem inicial da URA; cláusula LGPD do C07 | ★ |
| L-18 | Texto do Contrato 11/2021 (o que contava como "atendimento" no item 6) | gov.br/trabalho-e-emprego (não localizado em 16/11/2026); LAI | ★ |
| L-19 | Forma de acesso da CAIXA à base CPF (convênio RFB ou Serpro) | Convênios; LAI | ★ |
| L-20 | Releases da PF ou do MPF das operações Labor Fictus, Seguro Fake, Sala Azul e RedeX | gov.br/pf, notícias | Busca pendente |
| L-21 | Empregador público: cobertura de celetistas de estatais e exclusão de estatutários | Lei 7.998 e normas correlatas (não pesquisadas) | Busca pendente |
| L-22 | Vínculo e treinamento dos agentes locais do SINE | Convênios MTE–estados e municípios | Busca pendente |

### Tensões e conflitos entre atores

- **T-01. CAIXA × MTE: quem responde ao cidadão.** Pelo contrato, a CAIXA atende os bloqueados (5.3.23.5) e o MTE responde pelos bloqueios que pede (5.3.23.8). Segundo S-17, a CAIXA "não possui autonomia" para os códigos B5 e B6. [INTERPRETAÇÃO], limitada ao corpus contratual e a S-17: a obrigação de atender não vem acompanhada do poder de resolver. A frequência com que isso ocorre não está medida (AF-12, AF-35).
- **T-02. Remuneração × atendimento (pergunta, não tensão comprovada).** Até 05/04/2026 o atendimento URA tinha preço próprio. A partir de 16/04/2026, o preço passou a ser só por parcela (AF-89, AF-10). Se o custo da URA foi incorporado aos R$ 2,25 depende do ETP 2/2026 (L-05). O "atendimento como custo sem receita" é **[HIPÓTESE]**.
- **T-03. Antifraude × acesso.** As cautelares sem manifestação prévia (art. 23, § 4º) e os bloqueios integrados da Análise de Riscos protegem o FAT. [HIPÓTESE]: geram demanda que a URA não explica. O fluxo de autorização não está documentado (AF-09, AF-18).
- **T-04. Autosserviço digital × inclusão.** A notificação pode ser exclusivamente digital **com anuência** (art. 8º), o recurso é digital ou presencial e o 158 só orienta. O contexto populacional é de 28 mi de não usuários de internet. Esse número **não prova** dependência da URA nem ausência de anuência (AF-06, AF-64).
- **T-05. Novo SAC × natureza de serviço público.** Se o Decreto 13.135 incidir, o horário publicado do 0207, sem atendimento humano aos domingos e com sábado das 10h às 16h, seria cotejado com a regra das 8h às 20h todos os dias. A incidência está **PENDENTE**, e nenhuma desconformidade é afirmada (AF-24, AF-50, AF-51).
- **T-06. Dataprev × MTE: governança contratual.** O TCU registrou bases divergentes, alteração de dados sem registro, acesso ao DataLake e o dever de fiscalizar o contrato (AF-20, AF-21).
- **T-07. Norma × estrutura.** A Res. 957 atribui o recurso a unidade extinta, e o C07 de 2026 ainda fala em "DATAPREV/SEPRT" (AF-07, AF-72).
- **T-08. CAIXA × empregados e terceirizados.** Greve em set/2026 (AF-67); passivo da ex-contratada (AF-74).
- **T-09. Confiança no canal × engenharia social.** O spoofing de 0800 da CAIXA é relatado pela imprensa. Não há caso oficial ligado ao 0207 nem ao seguro-desemprego (AF-58).
- **T-10. Fontes oficiais × blogs.** O blog que diz "substituído pelo 158" é contradito pela página da CAIXA (AF-26).
- **T-11. Prazos de devolução: Res. 957 × C07.** São 67 dias desde a disponibilização contra 60 dias após o vencimento, sem conciliação nas fontes (AF-91).
- **Retirada na v2:** a tensão "dados de controle em conflito (R$ 1 bi × R$ 1,9 bi)" (AF-20).

### Decisões de modelagem em aberto

**D-01. Sistemas automatizados são atores ou artefatos?**
- (a) **Atores:** tornam visível o efeito decisório mediado por sistema, agora com base normativa (art. 4º, § 1º; D20, 4.24). O custo é a matriz ganhar atores sem interesse.
- (b) **Artefatos:** o mapa fica limpo, mas perde-se a pergunta "quem autoriza o bloqueio?" (L-11).
- (c) **Híbrido (usado na v2):** os sistemas entram no inventário e na matriz só com poder operacional, sem eixo de interesse.

**D-02. Adversos entram no mapa, e em quantas tipologias?**
- (a) **Quatro tipologias (v2):** separa evidência primária (PF) de imprensa e mostra que nenhuma usa a URA como vetor demonstrado.
- (b) **Um ator "fraude":** simplifica, mas volta a misturar habilitação, conta e cooptação.
- (c) **Registro de riscos:** foca o mapa nos prestadores, mas perde os agentes internos cooptados.

**D-03. Qual é a fronteira do serviço?**
- (a) **Só a URA (etapas 3 a 9):** é o escopo controlável pela CAIXA, mas a maior parte é fonte única.
- (b) **Jornada inteira do formal:** é a opção da v2. O mapa fica sustentado por fontes primárias, mas a URA vira um elo.
- (c) **Todas as modalidades:** exige fechar a matriz modalidade × canal (L-09).

**D-04. Operador terceirizado e operador próprio são o mesmo ator?**
- (a) **Um só "N1":** é simples, mas oculta o vínculo contratual (C07, 4.6.1.1).
- (b) **Dois atores:** é mais fiel ao modelo de subcontratação, mas hoje não há evidência de quem é quem (L-03).

**D-05. A CAIXA é um ator ou vários?**
- (a) **Um:** reforça "CAIXA paga e atende".
- (b) **Vários (v2):** AT-26, AT-27, AT-44, AT-45, AT-46, AT-77, AT-78. Mostra que a mudança de remuneração afeta o agente pagador, enquanto a operação do canal fica com outra unidade.

**D-06. O MTE é um ator ou vários?**
- (a) **Um:** fica claro quem decide.
- (b) **Vários (v2):** SPT/DGB, SE e DLOC (signatários), DTI, unidade julgadora PENDENTE, SRTE, 158, Ouvidoria, encarregado LGPD. Corrige o erro de signatário da v1 e isola a lacuna do recurso.

**D-07. Os dados de S-17 entram como base ou como hipótese?**
- (a) **Base:** dá detalhe, mas o mapa desmorona se S-17 for refutado.
- (b) **Hipótese:** é robusto, mas a caixa-preta fica vazia.
- (c) **"Segundo S-17" com teto de confiança B (v2):** mantém o detalhe e explicita a dependência.

**D-08. Vulneráveis por condição ou por barreira?**
- (a) **Condição (v2):** idoso, surdo, visual, cognitivo, baixo letramento, migrante, rural. É reconhecível, mas há sobreposições.
- (b) **Barreira:** sem voz, sem leitura, sem internet, sem documento. É mais precisa para o canal, mas exige evidência que hoje não existe.

**D-09. Modalidades como atores distintos?**
- (a) **Sim (v2):** com a matriz modalidade × canal. Mostra que só o formal tem evidência de uso da URA.
- (b) **Um beneficiário com atributos:** é mais simples, mas o resgatado e o pescador somem.

**D-10. Regime normativo de referência do atendimento?**
- (a) **SAC/CDC:** coloca a Senacon e os Procons no centro, mas a incidência está pendente.
- (b) **Lei 13.460:** coloca as ouvidorias e a CGU no centro.
- (c) **Misto por demanda [INTERPRETAÇÃO da v2]:** benefício segue a Lei 13.460 e a Res. 957; conta e cartão seguem as normas CMN/BC e o CDC. É o mais fiel, mas também o mais complexo.

**D-11. O FAT é ator ou recurso?**
- (a) **Ator (v2, AT-17):** dá visibilidade ao fluxo de dinheiro e à Selic.
- (b) **Recurso do CODEFAT e do DGF:** evita personificar um fundo. Atenção: a tarifa sai da fonte 1000 (AF-103).

**D-12. Órgãos sem ação encontrada entram no mapa?**
- (a) **Sim, como poder latente (v2).**
- (b) **Só os que agiram.** Isso exclui a ANPD, que, de fato, nunca foi pesquisada.

**D-13. Eventos datados entram no mapa?** Exemplos: Speedmais a partir de 20/10/2026; eSocial até ~12/2026; transição do defeso até 31/10/2026; fim do item URA em 04/2026.
- (a) **Entram:** o mapa fica dinâmico.
- (b) **Ficam fora:** o mapa vira uma foto que fica obsoleta.

**D-14. O empregador fica em "manter satisfeito" ou em "manter informado"?**
- (a) **Por poder operacional sobre o dado (v2):** "manter satisfeito".
- (b) **Por papel percebido:** "manter informado". Muda a leitura de onde nascem os bloqueios.

**D-15. Como representar a Dataprev?**
- (a) **Só executa:** é a forma jurídica.
- (b) **Executora com efeito decisório mediado (v2, [INTERPRETAÇÃO]):** apoiada no art. 4º, § 1º. Muda a cadeia de responsabilização prevista na LGPD, art. 20.

**D-16. Como tratar normas lidas só em reprodução não oficial?**
- (a) **Como fato, com rótulo [FATO-R] e confiança no máximo M (v2).**
- (b) **Como pendente até a leitura no DOU.** O mapa perde a base de AF-05 a AF-09 e de AF-90.

**D-17. Atores sem evidência específica (deficiência visual ou cognitiva, empregador público) entram no mapa?**
- (a) **Entram, marcados como HIPÓTESE (v2):** evitam o falso "idoso cobre tudo".
- (b) **Ficam fora:** o mapa só tem o que é evidenciado, mas reproduz o viés da ausência de pesquisa.

**D-18. O "atendimento" da URA mede chamadas, CPFs ou demandas?**
- (a) **Chamadas (S-17).**
- (b) **Atendimentos contratuais (C11).**
- (c) **Requerimentos (BGSD).**
- Cada unidade muda a escala do problema. A v2 não converte uma na outra.

---

## 6.9 Fontes consultadas

**Tipos:**
- **oficial primária** (norma em Planalto ou BCB; página oficial aberta);
- **reprodução não oficial** (de norma);
- **controle** (TCU, PF, judicial);
- **compras** (contrato, apostilamento, extrato oficial);
- **acadêmica/técnica**;
- **imprensa**;
- **agregador**;
- **snippet** (página oficial conhecida só por resultado de busca);
- **relato**.

As datas de acesso são de 14/11/2026 (v1) ou 16/11/2026 (v2).

1. **S-01** — Decreto 12.764/2025, estrutura regimental do MTE. Planalto. https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2025/Decreto/D12764.htm — DOU 01/12/2025 — oficial primária
2. **S-02** — Lei 7.998/1990 (compilada). Planalto. https://www.planalto.gov.br/ccivil_03/leis/l7998.htm — consulta em 16/11/2026 — oficial primária (Planalto "não substitui o DOU"; dois incisos "XIV")
3. **S-03** — Res. CODEFAT 957/2022 e alterações. LegisWeb. https://www.legisweb.com.br/legislacao/?id=436595 (alterações: ?id=486736; ?id=488145) — 2022–2026 — **reprodução não oficial**
4. **S-04** — Termo de Contrato 07/2026 MTE–CAIXA (com TR 1/2026 e ficha PNCP). MTE. https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/072026completo.pdf ; PNCP: https://pncp.gov.br/app/contratos/23612685000122/2026/000012 — 16/04/2026 — compras. Não aberto (S-04b): https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/acordos-de-cooperacao-tecnica/caixa_plano_de_trabalho.pdf
5. **S-05** — Termo de Contrato 20/2024 MTE–Dataprev (TR 40/2024 e anexos). MTE. https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/pdf/202024completo.pdf — 06/09/2024 — compras
6. **S-06** — 7º Termo de Apostilamento ao Contrato 11/2021 MTE–CAIXA (AP7). MTE. https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/SEI_5967939_Termo_de_Apostilamento.pdf — 08/07/2025 — compras
7. **S-07** — Acórdão 1114/2025-Plenário, TC 008.443/2024-6 (inteiro teor). TCU. https://portal.tcu.gov.br/data/files/F4/F3/05/69/EB4F6910E5B0C269F18818A8/008.443-2024-6-BD%20-%20Auditoria_abono%20salarial_seguro%20desemprego%20_1_ — 21/05/2025 — controle
8. **S-08** — "Tribunal avalia serviço digital de seguro-desemprego para trabalhadores formais" (Acórdão 1621/2026). TCU. https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais — 02/07/2026 — controle (notícia oficial; inteiro teor bloqueado). Inteiro teor: https://pesquisa.apps.tcu.gov.br/documento/acordao-completo/%2A/NUMACORDAO%253A1621%2520ANOACORDAO%253A2026/DTRELEVANCIA%2520desc%252C%2520NUMACORDAOINT%2520desc%252C%2520COPIACOLEGIADO%2520desc/0 (não lido)
9. **S-09** — "Inconsistências no seguro-desemprego causaram prejuízo à administração pública" (Acórdão 135/2024). TCU. https://portal.tcu.gov.br/imprensa/noticias/inconsistencias-no-seguro-desemprego-causaram-prejuizo-a-administracao-publica — 2024 — controle (notícia oficial)
10. **S-10** — "Seguro-desemprego: TCU encontra irregularidades em R$ 1,9 bilhão pago" (Agência O Globo). Folha PE. https://www.folhape.com.br/economia/seguro-desemprego-tcu-encontra-irregularidades-em-r-19-bilhao-pago/314709/ — 01/02/2024 — imprensa
11. **S-11** — Solicitar o Seguro-Desemprego. gov.br. https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego — modificada em 25/09/2026 — oficial primária
12. **S-12** — Cadastrar recurso relativo ao seguro-desemprego. gov.br. https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego — modificada em 25/09/2026 — oficial primária
13. **S-13** — Telefones da CAIXA. CAIXA. https://www.caixa.gov.br/atendimento/Paginas/default.aspx — acesso em 14/11/2026 — oficial primária (loop de redirecionamento em 16/11/2026)
14. **S-14** — Seguro-Desemprego. CAIXA. https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/Paginas/default.aspx — acesso em 14/11/2026 — oficial primária (v1) / snippet (v2)
15. **S-15** — Seguro-Desemprego: perguntas frequentes. CAIXA. https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx — 14/11/2026 (v1) e 16/11/2026 — oficial primária (v1) / **snippet** (v2)
16. **S-16** — Atendimento em Libras. CAIXA. https://www.caixa.gov.br/atendimento/libras/Paginas/default.aspx — **snippet**
17. **S-17** — "Diagnóstico e Redesenho do Serviço de Atendimento do Seguro-Desemprego via URA da Caixa". Trabalho final de disciplina de mestrado (IDP, "Transformação Digital no Governo"). https://alexlopespereira.github.io/idp_governodigital/trabalho_final/seguro-desemprego-ura-caixa.pdf — 2026/1; dados do painel de 01/10–29/12/2025, extraídos em 21/04/2026 — **acadêmica, fonte única, sem revisão por pares; dataset não publicado**
18. **S-18** — "0800 do seguro desemprego: como falar com o INSS". Cidesp. https://cidesp.com.br/conteudo/0800-do-seguro-desemprego-como-falar-com-o-inss — sem data — relato (blog)
19. **S-19** — Consulta seguro-desemprego. Jornal Contábil. https://jornalcontabil.com.br/noticia/consulta-seguro-desemprego-saiba-como-fazer/ — incerta — relato (blog)
20. **S-20** — meutudo (blog). https://meutudo.com.br/blog/consulta-seguro-desemprego/ ; https://meutudo.com.br/blog/telefone-da-caixa-economica-federal/ — 03/11/2023 — relato (blog)
21. **S-21** — Cartão Cidadão. Serasa. https://www.serasa.com.br/blog/cartao-cidadao/ — incerta — relato (blog)
22. **S-22** — "0800 726 0207 é o novo atendimento da Caixa ao cidadão". Infonet. https://infonet.com.br/noticias/economia/0800-726-0207-e-o-novo-atendimento-da-caixa-ao-cidadao/ — 18/10/2012 — imprensa (antiga)
23. **S-23** — "Caixa cria 0800 para tirar dúvidas sobre benefícios". STIMEPA/Gazeta Online. https://stimepa.org.br/caixa-cria-0800-para-tirar-duvidas-sobre-beneficios-como-pis-e-fgts/ — 02/10/2012 — imprensa (antiga)
24. **S-24** — "Caixa assina contratos para serviços de atendimento". Atlas Público. https://atlaspublico.com.br/noticias/caixa-assina-contratos-para-servicos-de-atendimento-e-83212 — 28/08/2026 — **agregador** (substituído por S-79)
25. **S-25** — Aviso do PE 013/5688-2024. alertalicitacao. https://alertalicitacao.com.br/!licitacao/DOU-ddfeb6ac986f6066be89 — 01/2024 — agregador (primária: S-80)
26. **S-26** — "Caixa fecha contrato de outsourcing de R$ 71 milhões com Indra". IT Forum. https://itforum.com.br/caixa-economica-federal-fecha-contrato-de-outsourcing-de-r-71-milhoes-com-indra/ — 29/12/2014 — imprensa especializada (antiga)
27. **S-27** — "Call center que atende Caixa adota medidas de segurança". Metrópoles. https://www.metropoles.com/brasil/covid-19-call-center-que-atende-caixa-adota-medidas-de-seguranca — 25/03/2020 — imprensa. S-27b: https://www.dci.com.br/economia/telefone-do-auxilio-emergencial/127973/ — 2020 — imprensa
28. **S-28** — Licitação 54522, detalhamento. Senado. https://www6g.senado.leg.br/transparencia/licitacoes-e-contratos/licitacoes/54522/detalhamento/56465 — incerta — snippet
29. **S-29** — "Caixa Econômica Federal: dados retroalimentando processos". Consumidor Moderno. https://consumidormoderno.com.br/revista/caixa-economica-federal-dados-retroalimentando-processos/ — 24/04/2024 — imprensa especializada
30. **S-30** — CAIXA, Genesys e IA para gerentes. Consumidor Moderno. https://consumidormoderno.com.br/caixa-genesys-ia-orquestracao-gerente-cliente/ — 28/09/2026 — imprensa especializada
31. **S-31** — Entrevista sobre IA na CAIXA. Correio Braziliense. https://edicao.correiobraziliense.com.br/correiobraziliense/2026/01/12/171068/pdf/A07-ECO-1201-DIG.pdf — 12/01/2026 — imprensa (snippet)
32. **S-32** — Decreto 11.034/2022 (SAC, revogado). Planalto. https://www.planalto.gov.br/ccivil_03/_Ato2019-2022/2022/Decreto/D11034.htm — oficial primária
33. **S-33** — Decreto 13.135/2026. Atlas Público. https://atlaspublico.com.br/regulacao/dou/decreto-n-13-135-de-9-de-outubro-de-2026-843116 — **agregador** (substituído por S-66). Ver também Mattos Filho: https://www.mattosfilho.com.br/unico/novo-decreto-sac/ — imprensa especializada
34. **S-34** — Brasil de Fato, novas regras do SAC. https://www.brasildefato.com.br/2026/11/02/novas-regras-do-sac-entram-em-vigor-com-exigencia-de-atendimento-humano/ — 02/11/2026 — imprensa
35. **S-35** — Teletime, decreto de atendimento. https://teletime.com.br/13/10/2026/decreto-atendimento/ — 13/10/2026 — imprensa especializada
36. **S-36** — Migalhas, novo decreto do SAC. https://www.migalhas.com.br/depeso/466876/novo-decreto-do-sac-automacao-admitida-e-atendimento-humano — 2026 — imprensa especializada
37. **S-37** — Lei 13.460/2017. Planalto. https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2017/lei/l13460.htm — oficial primária. S-37b, LGPD: https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm — oficial primária (texto não reverificado)
38. **S-38** — Res. CMN 4.860/2020 e 5.182/2024 em reprodução. Compliasset / LegisWeb. https://www.compliasset.com/?p=10689 ; https://www.legisweb.com.br/legislacao/?id=467879 — reprodução não oficial (primária: S-75)
39. **S-39** — Res. CMN 4.949/2021. Legismap. https://legismap.com.br/leis-e-normas/resolucao-cmn-n-4-949-de-30-09-2021 — reprodução não oficial
40. **S-40** — CDC e agente operador (FGTS/PIS). TRF3 e Sedep. https://web.trf3.jus.br/acordaos/Acordao/BuscarDocumentoPje/362846590 ; https://www.sedep.com.br/?p=123260 ; https://www.sedep.com.br/?p=72947 — datas não extraídas — controle (judicial) / agregador (Sedep)
41. **S-41** — "União deve indenizar vítima de fraude no saque de seguro-desemprego". TRF3. https://web.trf3.jus.br/noticias/Noticiar/ExibirNoticia/422970-uniao-deve-indenizar-vitima-de-fraude-no-saque-de — incerta — controle (notícia judicial)
42. **S-42** — Relatório semestral da Ouvidoria do MTE. https://www.gov.br/trabalho-e-emprego/pt-br/canais_atendimento/ouvidoria/relatorios/relatorio-semestral_atualizado.pdf — 2025 — **snippet** (PDF não conferido)
43. **S-43** — Ranking de reclamações, 2º tri/2025. Passageiro de Primeira. https://passageirodeprimeira.com/ranking-bancos-mais-reclamacoes-2o-trimestre-2025/ — 2025 — **agregador**
44. **S-44** — ACP do Auxílio Emergencial (JFSE). ENFAM. https://www.enfam.jus.br/wp-content/uploads/backup_covid/2020/06/Previd.-e-outros-A%c3%a7%c3%a3o-Civil-P%c3%bablica.-Corre%c3%a7%c3%a3o-crit%c3%a9rios-de-concess%c3%a3o-e-modos-de-solicita%c3%a7%c3%a3o-do-aux%c3%adlio-emergencial.-Deferimento-parcial.-JFSE.pdf — 2020 — controle (judicial)
45. **S-45** — Farra Brasil 14 na imprensa. Portal Tela; Jovem Pan. https://www.portaltela.com/noticias/politica/2025/04/22/policia-federal-desmantela-esquema-de-fraude-bilionaria-envolvendo-fgts-e-caixa-economica-federal/ ; https://jovempan.com.br/brasil/pf-desarticula-organizacao-que-cometia-fraudes-via-aplicativo-da-caixa/ — 22/04/2025 — imprensa (primária: S-81)
46. **S-46** — Operação Labor Fictus. SBT News; Portal Tela. https://sbtnews.sbt.com.br/noticia/brasil/operacao-da-pf-mira-fraude-milionaria-no-seguro-desemprego-em-sao-paulo-e-parana ; https://www.portaltela.com/noticias/politica/2026/05/06/pf-investiga-fraude-milionaria-no-seguro-desemprego-em-sp-e-pr/ — 06/05/2026 — imprensa
47. **S-47** — Operações Seguro Fake, Sala Azul e RedeX. DOL; Correio Braziliense. https://dol.com.br/noticias/brasil/noticia-407767-operacao-investiga-fraudes-no-seguro-desemprego.html ; https://blogs.correiobraziliense.com.br/servidor/seguro-desemprego-fraudes-em-dois-estados/amp/ — incertas — imprensa
48. **S-48** — Golpe de falsa central e spoofing. Diário do Comércio; Canaltech; Diário do Litoral; Olhar Digital. https://diariodocomercio.com.br/mix/novo-golpe-usa-numero-oficial-do-caixa-tem-para-invadir-contas-e-roubar-dinheiro-dos-usuarios/ ; https://canaltech.com.br/seguranca/golpistas-enganam-usuarios-do-caixa-tem-com-ligacoes-falsas-de-bloqueio-da-conta/ ; https://www.diariodolitoral.com.br/cotidiano/novo-golpe-no-aplicativo-da-caixa-usa-numero-oficial-do-banco-para-enganar-vitimas-e-esvaziar-contas-em-poucos-minutos/ ; https://olhardigital.com.br/2024/03/17/seguranca/golpe-do-0800-como-funciona-fraude-da-falsa-central/ — 2024–2026 — imprensa
49. **S-49** — "Golpe do seguro-desemprego se espalha". Monitor do Mercado. https://monitordomercado.com.br/noticias/265595-golpe-do-seguro-desemprego-se-espalha-e-preocupa-beneficiarios-no-brasil/ — 2025–2026 — imprensa
50. **S-50** — Seguro-defeso na imprensa. COAD; Canal Rural; LegisWeb notícia. https://coad.com.br/home/noticias-detalhe/136213/seguro-defeso-tera-prazos-ampliados-para-requerimento-ate-junho-de-2026 ; https://www.canalrural.com.br/politica/seguro-defeso-retroativo-comeca-a-ser-pago-a-pescadores-artesanais/ ; https://www.legisweb.com.br/noticia/?id=33575 — 2025–2026 — imprensa (primárias: S-68 a S-73)
51. **S-51** — Boletim do seguro-desemprego (base BGSD/MTE). IJSN-ES. https://ijsn.es.gov.br/Media/IJSN/PublicacoesAnexos/boletins/Seguro_desemprego/Seguro%20Desemprego%20-%20Setembro%20de%202025.pdf — 2025 — técnica (órgão estadual)
52. **S-52** — "Governo resgata 2.772 trabalhadores em 2025". Agência Gov. https://agenciagov.ebc.com.br/noticias/202601/governo-do-brasil-resgata-2-772-trabalhadores-em-acoes-de-combate-ao-trabalho-analogo-a-escravidao-em-2025 — jan/2026 — oficial primária
53. **S-53** — Resgatado com até 6 parcelas. Contábeis. https://www.contabeis.com.br/noticias/79185/seguro-desemprego-de-trabalhador-resgatado-passa-a-ter-ate-6-parcelas/ — 2026 — imprensa
54. **S-54** — TIC Domicílios 2025, Resumo Executivo. Cetic.br/NIC.br. https://www.cetic.br/media/docs/publicacoes/2/pt-br/20260511173151/tic_domicilios_2025_resumoexecutivo%20pt.pdf — publicado em 2026 (coleta de mar a set/2025) — técnica (primária dos próprios dados)
55. **S-55** — TIC Domicílios na imprensa. Convergência Digital; DPL News. https://convergenciadigital.com.br/mercado/tic-domicilios-desigualdade-no-acesso-a-internet-cai-mas-lacunas-entre-as-classes-e-gritante/ ; https://dplnews.com/metade-dos-brasileiros-conectados-ja-usa-ia/ — dez/2025 — imprensa (**substituída por S-54**)
56. **S-56** — Perguntas frequentes sobre trabalho e renda. ACNUR. https://help.unhcr.org/brazil/trabalho-e-renda/perguntas-frequentes-sobre-trabalho-e-renda/ — s.d. — oficial (organismo internacional)
57. **S-57** — Lei 13.467/2017. Planalto. https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2017/lei/l13467.htm — oficial primária (não reaberta)
58. **S-58** — Greve na CAIXA. O Povo; SBT News. https://www.opovo.com.br/noticias/economia/2026/09/15/funcionarios-da-caixa-estao-em-greve-saiba-como-ser-atendido.html ; https://sbtnews.sbt.com.br/noticia/brasil/greve-na-caixa-chega-ao-14-dia-saiba-os-proximos-passos — 09/2026 — imprensa
59. **S-59** — Reclame Aqui (MTE; ex-empregador). https://www.reclameaqui.com.br/ministerio-do-trabalho-e-emprego/divergencia-cadastro-emprega-brasil_108227746/ ; https://www.reclameaqui.com.br/santa-joana-hospital-e-maternidade/ex-funcionaria-relata-descaso-e-negligencia-do-rh-por-erro-no-seguro-desemprego_DmdK6mdPca2Rj4as/ — 2025–2026 — relato
60. **S-60** — BS Tecnologia e Serviços. Escavador. https://www.escavador.com/nomes/bs-tecnologia-e-servicos-ltda-2cacfc596a — 2026 — agregador judicial
61. **S-61** — Resposta da Speedmais. Business & Human Rights Resource Centre. https://media.business-humanrights.org/media/documents/files/documents/Speedmais_response.pdf — 06/2020 — relato (empresa)
62. **S-62** — "Seguro-desemprego: tire dúvidas sobre como pedir". Agência Brasil. https://agenciabrasil.ebc.com.br/economia/noticia/2020-11/agencia-brasil-explica-como-pedir-o-seguro-desemprego — 16/11/2020 — imprensa (antiga)
63. **S-63** — "CGU diz que R$ 149 milhões em seguro-desemprego podem ter sido pagos de forma irregular". EuQueroInvestir. https://euqueroinvestir.com/educacao-financeira/cgu-diz-que-r-149-milhoes-em-seguro-desemprego-podem-ter-sido-pagos-de-forma-irregular — ~2019 — agregador
64. **S-64** — Alerta de golpe. eSocial (gov.br). https://www.gov.br/esocial/pt-br/noticias/alerta-de-golpe — 06/06/2025 — oficial primária
65. **S-65** — ENCCLA 2025, Ação 1, Produto 1. MJSP. https://www.gov.br/mj/pt-br/assuntos/sua-protecao/lavagem-de-dinheiro/enccla/acoes-enccla/arquivos-enccla-2025/e2025a01-acao-1-enccla-2025-produto-1.pdf — 2025 — oficial (**não lido**)
66. **S-66** — Decreto 13.135/2026 (novo SAC). Planalto. https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2026/Decreto/D13135.htm — 09/10/2026; DOU 13/10/2026 — oficial primária (DOU não aberto: https://www.in.gov.br/web/dou/-/decreto-n-13.135-de-9-de-outubro-de-2026-737787837). Nota do MJSP, não aberta: https://www.gov.br/mj/pt-br/assuntos/noticias/novo-decreto-do-sac-amplia-protecao-ao-consumidor-e-estabelece-regras-de-atendimento
67. **S-67** — Lei 6.125/1974 (Dataprev). Planalto. https://www.planalto.gov.br/ccivil_03/leis/l6125.htm — oficial primária
68. **S-68** — Lei 15.399/2026 (conversão da MP 1.323/2025). Planalto. https://planalto.gov.br/ccivil_03/_ato2023-2026/2026/lei/L15399.htm — 04/05/2026 — oficial primária
69. **S-69** — Lei 10.779/2003 (consolidada). Planalto. https://www.planalto.gov.br/ccivil_03/leis/2003/l10.779.htm — oficial primária
70. **S-70** — Lei 15.265/2025. Planalto. https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2025/lei/L15265.htm — 21/11/2025 — oficial primária
71. **S-71** — MP 1.323/2025: tramitação. Congresso Nacional. https://www.congressonacional.leg.br/web/atividade/materias/-/materia/171467 — 2026 — oficial primária
72. **S-72** — Seguro-Defeso. INSS. https://www.gov.br/inss/pt-br/servicos/seguro-defeso — sem data visível (lida até cerca de 100 mil caracteres) — oficial primária
73. **S-73** — Seguro-Desemprego do Pescador Artesanal. MTE. https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/acoes-e-programas/programas-projetos-acoes-obras-e-atividades/seguro-desemprego-do-pescador-artesanal — sem data visível — oficial primária
74. **S-74** — Decreto 9.492/2018 (red. Decreto 10.890/2021). Planalto. https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/decreto/D9492.htm — oficial primária
75. **S-75** — Res. CMN 4.860/2020 (consolidada). BCB. https://www.bcb.gov.br/api/conteudo/app/normativos/exibenormativo?p1=Resolu%C3%A7%C3%A3o%20CMN&p2=4860 — oficial primária
76. **S-76** — Registrar reclamação contra instituição supervisionada pelo BC. gov.br. https://www.gov.br/pt-br/servicos/registrar-reclamacao-contra-instituicao-supervisionada-pelo-banco-central — modificada em 30/01/2026 — oficial primária. Relacionado, não aberto: https://bcb.gov.br/Nor/relcidfin/docs/art10_uso_das_reclamacoes.pdf (snippet)
77. **S-77** — 8º Termo de Apostilamento ao Contrato 11/2021 (AP8). MTE. https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/8Termo_de_Apostilamento.pdf — 26/02/2026 — compras
78. **S-78** — 5º Termo de Apostilamento ao Contrato 11/2021 (AP5). MTE. https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/SEI_4730488_Termo_de_Apostilamento.pdf — 2025 — compras
79. **S-79** — Extratos de Contratos (CAIXA–Speedmais, 07692/2026). DOU, Seção 3, p. 72. https://www.in.gov.br/web/dou/-/extratos-de-contratos-728405991 — 28/08/2026 — compras (oficial). Busca no DOU por "SPEEDMAIS": https://www.in.gov.br/consulta/-/buscar/dou?q=%22speedmais%22&s=todos&exactDate=ano&sortType=0
80. **S-80** — Avisos de licitação, PE 013/5688-2024. DOU. https://www.in.gov.br/web/dou/-/avisos-de-licitacoes-537138461 ; https://www.in.gov.br/web/dou/-/avisos-de-licitacoes-541049427 — 12/01 e 02/02/2024 — compras (oficial)
81. **S-81** — "PF deflagra operação contra fraudes no aplicativo CAIXA TEM no RJ" (Farra Brasil 14, 1ª fase). PF. https://www.gov.br/pf/pt-br/assuntos/noticias/2025/04/pf-deflagra-contra-fraudes-no-aplicativo-caixa-tem-no-rj — 15/04/2025 — controle (release oficial)
82. **S-82** — Farra Brasil 14, 2ª fase. PF. https://www.gov.br/pf/pt-br/assuntos/noticias/2025/09/pf-deflagra-a-2a-fase-da-operacao-farra-brasil-14-na-regiao-metropolitana-do-rio-de-janeiro — 09/2025 — **snippet**
83. **S-83** — "Força tarefa desarticula organização criminosa que fraudava o Seguro-Desemprego". MTE. https://www.gov.br/trabalho-e-emprego/pt-br/noticias-e-conteudo/2026/maio/forca-tarefa-desarticula-organizacao-criminosa-que-fraudava-o-seguro-desemprego — 05/2026 — oficial (**exige login; não lida**)
84. **S-84** — Alerta de golpes envolvendo o Bolsa Família. CAIXA Notícias. https://caixanoticias.caixa.gov.br/Paginas/Not%C3%ADcias/2024/09-SETEMBRO/CAIXA-alerta-para-golpes-por-SMS-e-redes-sociais-envolvendo-Bolsa-Familia.aspx — 09/2024 — oficial primária. CAIXA Segurança: https://www.caixa.gov.br/seguranca/Paginas/default.aspx — snippet
85. **S-85** — Acessibilidade. CAIXA. https://www.caixa.gov.br/acessibilidade/Paginas/default.aspx — **snippet** (loop de redirecionamento em 16/11/2026). Secundário: ABC do ABC, https://abcdoabc.com.br/caixa-atendimento-libras-canais-fisicos/ — sem data — imprensa. Divergente: Mobills, https://www.mobills.com.br/blog/bancos/telefone-caixa-economica-federal/ — agregador ("0800 882 2492", provável erro)
86. **S-86** — Contrato da CAIXA publicado pelo Senado (lista o 0800 726 2492, o 0800 726 0101 e o 0800 725 7474). https://www6g.senado.gov.br/transparencia/licitacoes-e-contratos/contratos/download/100004417201931 — compras (oficial)
87. **S-87** — Res. CODEFAT 957/2022. Normas Legais. https://www.normaslegais.com.br/legislacao/resolucao-codefat-957-2022.htm — **reprodução não oficial**
88. **S-88** — Privacidade. CAIXA. https://www.caixa.gov.br/privacidade/Paginas/default.aspx — **snippet**. Aviso de privacidade ("too many redirects"): https://www.caixa.gov.br/privacidade/aviso-de-privacidade/Paginas/default.aspx
89. **S-89** — Tratamento de Dados Pessoais. MTE. https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/tratamento-de-dados-pessoais — **snippet**. Página antiga, superada: https://www.gov.br/trabalho-e-previdencia/pt-br/canais_atendimento/encarregado-pelo-tratamento-de-dados-pessoais
90. **S-90** — Privacy statement. CAIXA Cartões. https://www.caixacartoes.caixa.gov.br/en/privacy-statement/ — **snippet**
91. **S-91** — Portaria MTE consolidada nº 1/2025 (compilada em 20/01/2026). MTE. https://www.gov.br/trabalho-e-emprego/pt-br/assuntos/legislacao/portarias-1/portarias-vigentes-3/PDFPortariaMTEConsolidadan1de17dedezembrode2025compiladaem20.01.2026.pdf — oficial (**não lida**)
92. **S-92** — PDL 569/2026. Congresso Nacional. https://www.congressonacional.leg.br/materias/materias-bicamerais/-/ver/pdl-569-2026 — 2026 — oficial primária (snippet)
93. **S-93** — Nota Técnica nº 989/2025/CGOUV/DOUV/OGU. CGU. https://www.gov.br/ouvidorias/pt-br/ouvidorias/sisouv/avaliacao-das-ouvidorias/monitoramento-das-recomendacoes/fluxos-internos/nota-tecnica-no-989.pdf/@@display-file/file — oficial (**não aberta; snippet**). Portaria Normativa CGU 116/2024 (não aberta): https://www.gov.br/ouvidorias/pt-br/central-de-conteudos/legislacao/arquivos/portarias/portaria-normativa-cgu-no-116-consolidada.pdf/@@display-file/file
94. **S-94** — STJ: Súmula 608, https://scon.stj.jus.br/SCON/sumstj/doc.jsp?sumula=608 ; notícia de 2016 sobre previdência fechada, https://www.stj.jus.br/sites/portalp/Paginas/Comunicacao/Noticias-antigas/2016/2016-01-27_19-46_CDC-nao-se-aplica-as-relacoes-juridicas-com-entidades-fechadas-de-previdencia-privada.aspx ; AgInt no AREsp 2.427.658/RS, https://scon.stj.jus.br/SCON/GetInteiroTeorDoAcordao?num_registro=202302719940&dt_publicacao=23%2F05%2F2024 ; Súmula 297 (HTTP 403), https://scon.stj.jus.br/SCON/sumstj/doc.jsp?sumula=297 — controle (judicial; casos **análogos**, não sobre o seguro-desemprego)
95. **S-95** — Aviso 50/GP-TCU à Câmara. https://www2.camara.leg.br/atividade-legislativa/comissoes/comissoes-permanentes/cssf/arquivos/12-02-2024-aviso-50-gp-tcu — 12/02/2024 — controle (**snippet**)
96. **S-96** — Res. CODEFAT 467/2005 (resgatado). LegisWeb. https://www.legisweb.com.br/legislacao/?id=102087 — reprodução não oficial. SINAIT: https://sinait.org.br/acervo/artigos/o-beneficio-do-seguro-desemprego-para-o-trabalhador-resgatado-da-condicao-analoga-a-de-escravo/download — acadêmica/técnica (entidade sindical)

---

### Checklist da seção 7 (com ressalvas)

- [x] **Cada ator tem evidência ou está marcado como HIPÓTESE ou PENDENTE.** AT-64 e AT-83 são HIPÓTESE. AT-69 e AT-70 são PENDENTE. AT-80 e AT-81 não têm evidência específica e estão declarados como tal.
- [x] **A fronteira gestor / processador / agente pagador está explícita em cinco camadas** (6.1, 6.3). A unidade julgadora do recurso está **PENDENTE**.
- [x] **Atores invisíveis cobertos:** sistemas, fornecedores, terceirizadas, controle, adversos (quatro tipologias), proteção de dados. Vários estão **não identificados por nome** (AT-32, AT-33).
- [x] **Vulneráveis como atores distintos:** AT-06 a AT-10, AT-63, AT-80 a AT-82.
- [x] **Nada inventado:** nenhum nome de empresa, contrato, telefone ou sistema. Os itens não encontrados trazem termos, bases e data quando as notas registram a busca. Quando a busca não foi feita, isso está dito (AF-82; L-14).
- [x] **Registro de afirmações:** AF-01 a AF-105, com AF-78 reservado.
- [x] **Seção 6.8:** 18 decisões de modelagem.
- [x] **Nenhuma solução ou redesenho proposto.** A proposta de S-17 não integra o mapa.
- [ ] **Suficiência da evidência: NÃO declarada.** O conteúdo da URA, a contratada do canal, a unidade julgadora e a incidência do novo SAC seguem dependentes das lacunas L-01, L-03, L-07, L-08 e L-12.

---

## Conclusão

A verificação em fonte primária estreitou o mapa. O mapa da v1 dizia "MTE decide, Dataprev processa, CAIXA paga e atende". A v2 mostra uma cadeia mais longa e com elos vazios.

**A decisão está repartida em cinco camadas:**
- norma do CODEFAT;
- coordenação do DGB;
- aferição automática por sistema;
- julgamento de recurso por unidade não identificada;
- bloqueio cautelar contratual da CAIXA.

A interface mais exposta ao cidadão, a URA, é justamente a que tem menos documentação primária. Os contratos documentam bem o dinheiro e os arquivos. Não documentam o atendimento: o item que remunerava a URA saiu do contrato em abril de 2026, sem que se saiba, pelas fontes públicas, para onde foi o custo.

**Para quem usar o mapa, isso tem três consequências:**
- **Responsabilização:** quem "decide" sobre um bloqueio que o cidadão consulta na URA é uma pergunta sobre o fluxo de autorização entre a Análise de Riscos, o MTE e a CAIXA. Esse fluxo não está escrito em nenhum documento lido (L-11).
- **Unidade de medida:** chamadas, atendimentos contratuais e requerimentos medem coisas diferentes. Nenhuma conclusão de escala deve atravessar essas unidades sem dados oficiais (D-18).
- **Próximo ganho de confiança:** não virá de mais buscas na web aberta. Virá de quatro ações humanas: ligar e transcrever a URA; pedir via LAI o ETP 2/2026 e os anexos do C07; ler no navegador os Acórdãos 1621/2026 e 135/2024; localizar a portaria que define quem julga o recurso.
