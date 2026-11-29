# Dicionário de Dados
### Case Analista de Estratégia do Cliente SR · Bradesco Principal · Área Estratégia Clientes

Extração do ambiente analítico do segmento. Posição de **31/12/2026**.
Valores monetários em **reais (R$) nominais**. Encoding **UTF-8**, separador **vírgula**.

> Esta é uma extração bruta, sem tratamento de qualidade prévio.

Três arquivos, ligados por `id_cliente`:

| Arquivo | Grão | Linhas |
|---|---|---|
| `clientes.csv` | 1 linha por cliente | 12.040 |
| `painel_mensal.csv` | 1 linha por cliente-mês | 288.000 |
| `campanhas.csv` | 1 linha por cliente **por iniciativa** | 16.000 |

A visão de cliente tem 140 colunas. É mais larga do que qualquer análise precisa, e parte do
trabalho é decidir o que não olhar.

---

## Procedência dos dados

Campos que descrevem a posição ou a capacidade do cliente vêm de fontes diferentes, com cobertura
e precisão diferentes. Isso está registrado aqui porque afeta o que cada campo permite medir.

| Campo | Fonte | Cobertura | Precisão |
|---|---|---|---|
| `saldo_investimentos` | sistemas internos | 100% | valor exato |
| `aum_mercado_faixa` | custodiante | 100% | **faixa**, não valor |
| `investimento_externo_detalhado` | Open Finance | **10,1%** (só quem consentiu) | valor exato |
| `credito_mercado_scr` | BACEN / SCR | **70,7%** (só com consulta vigente) | valor exato |
| `sow_credito` | derivado do SCR | 70,7% | valor exato |
| `renda_declarada` | declaração do cliente | **72,7%** | o que o cliente informou |
| `renda_inferida` | modelo interno de renda | 100% | estimativa |
| `renda_mensal_estimada` | a coluna operacional do banco | 98,7% | ver abaixo |

O SCR é compartilhamento regulatório, mas a consulta depende de autorização vigente do cliente —
onde não há consulta, o crédito fora do banco é **desconhecido**. O Open Finance depende de
consentimento ativo. O custodiante informa a posição em faixas de valor.

**Renda.** O banco mantém duas medidas. `renda_declarada` é o que o cliente informou, na abertura
ou numa proposta de crédito, com a data em `data_renda_declarada`. `renda_inferida` é a estimativa
do modelo interno, a partir de créditos em conta, gasto e patrimônio. A coluna operacional
`renda_mensal_estimada` usa a declaração quando existe e está vigente, e cai para a inferida caso
contrário; `origem_renda` registra qual das duas alimentou cada linha.

---

## `clientes.csv` — visão 360 do cliente

### Identificação e cadastro
| Campo | Tipo | Descrição |
|---|---|---|
| `id_cliente` | texto | Chave do cliente (`PRN######`). Liga com os demais arquivos |
| `data_referencia` | data | Data-base da posição (2026-12-31) |
| `idade` | inteiro | Idade em anos na data-base |
| `sexo` | texto | `F`, `M`, `ND` (não declarado) |
| `profissao_grupo` | texto | Agrupamento de ocupação declarada |
| `segmento_origem` | texto | Como o cliente chegou ao Principal: `Prime` (upgrade), `Varejo` (migração por critério de renda/investimento), `Captacao Externa` (novo no banco) |
| `tempo_relacionamento_meses` | inteiro | Meses desde a abertura do relacionamento com o banco |

### Localidade
| Campo | Tipo | Descrição |
|---|---|---|
| `cidade` | texto | Município do endereço de correspondência (57 praças) |
| `uf` | texto | Unidade federativa |
| `regiao` | texto | `Sudeste`, `Sul`, `Centro-Oeste`, `Nordeste`, `Norte` |
| `porte_praca` | texto | `Capital`, `Regiao Metropolitana`, `Interior` |

O atendimento presencial do segmento e os benefícios presenciais **não existem em todas as
praças**. A base não traz a lista de cobertura.

