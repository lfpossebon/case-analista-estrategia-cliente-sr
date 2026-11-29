# Case Técnico — Analista de Estratégia do Cliente SR
### Bradesco Principal · Área Estratégia Clientes

---

## 1. Contexto

O **Bradesco Principal** atende clientes de patrimônio elevado, posicionado entre a alta renda e o private. A proposta combina gestão patrimonial, investimentos e planejamento financeiro com atendimento consultivo.

Você acaba de entrar na área de **Estratégia Clientes** do segmento.

Como parte do refinamento da estratégia, a área trabalha para construir propostas de valor aderentes a duas condições simultâneas:

- **Capacidade analítica de discriminar o cliente.** Separar perfis com base em dados — comportamento, patrimônio, engajamento, rentabilidade — e não por faixa de renda ou por leitura intuitiva da rede.
- **Capacidade de ser distintivo na proposta.** Entregar a cada perfil uma proposta que ele perceba como diferente, e que não seja trivialmente replicável pela concorrência.

As duas condições se limitam mutuamente: não adianta desenhar uma oferta diferenciada para um perfil que não conseguimos identificar na base, nem conseguir identificar um perfil para o qual não temos nada distintivo a oferecer. É, portanto, uma **decisão de dados para negócios** — a análise define o que a oferta pode diferenciar, e a oferta define o que vale a pena a análise separar.

Este trabalho alimenta essa decisão. As conclusões serão discutidas com o **Head de Negócios / Proposta de Valor**, o **Head de Growth** e o **Head de Estratégia Clientes**.

Você recebeu um extrato da base do segmento: **12.000 clientes**, posição de 31/12/2026, com histórico mensal de 24 meses e o registro de duas iniciativas comerciais de 2026. A base foi extraída do ambiente analítico sem tratamento prévio, e é mais larga do que qualquer análise precisa.

---

## 2. Os dados

Três arquivos em `dados/`, descritos no **`DICIONARIO_DE_DADOS.md`**:

| Arquivo | Conteúdo | Grão |
|---|---|---|
| `clientes.csv` | Visão 360 do cliente: cadastro, localidade, renda, conta e transacional, patrimônio, crédito, produtos, benefícios, canais, receita e custo | 1 linha por cliente |
| `painel_mensal.csv` | Histórico de jan/2025 a dez/2026 | 1 linha por cliente-mês |
| `campanhas.csv` | As duas iniciativas de 2026 — Matriz Financeira e teste do cupom Livelo —, em formato longo | 1 linha por cliente por iniciativa |

Você pode usar **Python ou R**. Dados públicos externos são permitidos, desde que a fonte seja documentada — a base entregue é suficiente para todas as questões.

---

## 3. As questões

### Questão 1 — Indicadores do cliente

A Área Estratégia Clientes não é dona de produto nem de canal. É dona da visão do cliente — e, para isso valer algo, precisa ser dona de um conjunto de indicadores que as demais áreas do segmento consumam e reconheçam como referência.

Com base nos dados disponíveis, proponha o conjunto de indicadores de cliente que a área deveria ser proprietária.

Para cada indicador, deixe claro o que ele mede, como se calcula a partir da base, e qual decisão de qual área ele muda. Considere que o segmento persegue crescimento de patrimônio sob gestão, principalidade e rentabilidade por cliente, com custo de atendimento sob controle — e que indicador que não altera decisão de ninguém é relatório, não indicador.

---

### Questão 2 — Perfis de cliente

O segmento opera hoje com uma visão única de "cliente alta renda", e a hipótese de trabalho da área é que existam perfis materialmente diferentes convivendo dentro dele.

Construa uma visão de perfis de cliente para o Bradesco Principal e apresente o que ela revela sobre o segmento.

Apresente também o que separa um perfil do outro: quais variáveis carregam a distinção e como você explicaria a diferença entre dois perfis vizinhos a quem não vai olhar o modelo.

---

### Questão 3 — Alavancas de valor

Alavanca de valor, para a área, é algo sobre o que o banco consegue agir e que, ao se mover, altera o valor que o cliente gera: composição do portfólio, concentração do investimento no banco, posse e combinação de produtos, modelo e intensidade de atendimento, canal de relacionamento, benefícios, pricing. Distingue-se de uma característica do cliente, que pode explicar o valor sem ser acionável — idade, profissão, origem do patrimônio.

Valor, por sua vez, não é uma grandeza única. Receita, margem, patrimônio sob gestão, share of wallet e permanência não se movem necessariamente na mesma direção, e uma alavanca pode servir a um desses eixos enquanto pressiona outro.

Mapeie as alavancas de valor do segmento: quais são, qual o peso de cada uma, e como esse conjunto se comporta entre os perfis da Questão 2.

Para cada alavanca, diga o que ela custa e o que ela vale. Onde o valor não for identificável com os dados disponíveis, diga por que, e entregue o limite do que é possível afirmar.

---

### Questão 4 — Recomendações

