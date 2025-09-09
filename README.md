NYC Taxi Trip Duration Prediction

Visão Geral do Projeto

Este projeto tem como objetivo realizar uma análise exploratória completa dos dados de duração de viagens de táxi na cidade de Nova York, desenvolver um modelo preditivo para estimar a duração das viagens (trip_duration) e analisar a assertividade do modelo em um contexto de uso real, como em serviços de transporte por aplicativo (ex: Uber).

Dados

O dataset utilizado é o train.csv, proveniente da competição "NYC Taxi Trip Duration" do Kaggle. Ele contém informações detalhadas sobre as viagens de táxi, incluindo IDs, fornecedores, horários de partida e chegada, contagem de passageiros, coordenadas de latitude e longitude de partida e chegada, e a duração da viagem.

Estrutura do Projeto

•
train.csv: O dataset original de treinamento.

•
eda_script.py: Script Python para a análise exploratória inicial dos dados.

•
eda_visualizations.py: Script Python para gerar visualizações e testar hipóteses iniciais.

•
feature_engineering.py: Script Python para a criação de novas variáveis (engenharia de features).

•
train_features.csv: Dataset com as features engenheiradas, utilizado para o treinamento do modelo.

•
model_training.py: Script Python para o treinamento do modelo preditivo (LightGBM).

•
lightgbm_model.pkl: O modelo LightGBM treinado e salvo.

•
model_predictions.csv: Arquivo contendo as previsões do modelo e os valores reais para avaliação.

•
model_evaluation_analysis.py: Script Python para a avaliação detalhada do modelo e geração de visualizações de erro e importância de features.

•
nyc_taxi_trip_duration_analysis.ipynb: Notebook Jupyter (Google Colab-ready) que integra todas as etapas da análise, desde a EDA até a avaliação do modelo e a análise de aplicabilidade.

•
real_world_analysis.md: Documento Markdown com a análise da aplicabilidade do modelo em um sistema real.

•
README.md: Este arquivo.

Etapas da Análise

1. Análise Exploratória de Dados (EDA)

Nesta etapa, foi realizada uma inspeção inicial dos dados para entender sua estrutura, tipos de variáveis, estatísticas descritivas e a presença de valores ausentes. As colunas de data/hora foram convertidas para o formato adequado.

2. Criação de Hipóteses e Visualizações

Hipóteses sobre os fatores que influenciam a duração das viagens foram formuladas e testadas visualmente. Foram gerados gráficos para analisar a relação entre a duração da viagem e:

•
Distância percorrida (calculada via Haversine).

•
Hora do dia e dia da semana.

•
Número de passageiros.

•
ID do fornecedor.

3. Engenharia de Features

Novas variáveis foram criadas para enriquecer o dataset e melhorar o poder preditivo do modelo. Isso incluiu:

•
distance_km: Distância da viagem em quilômetros.

•
pickup_day_of_week, pickup_hour, pickup_month, pickup_year: Componentes temporais da data/hora de partida.

•
avg_speed_kmh: Velocidade média da viagem.

•
delta_latitude, delta_longitude: Diferenças absolutas nas coordenadas para capturar mudanças de localização.

•
store_and_fwd_flag_encoded: Conversão da flag de armazenamento para formato numérico.

4. Treinamento do Modelo Preditivo

Um modelo de regressão foi treinado para prever a trip_duration. Optou-se pelo LightGBM (Light Gradient Boosting Machine) devido à sua eficiência e bom desempenho em grandes datasets. Para contornar restrições de memória, uma amostra de 20% dos dados foi utilizada para o treinamento.

5. Avaliação de Métricas e Análise de Assertividade

O modelo treinado foi avaliado utilizando métricas como Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE) e R-squared (R2). Visualizações foram geradas para analisar a distribuição dos erros e comparar as previsões com os valores reais. A importância das features também foi analisada para entender quais variáveis mais contribuem para as previsões do modelo.

6. Análise da Aplicabilidade em Sistema Real

Foi realizada uma análise detalhada sobre como a assertividade do modelo se traduz em benefícios práticos em um sistema real, como um aplicativo de transporte. Os pontos abordados incluem:

•
Estimativa de Tempo de Chegada (ETA): Como a precisão do modelo melhora a experiência do usuário.

•
Cálculo de Tarifas Predefinidas (Upfront Pricing): O impacto na transparência e previsibilidade financeira.

•
Otimização de Logística e Despacho de Veículos: Como o modelo pode aumentar a eficiência operacional.

Resultados Principais

O modelo LightGBM alcançou as seguintes métricas de desempenho na amostra de teste:

•
Mean Absolute Error (MAE): 34.84 segundos

•
R-squared (R2): 0.92

Esses resultados indicam que o modelo é altamente assertivo, com um erro médio de previsão de menos de um minuto, tornando-o adequado para aplicações em tempo real que exigem estimativas precisas de duração de viagem.

Como Executar a Análise

1.
Download dos Dados: Baixe o arquivo train.csv da competição do Kaggle (link fornecido nas instruções originais).

2.
Ambiente: Recomenda-se usar o Google Colab para executar o notebook nyc_taxi_trip_duration_analysis.ipynb.

3.
Instalação de Dependências: A primeira célula do notebook nyc_taxi_trip_duration_analysis.ipynb contém comandos para instalar todas as bibliotecas necessárias (!pip install ...).

4.
Upload do Dataset: No Google Colab, faça o upload do arquivo train.csv para o ambiente de execução ou monte seu Google Drive para acessá-lo.

5.
Execução: Execute as células do notebook sequencialmente para reproduzir toda a análise e modelagem.