### Modelo de atendimento
| Campo | Tipo | Descrição |
|---|---|---|
| `segmento_atendimento` | texto | `P1`, `P2`, `P3`. Classificação **técnica e operacional** do modelo de atendimento, derivada de faixa de investimento no banco. Define o tamanho da carteira do gerente e o perfil do profissional que atende |
| `account_load_carteira` | inteiro | Número de clientes por carteira no modelo do segmento: 400 em P1, 300 em P2, 200 em P3 |
| `id_gerente` | texto | Gerente responsável pela carteira. O extrato traz **carteiras inteiras**: todos os clientes de cada gerente |
| `flag_especialista` | 0/1 | O profissional que atende é especialista de investimentos (mesmo account load do gerente) |
| `flag_carteira_dedicada` | 0/1 | Cliente alocado em carteira com gerente dedicado |

### Renda
| Campo | Tipo | Descrição |
|---|---|---|
| `renda_mensal_estimada` | decimal | **A coluna operacional.** Renda mensal usada pelos sistemas do banco. Alimentada pela declaração quando vigente, pela inferência caso contrário |
| `origem_renda` | texto | `Declarada` ou `Inferida` — qual fonte alimentou a coluna operacional nesta linha |
| `renda_declarada` | decimal | Renda informada pelo cliente. Nula onde não há declaração no cadastro |
| `data_renda_declarada` | texto | Mês da declaração (`AAAA-MM`). Vazio onde não há declaração |
| `flag_renda_comprovada` | 0/1 | A declaração foi acompanhada de documento comprobatório |
| `renda_inferida` | decimal | Estimativa do modelo interno de renda. Cobertura total |

### Conta e transacional
| Campo | Tipo | Descrição |
|---|---|---|
| `valor_creditos_conta_mes` | decimal | Média mensal dos créditos em conta corrente nos últimos 12 meses |
| `coef_variacao_entradas_12m` | decimal | Coeficiente de variação dos créditos em conta (desvio-padrão ÷ média mensal). Mede regularidade de entrada de recursos |
| `flag_conta_salario` | 0/1 | Conta com salário creditado pelo empregador |
| `flag_portabilidade_salario` | 0/1 | Portabilidade de salário ativa, trazida de outra instituição |
| `flag_conta_conjunta_familia` | 0/1 | Conta conjunta ou com vínculo familiar (cônjuge, dependente) |
| `flag_conta_pj_vinculada` | 0/1 | Cliente tem conta pessoa jurídica vinculada ao CPF no banco |
| `flag_chave_pix_cadastrada` | 0/1 | Tem ao menos uma chave PIX registrada no banco |
| `qtd_chaves_pix` | inteiro | Chaves PIX registradas (0 a 5) |
| `qtd_pix_mes` | inteiro | Transações PIX por mês (média 12 meses) |
| `valor_pix_mes` | decimal | Volume transacionado em PIX por mês |
| `qtd_debitos_automaticos` | inteiro | Débitos automáticos cadastrados na conta (concessionárias, escola, condomínio, prêmio de seguro) |
| `flag_debito_automatico_fatura` | 0/1 | Fatura do cartão de crédito em débito automático |
| `valor_debitos_automaticos_mes` | decimal | Volume mensal debitado automaticamente |

### Patrimônio
| Campo | Tipo | Descrição |
|---|---|---|
| `patrimonio_declarado` | decimal | Patrimônio total informado pelo cliente no cadastro (autodeclarado) |
| `saldo_investimentos` | decimal | **AUM no Bradesco**: saldo total investido no banco na data-base |
| `aum_mercado_faixa` | texto | Faixa de custódia total do CPF informada pelo custodiante, incluindo outras instituições: `ate_100k`, `100k_a_300k`, `300k_a_1M`, `1M_a_5M`, `5M_a_10M`, `acima_10M` |
| `flag_open_finance` | 0/1 | Cliente autorizou compartilhamento via Open Finance |
| `investimento_externo_detalhado` | decimal | Saldo investido **fora** do Bradesco, valor exato. Só para quem consentiu no Open Finance |
| `pct_renda_fixa` | decimal | Participação de renda fixa na carteira no banco (soma dos quatro `pct_` = 1) |
| `pct_fundos` | decimal | Participação de fundos |
| `pct_renda_variavel` | decimal | Participação de renda variável |
| `pct_previdencia` | decimal | Participação de previdência |