Traduza seus achados em recomendações acionáveis para dois destinatários, com horizontes e instrumentos diferentes:

**(a) Negócios / Proposta de Valor** — desenho da oferta do segmento.
Horizonte de 6 a 18 meses. Atua sobre portfólio de produtos, modelo de atendimento, critérios de entrada e saída do segmento, benefícios e pricing.

**(b) Growth** — réguas de acionamento comercial e testes A/B.
Horizonte de 4 a 12 semanas. Atua sobre campanhas, réguas de comunicação, priorização de carteira e experimentos.

---

### Questão 5 — Hipóteses da área

A área de negócio opera hoje com três crenças. Nenhuma foi testada. Avalie cada uma com os dados disponíveis.

> **H1.** "Cliente que tem previdência no banco concentra mais investimento conosco. Previdência prende o cliente."

> **H2.** "Cliente satisfeito retém patrimônio. Quem dá nota alta na pesquisa resgata menos nos meses seguintes."

> **H3.** "Cliente engajado no app é cliente mais rentável. Quem usa mais o digital gera mais receita."

---

### Questão 6 — Abordagem Consultiva Matriz Financeira e incentivo ao programa de benefícios

**(a) Abordagem Consultiva Matriz Financeira**

Em fevereiro de 2026 o segmento lançou a Abordagem Consultiva Matriz Financeira. O cliente recebe um agendamento para uma conversa estruturada sobre seus objetivos de vida. Na conversa, o gerente registra os objetivos financeiros do cliente e constrói com ele uma visão financeira a partir desses objetivos. Ao longo da conversa surgem temas de construção de patrimônio — crédito, consórcio, previdência, investimentos e seguros —, e os objetivos variam conforme o cliente.

- Cada gerente realiza cerca de 10 conversas estruturadas por mês.
- Cada produto tem seu tempo de fechamento: alguns no próprio mês, outros em até seis meses.
- No início da campanha, 20% dos clientes de cada carteira foram sorteados para não receber convite em 2026. Entre os demais, cada gerente escolheu a quem oferecer a conversa.

Avalie os ganhos que a Abordagem Consultiva gerou — para o resultado comercial e para a proposta de valor do segmento — e proponha como ela deve ser priorizada e medida em 2027.

**(b) Incentivo ao cadastro no programa de benefícios: teste do cupom Livelo**

O programa de benefícios do segmento foi relançado em março de 2026; a versão anterior tinha adesão baixa. Para acelerar a adesão no relançamento, Marketing propôs creditar pontos Livelo a quem se cadastrasse. Antes de relançar, em fevereiro de 2026, o segmento fez um teste com uma base selecionada de clientes não cadastrados, montada com representação equilibrada entre os perfis do segmento. Dentro dessa base, os clientes foram sorteados em três grupos de tamanho igual: sem convite, convite sem cupom e convite com cupom de 5.000 pontos Livelo. Cada ponto Livelo creditado custa R$ 0,022 ao banco.

Com base no teste, posicione-se sobre a estratégia de uso do cupom em 2027. Defenda com premissas de negócio e com racional financeiro.

---

## 4. Entregáveis

| Entregável | Formato | Observação |
|---|---|---|
| **Relatório analítico** | Quarto, R Markdown ou Jupyter Notebook (+ HTML/PDF renderizado) | Com código visível e reproduzível. Parte da exploração da base: o que você encontrou nos dados e o que decidiu a respeito |
| **Dados e código** | Pasta com os dados utilizados e os scripts | Deve rodar do zero. Se usou dado externo, inclua |
| **Apresentação executiva** | PPT ou HTML | **Um slide por questão**, em linguagem de negócio. Capa e fechamento à parte. É o material que você usaria com os três interlocutores da seção 1 |
| **Declaração de uso de IA** | Até 1 página, no relatório ou separada | Não entra na apresentação. Ver seção 5 |

**Prazo:** 7 dias corridos a partir do recebimento.
**Apresentação ao vivo:** 40 minutos (20 de apresentação + 20 de discussão), agendada após a entrega.

Se algo no enunciado estiver ambíguo, assuma uma premissa, declare-a no relatório e siga.

---

## 5. Declaração de uso de IA

Usamos IA no dia a dia da área e esperamos que você use.

Esta declaração **não precisa ser apresentada ao vivo** — basta entregá-la junto com o restante do material. Descreva, em até uma página:

- Quais ferramentas usou e em que etapas (exploração, código, modelagem, redação, slides).
- Um ponto em que a IA acelerou seu trabalho de forma relevante.
- Um ponto em que a IA produziu algo que você revisou e descartou, e como percebeu.
- Quais decisões analíticas ou de negócio da entrega são suas.

**Responsabilidade e ética no uso de IA.** A decisão sobre a forma de uso é estritamente sua. Ao assinar a entrega, entendemos que você detém conhecimento amplo e profundo de tudo o que foi produzido em seu nome, e poderá ser questionado a responder sobre qualquer tema exposto ou executado.
