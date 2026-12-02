**Análise Exploratória de Dados: Rede VidaMais Saúde**

Projeto desenvolvido em equipe durante o bootcamp de Análise de Dados da Generation Brasil. Este repositório contém o projeto de análise exploratória e qualidade de dados da rede de hospitais VidaMais Saúde. O objetivo principal do estudo foi mapear o fluxo de atendimentos, identificar gargalos no tempo de espera segundo o protocolo de triagem clínica e avaliar se variáveis como nível de triagem ou tipo de convênio influenciam no tempo de atendimento final.

**Tecnologias e Ferramentas Utilizadas**

Google Colab: O ambiente de nuvem onde estruturamos o projeto, importamos as bases e criamos os algoritmos em Python.
Python & Bibliotecas:
Pandas: Utilizado para carga, limpeza, cruzamento (merge) de dados de pacientes com atendimentos, e engenharia de recursos (como tratamento de datas e cálculo de idades).
Matplotlib (plt) & Seaborn: Bibliotecas fundamentais para a criação de gráficos de dispersão e distribuição (como o histograma de idades).
Inteligência Artificial (IA): Integrada no processo de desenvolvimento para ajudar a construir o gráfico de Boxplot altamente interativo utilizando o Plotly, personalizado fielmente com as cores oficiais do protocolo de classificação de risco hospitalar.
Bases de Dados Analisadas

**O projeto cruza e higieniza duas bases de dados principais:**

pacientes.csv: Cadastro contendo identificação única, nome fictício, data de nascimento, sexo e convênio.
atendimentos.csv: Registro dos atendimentos contendo o horário de chegada, sintoma principal, nível de triagem, tempo de espera na fila (minutos) e desfecho clínico.
Etapas do Projeto & Qualidade dos Dados

Tratamento de Datas e Idades: Conversão das strings temporais para objetos datetime e cálculo exato da idade dos pacientes no momento do atendimento.
Identificação de Inconsistências: Detecção de 663 registros com idade negativa (erro gerado pelo script simulador de dados devido a cruzamento de datas de nascimento futuras). Foi aplicado um filtro corretivo mantendo apenas idades válidas.
Análise de Tendência Central & Dispersão: Cálculo de média, mediana, desvio padrão, variância e amplitude do tempo de espera global e por segmentações.
Insights e Avaliação Final (Resultados do Projeto)

**Tempo de Espera por Nível de Triagem (Protocolo de Risco)**

A análise estatística revelou uma excelente aderência técnica das equipes de saúde ao protocolo clínico estabelecido, priorizando de forma exemplar os casos graves:

Vermelho (Emergência): Tempo médio de espera de apenas 1.73 minutos (maioria com atendimento imediato: mediana de 0 min).
Laranja (Muito Urgente): Média de 8.06 minutos.
Amarelo (Urgente): Média de 34.64 minutos.
Verde (Pouco Urgente): Média de 69.62 minutos.
Azul (Não Urgente): Média de 149.47 minutos, com picos extremos que alcançam até 358 minutos de espera.
A escada de prioridade clínica foi confirmada visualmente pelo nosso gráfico interativo, provando que quanto maior o risco clínico, mais rápido é o atendimento do paciente.

**Gargalo nos Casos de Baixo Risco**

A maior demora no fluxo operacional do hospital está severamente concentrada nos casos de baixo risco. Pacientes classificados como Verde e Azul somam 55,4% dos atendimentos totais, mas respondem por 79,9% de todos os minutos de espera acumulados no hospital. A mediana do nível Azul é de 150 minutos, com picos extremos de espera que chegam a 358 minutos.

**Tempo de Espera por Tipo de Convênio**

Ao contrário de mitos comuns, a análise demonstrou estatisticamente que o tipo de convênio não interfere na prioridade ou no tempo de espera na fila:

SUS: Média de 63.52 minutos (mediana de 51.0 min).
Convênio: Média de 63.39 minutos (mediana de 51.0 min).
Particular: Média de 62.72 minutos (mediana de 50.0 min).
Conclusão e Insight de Negócio

O tempo de espera no hospital é ditado puramente pelo critério clínico da triagem (gravidade do caso), e não pelo fator financeiro (tipo de convênio do paciente). Isso comprova a imparcialidade operacional, a ética médica e o foco na saúde humana por parte da Rede VidaMais Saúde, demonstrando que os processos de classificação de risco estão funcionando com precisão e consistência corporativa.