### Crédito e inadimplência
| Campo | Tipo | Descrição |
|---|---|---|
| `saldo_credito` | decimal | Saldo de crédito tomado **no Bradesco**: cartão (rotativo e parcelado), imobiliário, consórcio e crédito pessoal |
| `credito_mercado_scr` | decimal | Saldo de crédito do CPF em **outras instituições**, via SCR. Nulo onde não há consulta vigente |
| `sow_credito` | decimal | Participação do Bradesco no crédito total do cliente: `saldo_credito ÷ (saldo_credito + credito_mercado_scr)` |
| `faixa_atraso` | texto | `adimplente`, `01_a_30`, `31_a_60`, `61_a_90`, `acima_90` dias |
| `saldo_em_atraso` | decimal | Parcela do saldo de crédito em atraso |
| `meses_em_atraso_24m` | inteiro | Quantos dos últimos 24 meses o cliente passou em atraso |
| `pct_provisao` | decimal | Percentual de provisão aplicado à exposição, por faixa de atraso |
| `provisao_12m` | decimal | Provisão constituída em 2026. Incide sobre a exposição **líquida de garantia real** |
| `pd_12m` | decimal | Probabilidade de default em 12 meses |
| `lgd_estimada` | decimal | Perda dado o default. Menor onde há garantia real |
| `perda_esperada_12m` | decimal | `saldo_credito × pd_12m × lgd_estimada` |

### Cheque especial
| Campo | Tipo | Descrição |
|---|---|---|
| `flag_cheque_especial_contratado` | 0/1 | Limite de cheque especial contratado |
| `limite_cheque_especial` | decimal | Limite aprovado. Definido a partir da renda registrada no sistema |
| `dias_sem_juros_cheque_especial` | inteiro | Benefício de relacionamento: `10`, `12` ou `15` dias por mês sem incidência de juros. `0` para quem não tem o produto |
| `dias_uso_cheque_especial_12m` | inteiro | Dias em que o cliente usou o cheque especial em 2026 |
| `juros_cheque_especial_12m` | decimal | Juros **efetivamente cobrados** em 2026. Os dias dentro da janela do benefício não geram cobrança |

### Posse de produtos
| Campo | Tipo | Descrição |
|---|---|---|
| `qtd_produtos` | inteiro | Contagem de produtos distintos ativos |
| `flag_renda_fixa` | 0/1 | Posição em renda fixa (qualquer produto) |
| `flag_produtos_caixa` | 0/1 | Posição em produtos de **caixa** dentro da renda fixa: CDB, LCI/LCA e compromissada |
| `flag_renda_fixa_estruturada` | 0/1 | Posição em renda fixa **estruturada**: Tesouro, crédito privado e debêntures |
| `saldo_produtos_caixa` | decimal | Saldo em produtos de caixa. Parte de `saldo_investimentos` |
| `flag_fundos` | 0/1 | Posição em fundos |
| `flag_renda_variavel` | 0/1 | Posição em renda variável |
| `flag_previdencia` | 0/1 | Plano de previdência no banco |
| `flag_credito_imobiliario` | 0/1 | Financiamento imobiliário ativo |
| `flag_consorcio` | 0/1 | Consórcio ativo |
| `flag_cartao_credito` | 0/1 | Cartão de crédito ativo e em uso |
| `flag_cambio` | 0/1 | Operou câmbio nos últimos 12 meses |
| `volume_cambio_12m` | decimal | Volume operado em câmbio em 2026 |

### Seguros
| Campo | Tipo | Descrição |
|---|---|---|
| `flag_seguro_vida` | 0/1 | Seguro de vida contratado |
| `flag_seguro_residencial` | 0/1 | Seguro residencial contratado |
| `flag_seguro_imobiliario` | 0/1 | Seguro vinculado ao financiamento imobiliário |
| `premio_seguros_12m` | decimal | Prêmio total pago em 2026 |

