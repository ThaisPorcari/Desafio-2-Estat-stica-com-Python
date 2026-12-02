Análise Exploratória de Dados: Rede VidaMais Saúde

Este repositório contém o projeto de análise exploratória e qualidade de dados da rede de hospitais VidaMais Saúde. O objetivo principal do estudo foi mapear o fluxo de atendimentos, identificar gargalos no tempo de espera segundo o protocolo de triagem clínica e avaliar se variáveis como nível de triagem ou tipo de convênio influenciam no tempo de atendimento final.

Tecnologias e Ferramentas Utilizadas

Google Colab: O ambiente de nuvem onde estruturamos o projeto, importamos as bases e criamos os algoritmos em Python.
Python & Bibliotecas:
Pandas: Utilizado para carga, limpeza, cruzamento de dados de pacientes com atendimentos, e engenharia de recursos.
Matplotlib (plt) & Seaborn: Bibliotecas fundamentais para a criação de gráficos de dispersão e distribuição.
Inteligência Artificial (IA): Integrada no processo de desenvolvimento para ajudar a construir o gráfico de Boxplot altamente interativo utilizando o Plotly.
Bases de Dados Analisadas

O projeto cruza e higieniza duas bases de dados principais:

pacientes.csv: Cadastro contendo identificação única, nome fictício, data de nascimento, sexo e convênio.
atendimentos.csv: Registro dos atendimentos contendo o horário de chegada, sintoma principal, nível de triagem, tempo de espera na fila (minutos) e desfecho clínico.
Etapas do Projeto & Qualidade dos Dados

Tratamento de Datas e Idades: Conversão das strings temporais para objetos datetime e cálculo exato da idade dos pacientes no momento do atendimento.
Identificação de Inconsistências: Detecção de 663 registros com idade negativa. Foi aplicado um filtro corretivo mantendo apenas idades válidas.
Análise de Tendência Central & Dispersão: Cálculo de média, mediana, desvio padrão, variância e amplitude do tempo de espera global e por segmentações.
Insights e Avaliação Final (Resultados do Projeto)

Tempo de Espera por Nível de Triagem (Protocolo de Risco)

A análise estatística revelou uma excelente aderência técnica das equipes de saúde ao protocolo clínico estabelecido, priorizando de forma exemplar os casos graves:

Vermelho (Emergência): Tempo médio de espera de apenas 1.73 minutos.
Laranja (Muito Urgente): Média de 8.06 minutos.
Amarelo (Urgente): Média de 34.64 minutos.
Verde (Pouco Urgente): Média de 69.62 minutos.
Azul (Não Urgente): Média de 149.47 minutos, com picos extremos que alcançam até 358 minutos de espera.
Tempo de Espera por Tipo de Convênio

Ao contrário de mitos comuns, a análise demonstrou estatisticamente que o tipo de convênio não interfere na prioridade ou no tempo de espera na fila:

SUS: Média de 63.52 minutos.
Convênio: Média de 63.39 minutos.
Particular: Média de 62.72 minutos.
Conclusão e Insight de Negócio

O tempo de espera no hospital é ditado puramente pelo critério clínico da triagem, e não pelo fator financeiro. Isso comprova a imparcialidade operacional e o foco na saúde humana por parte da Rede VidaMais Saúde, demonstrando que os processos de classificação de risco estão funcionando com precisão e consistência.
