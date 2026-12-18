# DIO_Python
arquivos do projeto do BOOTCAMP da DIO Python.

## Detecção de fraude em cartões de crédito

Das 284.807 transações, 492 são fraudes (0,173%). Classificar todas como normais renderia 99,827% de acurácia e deixaria passar as 492 fraudes. Por isso, a avaliação começa pelo **recall** (fração das fraudes encontradas) e pela **precisão** (fração dos alertas confirmados). O F1 combina as duas medidas pela média harmônica.

## Como reproduzir

Abra [fraudes.ipynb](fraudes.ipynb) no Google Colab por **Arquivo → Fazer upload de notebook** e execute todas as células com CPU e internet. O pandas lê a [base do TensorFlow](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv) diretamente. As tabelas e figuras já estão salvas.

Para reproduzir localmente em Linux com Python 3.12, instale as versões de [requirements.txt](requirements.txt) em um ambiente virtual com `python -m pip install -r requirements.txt` e selecione esse ambiente como kernel no VS Code com a extensão Jupyter. O pacote xgboost-cpu fornece o módulo xgboost. No Colab, use o XGBoost que já vem instalado. Versões diferentes podem alterar os resultados.

## Desenho do experimento

- Mantive Time e as 28 componentes de PCA. Substituí Amount por log1p(Amount) para reduzir a influência de valores extremos e preservar zeros.
- Dividi a base por classe com semente 42 em treino (60%), validação (20%) e teste (20%). Ajustei o StandardScaler dentro dos pipelines de regressão e floresta. O XGBoost usa as variáveis sem padronização.
- Comparei a regressão simples com uma versão balanceada, Random Forest com pesos balanceados e XGBoost com peso calculado pela razão entre normais e fraudes no treino.
- Usei GridSearchCV com três dobras estratificadas para escolher C pelo recall da regressão balanceada. Na validação, comparei os cortes 0,5 e 0,3. Adotei como hipótese aceitar no máximo um falso alerta por acerto, o que exige precisão de 50% ou mais. Entre as opções elegíveis, priorizei recall e usei precisão para desempatar.

## Resultados no teste

VP representa fraudes detectadas, FP indica alertas indevidos e FN conta fraudes perdidas. AP é a precisão média ao longo da curva precisão-recall e independe do corte selecionado.

| Modelo | Corte | VP | FP | FN | Recall | Precisão | F1 | AP |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Logística | 0,5 | 63 | 13 | 35 | 64,29% | 82,89% | 72,41% | 0,7420 |
| Logística | 0,3 | 68 | 21 | 30 | 69,39% | 76,40% | 72,73% | 0,7420 |
| Logística balanceada | 0,5 | 89 | 1.363 | 9 | 90,82% | 6,13% | 11,48% | 0,7256 |
| Logística balanceada | 0,3 | 90 | 2.880 | 8 | 91,84% | 3,03% | 5,87% | 0,7256 |
| Random Forest | 0,5 | 69 | 7 | 29 | 70,41% | 90,79% | 79,31% | 0,8500 |
| Random Forest | 0,3 | 78 | 9 | 20 | 79,59% | 89,66% | 84,32% | 0,8500 |
| XGBoost | 0,5 | 82 | 13 | 16 | 83,67% | 86,32% | 84,97% | 0,8667 |
| **XGBoost** | **0,3** | **84** | **19** | **14** | **85,71%** | **81,55%** | **83,58%** | **0,8667** |

## Por que escolher o XGBoost com corte 0,3?

Na validação, esse corte identificou 79 das 99 fraudes com 18 falsos alertas. Foi o maior recall entre as opções com precisão mínima de 50%. A regressão balanceada recuperou mais fraudes, mas gerou milhares de alertas indevidos no corte 0,3.

Nas 56.962 transações de teste, reduzir o corte do XGBoost de 0,5 para 0,3 capturou **duas fraudes adicionais** e gerou **seis falsos alertas extras**. O F1 caiu. A escolha prioriza cobertura e precisa ser revista se o custo de análise superar a perda evitada. O corte representa um escore ponderado, sem garantia de probabilidade calibrada.

## O que pesou na decisão?

Na amostra de 2.000 transações, V14, V4 e V12 tiveram as maiores contribuições médias absolutas pelo TreeSHAP. Na fraude da linha 14170, V14 (+4,06) e V12 (+1,49) elevaram a margem, enquanto V26 (−1,91) a reduziu. Somando todas as contribuições à base e aplicando a sigmoide, o escore chegou a 0,33270. Essa fraude passaria despercebida com o corte 0,5.

Na linha 18150, V14 também elevou a margem (+3,74), mas a compra era legítima. O exemplo mostra por que uma variável isolada é insuficiente para confirmar fraude. A transformação por PCA impede atribuir esses efeitos a comportamentos específicos.

## Extensões em relação à aula

Separei validação e teste, comparei os dois limiares em todos os pipelines, acrescentei uma restrição de precisão e conferi numericamente se a soma dos valores SHAP reproduz cada escore explicado. Também coloquei um falso alerta ao lado de uma fraude real para analisar o custo do corte.

A base contém 1.081 repetições exatas além da primeira ocorrência. Sem identificador de transação, mantive os registros. Repetições entre partições podem elevar as métricas. Uma avaliação futura deve agrupar linhas idênticas e reservar um período posterior para testar mudanças no padrão das fraudes.