### Cartões
| Campo | Tipo | Descrição |
|---|---|---|
| `flag_cartao_a` | 0/1 | Cartão **A** — produto premium de topo do segmento. Anuidade cheia R$ 5.400 |
| `flag_cartao_b` | 0/1 | Cartão **B** — produto premium do segmento. Anuidade cheia R$ 1.800 |
| `flag_cartao_fora_segmento` | 0/1 | Cartão do banco **não aderente** ao segmento (produto de varejo ou intermediário). Anuidade cheia R$ 600 |
| `tpv_cartao_mensal` | decimal | Volume mensal transacionado em cartão, todos os produtos |
| `tpv_cartao_a` | decimal | Parcela do TPV no cartão A |
| `tpv_cartao_b` | decimal | Parcela do TPV no cartão B |
| `tpv_cartao_fora` | decimal | Parcela do TPV no cartão fora de segmento |
| `qtd_transacoes_cartao_mes` | inteiro | Transações por mês |
| `anuidade_bruta_12m` | decimal | Anuidade cheia dos cartões que o cliente tem |
| `pct_isencao_devida` | decimal | Isenção de anuidade **a que o cliente faz jus pela regra** (0 / 0,5 / 1,0) |
| `pct_desconto_anuidade` | decimal | Isenção **efetivamente aplicada** na fatura (0 / 0,5 / 1,0) |
| `anuidade_liquida_12m` | decimal | Anuidade efetivamente cobrada |
| `receita_intercambio_12m` | decimal | Receita de intercâmbio sobre o TPV |
| `gasto_viagem_12m` | decimal | Gasto em viagem e transporte no cartão |
| `gasto_restaurante_12m` | decimal | Gasto em restaurantes e bares no cartão |

**Regra de isenção de anuidade.** A isenção depende de **acionamento pelo cliente** (app, central ou
gerente); não é automática.

| Cartão | Isenção 100% | Isenção 50% |
|---|---|---|
| **A** | investimentos acima de R$ 1.000.000 | — |
| **B** | gasto a partir de R$ 15.000/mês no cartão **ou** investimentos a partir de R$ 300.000 | gasto a partir de R$ 7.500/mês **ou** investimentos a partir de R$ 150.000 |
| Fora de segmento | não elegível | não elegível |

A faixa mais alta prevalece, e os dois critérios são independentes: atender qualquer um deles basta.

### Internacionalização
| Campo | Tipo | Descrição |
|---|---|---|
| `flag_solucao_viagem` | 0/1 | Solução de viagem (cartão pré-pago multimoeda). Sem barreira de entrada, remunera saldo |
| `saldo_solucao_viagem` | decimal | Saldo em moeda estrangeira na solução de viagem |
| `flag_conta_global_eua` | 0/1 | Conta global nos EUA, em dólar, com tarifa de manutenção |
| `tarifa_conta_global_12m` | decimal | Tarifa de manutenção da conta global em 2026 |
| `aum_offshore` | decimal | Patrimônio investido na estrutura offshore |
| `flag_credito_imobiliario_eua` | 0/1 | Financiamento imobiliário nos EUA pela estrutura internacional |
| `gasto_internacional_12m` | decimal | Gasto total no exterior em 2026 |

### Programa de benefícios
| Campo | Tipo | Descrição |
|---|---|---|
| `flag_cadastro_programa` | 0/1 | Cliente cadastrado no programa de benefícios em 31/12/2026 |
| `mes_cadastro_programa` | texto | Mês do cadastro (`AAAA-MM`). Vazio para quem não se cadastrou |
| `nivel_programa` | inteiro | Nível no programa (0 a 4). **Definido por regra do próprio programa**, a partir de concentração de investimento e quantidade de produtos |
| `pontos_acumulados_12m` | decimal | Pontos acumulados em 2026. Proporcionais ao gasto no cartão, ao nível e ao tempo no programa |
| `pontos_resgatados_12m` | decimal | Pontos resgatados em 2026 |
| `flag_resgatou_beneficio` | 0/1 | Resgatou algum benefício em 2026 |
| `pontos_livelo_resgatados_2025` | decimal | Pontos Livelo resgatados em 2025 (acúmulo pelos cartões, independente do programa do segmento). Zero para quem não resgatou |

