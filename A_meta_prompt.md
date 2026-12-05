# Meta-prompt — pedido de elaboração de prompt para deep research

## 1. Tarefa

Elabore um prompt para um assistente de deep research realizar uma pesquisa, utilizando o contexto abaixo.

## 2. Escopo: serviço analisado

- **Serviço:** Atendimento ao Seguro-Desemprego.
- **Canal:** URA (Unidade de Resposta Audível) do telefone 0800 726 0207 da CAIXA.
- **Órgãos:** CAIXA Econômica Federal, que opera o canal e paga o benefício, e Ministério do Trabalho e Emprego (MTE), que é responsável pelo benefício.

## 3. Contexto do serviço

O Atendimento ao Seguro-Desemprego pela URA da Caixa é um serviço público em que o cidadão liga, navega menus de voz, é roteado entre canais automatizados e atendentes, e eventualmente obtém uma resposta (status do benefício, agendamento, encaminhamento ao posto físico). A jornada envolve uma diversidade de atores — cidadãos na ponta, operadores, supervisores, auditores, fornecedores de tecnologia, órgãos de controle — e sistemas automatizados na retaguarda. Mapear quem está ali e o papel de cada um é o trabalho.

## 4. Objetivo e uso posterior

Quero coletar dados para subsidiar uma tarefa posterior. Quero coletar um contexto para que o assistente de IA na próxima tarefa (grill-me) não fique com pouco contexto.

## 5. Método em que a pesquisa se insere

Os atores desse serviço serão mapeados com três técnicas complementares:

1. **Síntese inicial:** deep research em um assistente, a partir do prompt que você vai elaborar.
2. **Verificação adversária:** um segundo assistente confronta o primeiro.
3. **Destilação interativa:** sessão `/grill-me` no Claude Code ou em outro agente de IA, que força a tomar decisões.

## 6. O que o prompt elaborado deve pedir

- Um inventário de atores (pessoas, papéis, organizações, sistemas e agentes automatizados) com papel, interesses, poder e relações de cada um.
- Fontes verificáveis para cada afirmação, separando fato, inferência e hipótese.
- Prioridade para amplitude, rastreabilidade e honestidade sobre incertezas, em vez de prosa polida, porque o relatório é insumo e não produto final.