### Uso de benefícios
| Campo | Tipo | Descrição |
|---|---|---|
| `flag_fast_pass_elegivel` | 0/1 | Elegível a sala VIP e fast pass. O direito vem com o cartão A ou B, sem ato de adesão |
| `qtd_acessos_sala_vip_12m` | inteiro | Acessos a sala VIP de aeroporto em 2026 |
| `qtd_usos_fast_pass_12m` | inteiro | Usos de fast pass (fila prioritária em aeroporto) em 2026 |
| `qtd_usos_valet_12m` | inteiro | Usos do benefício de valet em 2026. Disponível **apenas na rede de shoppings conveniada**, que não cobre todas as praças |

### Canais e relacionamento
| Campo | Tipo | Descrição |
|---|---|---|
| `logins_app_mes` | inteiro | Logins no app por mês |
| `sessoes_investimentos_mes` | inteiro | Sessões na área de investimentos do app por mês |
| `flag_uso_bia` | 0/1 | Usou o assistente virtual nos últimos 12 meses |
| `pct_atendimento_digital` | decimal | Participação dos atendimentos resolvidos em canal digital |
| `qtd_contatos_gerente_12m` | inteiro | Contatos com o gerente em 2026, todos os canais |
| `qtd_visitas_escritorio_12m` | inteiro | Visitas presenciais ao escritório do segmento em 2026 |
| `meses_desde_ultima_visita_escritorio` | decimal | Meses desde a última visita. Nulo para quem não visitou |
| `tempo_medio_resposta_gerente_h` | decimal | Tempo médio de resposta do gerente, em horas |
| `qtd_contatos_advisor_12m` | inteiro | Meses de 2026 em que o cliente teve contato do **advisor de investimentos** — o especialista que acompanha a composição da carteira de investimentos, distinto do gerente de relacionamento. Soma de `contato_advisor` no painel |
| `qtd_ajustes_carteira_12m` | inteiro | Meses de 2026 com ajuste na carteira de investimentos (realocação entre produtos ou classes). O ajuste pode ter sido feito por iniciativa do cliente ou como desdobramento do contato do advisor; a base **não registra a origem**. Soma de `ajuste_carteira` no painel |
| `qtd_meses_engajamento_crm_12m` | inteiro | Meses de 2026 em que o cliente engajou em alguma ação de CRM (abriu, clicou ou respondeu). Soma de `engajamento_crm` no painel |
| `classe_engajamento_crm_12m` | texto | Classificação de engajamento CRM em 2026, pela régua da área: `altamente_engajado` (9 a 12 meses com engajamento), `engajado` (5 a 8), `esporadico` (1 a 4), `a_engajar` (nenhum) |
| `nps_jun` | decimal | Nota de 0 a 10 de recomendação na pesquisa de relacionamento de **jun/2026**. Nula para quem não respondeu (**61,7%** responderam) |
| `nota_objetivos_jun` | decimal | Na mesma pesquisa de jun/2026: nota de 0 a 10 para "o banco me ajuda a atingir meus objetivos" |
| `nps` | decimal | Nota de 0 a 10 de recomendação na pesquisa de relacionamento de **dez/2026**. Nula para quem não respondeu (**63,1%** responderam) |
| `nota_objetivos` | decimal | Na mesma pesquisa de dez/2026: nota de 0 a 10 para "o banco me ajuda a atingir meus objetivos" |

### Resultado financeiro (acumulado 2026)
| Campo | Tipo | Descrição |
|---|---|---|
| `receita_12m` | decimal | Receita total gerada pelo cliente em 2026 |
| `receita_investimentos_12m` | decimal | Receita de gestão e distribuição de investimentos |
| `receita_cartao_12m` | decimal | Intercâmbio + anuidade líquida |
| `receita_credito_12m` | decimal | Juros e tarifas de crédito, incluindo cheque especial |
| `receita_previdencia_12m` | decimal | Taxa de gestão e carregamento de previdência |
| `receita_seguros_12m` | decimal | Comissionamento de seguros |
| `receita_internacional_12m` | decimal | Conta global e solução de viagem |
| `receita_cambio_12m` | decimal | Spread e tarifas de operações de câmbio |
| `receita_tarifas_12m` | decimal | Tarifa de pacote de serviços e avulsas |
| `custo_servir_12m` | decimal | Custo de atendimento alocado ao cliente: rateio da carteira, contatos, transações, produtos, benefícios consumidos e atendimento presencial |
| `margem_12m` | decimal | `receita_12m − custo_servir_12m − provisao_12m` |

As oito linhas de origem somam `receita_12m`.

**Custos unitários de benefício e atendimento** (contrato vigente em 2026, para decompor o custo de
servir):

| Item | Custo unitário |
|---|---|
| Acesso a sala VIP | R$ 120 por acesso |
| Fast pass | R$ 45 por uso |
| Valet | R$ 38 por uso |
| Ponto do programa resgatado | R$ 0,022 por ponto |
| Ponto Livelo creditado em campanha (cupom) | R$ 0,022 por ponto |
| Conversa estruturada da Matriz Financeira | R$ 350 por conversa realizada (tempo do gerente e preparação) |
| Visita ao escritório | R$ 310 por visita |
| Carteira de atendimento | R$ 820.000/ano, rateado pelo `account_load_carteira` |

### Dinâmica de patrimônio
| Campo | Tipo | Descrição |
|---|---|---|
| `variacao_aum_12m` | decimal | Variação do AUM no banco entre dez/2025 e dez/2026 |
| `flag_resgate_relevante_6m` | 0/1 | AUM em dez/2026 abaixo de 75% do observado em jun/2026 |
| `flag_reducao_severa_aum` | 0/1 | Queda de AUM superior a 60% em 12 meses |

---

## `painel_mensal.csv` — histórico mensal

Uma linha por cliente por mês, de **jan/2025 a dez/2026** (24 meses).

| Campo | Tipo | Descrição |
|---|---|---|
| `id_cliente` | texto | Chave do cliente |
| `ano_mes` | texto | Mês de referência (`AAAA-MM`) |
| `receita_mes` | decimal | Receita operacional bruta (ROB) total do cliente no mês |
| `receita_investimentos_mes` | decimal | ROB da linha de investimentos no mês |
| `receita_previdencia_mes` | decimal | ROB da linha de previdência no mês |
| `receita_seguros_mes` | decimal | ROB da linha de seguros no mês |
| `receita_credito_mes` | decimal | ROB da linha de crédito no mês, incluindo consórcio |
| `saldo_investimentos_fim_mes` | decimal | AUM no banco no fechamento do mês |
| `aporte_investimentos_mes` | decimal | Aportes novos em investimentos no mês |
| `contratou_seguro` | 0/1 | Contratou seguro (vida ou residencial) no mês |
| `contratou_previdencia` | 0/1 | Contratou previdência no mês |
| `contratou_consorcio` | 0/1 | Contratou consórcio no mês |
| `contratou_credito` | 0/1 | Contratou crédito (imobiliário ou com garantia) no mês |
| `tpv_cartao_mes` | decimal | Volume transacionado em cartão no mês |
| `logins_app_mes` | inteiro | Logins no app no mês |
| `engajamento_crm` | 0/1 | O cliente engajou (abriu, clicou ou respondeu) alguma ação de CRM no mês. **Disponível só em 2026**; vazio em 2025 |
| `contato_advisor` | 0/1 | O cliente teve contato do advisor de investimentos no mês. **Disponível só em 2026**; vazio em 2025 |
| `ajuste_carteira` | 0/1 | Houve ajuste na carteira de investimentos no mês, por iniciativa do cliente ou após contato do advisor. **Disponível só em 2026**; vazio em 2025 |

O histórico de CRM e do advisor de investimentos começou a ser registrado em janeiro de 2026.

A soma de `receita_mes` nos 12 meses de 2026 corresponde a `receita_12m` do arquivo de clientes. As quatro linhas
de ROB detalhadas não esgotam `receita_mes`: cartão, internacional, câmbio e tarifas compõem o restante.

---

## `campanhas.csv` — duas iniciativas de 2026, formato longo

Uma linha por cliente **por iniciativa**. A coluna `campanha` discrimina qual. Na Matriz Financeira
há uma linha para cada cliente da base; no teste do cupom, só para os clientes da base do teste.
Colunas que não se aplicam a uma iniciativa ficam vazias nela.

| Campo | Tipo | Descrição |
|---|---|---|
| `id_cliente` | texto | Chave do cliente |
| `campanha` | texto | `MATRIZ_FINANCEIRA_2026` ou `TESTE_CUPOM_LIVELO_2026` |
| `elegivel` | 0/1 | Pertence à população da iniciativa |
| `grupo_reserva` | 0/1 | Sorteado para **não** receber convite |
| `braco` | texto | Só no teste do cupom: `sem_convite`, `convite` ou `convite_cupom` |
| `flag_convite` | 0/1 | Recebeu convite |
| `mes_convite` | texto | Mês do convite |
| `flag_conversa_realizada` | 0/1 | Só na Matriz: a conversa estruturada aconteceu |
| `mes_conversa` | texto | Só na Matriz: mês da conversa |
| `objetivo_principal` | texto | Só na Matriz: objetivo de vida registrado pelo gerente na conversa |
| `objetivo_secundario` | texto | Só na Matriz: segundo objetivo registrado |
| `nota_feedback_conversa` | decimal | Só na Matriz: nota de 0 a 10 dada pelo cliente à conversa, ao final dela |
| `flag_cadastro` | 0/1 | Só no teste do cupom: cadastrou-se no programa até 31/12/2026 |
| `mes_cadastro` | texto | Só no teste do cupom: mês do cadastro |
| `pontos_cupom_creditados` | decimal | Só no teste do cupom: pontos Livelo creditados pelo cupom |

### `MATRIZ_FINANCEIRA_2026` — Abordagem Consultiva Matriz Financeira

| Coluna | Significado nesta iniciativa |
|---|---|
| `elegivel` | Todos os clientes do segmento |
| `grupo_reserva` | 20% de cada carteira, sorteados em jan/2026, sem convite em 2026 |
| `flag_convite` | **O gerente escolheu convidar o cliente.** Entre os não reservados, cada gerente decide a quem oferecer a conversa |
| `flag_conversa_realizada` | O cliente compareceu e a conversa aconteceu. Cada gerente realiza cerca de 10 conversas por mês |
| `objetivo_*`, `nota_feedback_conversa` | Registrados só para quem conversou |

Os produtos contratados e a receita por linha estão no `painel_mensal.csv`, mês a mês. Cada produto
tem seu tempo de fechamento: seguros e aplicações no próprio mês; previdência e consórcio em até três
meses; crédito em até seis meses.

### `TESTE_CUPOM_LIVELO_2026` — Teste do cupom de pontos

| Coluna | Significado nesta iniciativa |
|---|---|
| `elegivel` | Cliente da base selecionada para o teste: não cadastrados no programa, com o mesmo número de clientes de cada perfil do segmento |
| `braco` | Sorteado dentro da base do teste, em três grupos de tamanho igual |
| `pontos_cupom_creditados` | 5.000 pontos para quem, no braço com cupom, se cadastrou até 31/03/2026 (validade do cupom) |

### Linha do tempo

| Data | Evento |
|---|---|
| até jan/2026 | Programa de benefícios na versão anterior, com adesão baixa |
| jan/2026 | Sorteio da reserva da Matriz Financeira |
| fev/2026 | Início da Matriz Financeira; teste do cupom (convites e cupom válido até 31/03) |
| mar/2026 | Relançamento do programa de benefícios para todo o segmento |
| fev–set/2026 | Conversas estruturadas da Matriz Financeira |
| 31/12/2026 | Data-base da posição em `clientes.csv` |

---

## Observações gerais

- `id_cliente` é a chave de junção dos três arquivos.
- Campos `flag_` são binários (0/1). Campos `pct_` são proporções entre 0 e 1.
- Sufixo `_12m` indica acumulado de 2026; `_mes` indica média mensal dos últimos 12 meses.
- Valores nulos aparecem como campo vazio no CSV.
- A extração veio do ambiente analítico sem tratamento de qualidade.
