# Previsão de partidas de tênis da ATP com XGBoost

> 🇬🇧 [English summary below](#english-summary)

Modelo de machine learning que estima o vencedor de partidas de tênis profissional e simula a chave inteira de um torneio. Usamos o modelo para prever o **Rolex Paris Masters 2025** a partir da rodada de 64 e comparamos com os resultados reais: **60% de acerto nas 55 partidas**, com o campeão previsto corretamente.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-gradient_boosting-orange)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

📄 **[Artigo completo (PDF)](docs/artigo.pdf)**

---

## Resultados

| Métrica | Valor |
| --- | --- |
| Acurácia no treino | 68,7% |
| Acurácia no teste (temporadas 2024 e início de 2025) | **67,9%** |
| Simulação do Paris Masters 2025 (55 partidas) | **60,0%** |

O teto de previsibilidade no tênis profissional costuma ser estimado entre 70% e 75%, por causa dos fatores aleatórios do esporte.

![Resumo da validação](docs/img/Resumo_Modelo.png)

| Previsão do modelo (semifinais) | Resultado real |
| --- | --- |
| ![Semis previstas](docs/img/Semis_Modelo.png) | ![Semis reais](docs/img/Semis_Real.png) |

---

## Como funciona

1. **Dados:** partidas da ATP de 1985 ao início de 2025, incluindo qualificatórias e Challengers. São cerca de 100 mil partidas depois da limpeza.
2. **Limpeza:** remoção de W.O. e desistências precoces, que distorcem as estatísticas de pontos.
3. **Sem vazamento de dados:** os jogadores são sorteados para as posições "Player 1" e "Player 2". Com colunas fixas de "vencedor" e "perdedor", o modelo aprenderia a posição e não o tênis.
4. **Features com janelas deslizantes:** para cada partida, o estado de cada jogador é calculado só com o que aconteceu antes dela, nos últimos *k* jogos (*k* ∈ {3, 10, 25, 50}). Depois tudo vira diferença entre os dois jogadores.

   | Feature | O que mede |
   | --- | --- |
   | `ELO_SURFACE` | rating ELO considerando só partidas na mesma superfície |
   | `ELO_GRAD_LAST_K` | se o jogador está subindo ou caindo de nível nos últimos *k* jogos |
   | `DOMINANCE_RATIO` | pontos ganhos no saque em relação aos pontos ganhos na devolução |
   | `P_SERVE_WIN` / `P_RET_WIN` | aproveitamento no saque e na devolução |
   | `H2H_DIFF` | histórico de confronto direto |

5. **Divisão temporal:** 95% das partidas mais antigas para treino e 5% mais recentes para teste. O modelo nunca vê o futuro.
6. **Modelo:** XGBoost, escolhido depois de comparar com Random Forest. Os hiperparâmetros foram ajustados com busca em grade e validação cruzada de 5 folds (`n_estimators=250`, `learning_rate=0.04`, `max_depth=5`, `subsample=0.9`, `reg_lambda=5`).
7. **Simulação do torneio:** o notebook `4.PredictParisInterativo.ipynb` monta a chave do Paris Masters 2025, prevê cada rodada com o modelo treinado, avança os vencedores e, no fim, compara tudo com os resultados reais.

---

## Estrutura

```
0.CleanData.ipynb               # limpeza e junção dos dados brutos
1.CreateDataset.ipynb           # cálculo das features com janelas deslizantes
2.TrainModel.ipynb              # treino, comparação de modelos e avaliação
3.Predict.ipynb                 # previsão entre dois jogadores quaisquer
4.PredictParisInterativo.ipynb  # simulação e validação do Paris Masters 2025
train.py, trainHyperparameters.py
utils/                          # atualização das estatísticas e do ELO por partida
hyperparameters/                # busca dos parâmetros do ELO e do XGBoost (logs)
models/best_final_xgb_model.json
docs/                           # artigo e imagens
```

## Como rodar

```bash
conda env create -f environment.yml
conda activate tennisAI
```

Os dados não estão no repositório. Baixe os arquivos de partidas, jogadores e rankings do dataset público de Jeff Sackmann ([tennis_atp](https://github.com/JeffSackmann/tennis_atp)) para a pasta `data/` (`data/all/`, `data/qual_chall/`, `data/rankings/`, `data/atp_players.csv`) e rode os notebooks na ordem de 0 a 4. Para só testar previsões, o modelo treinado já está em `models/`.

---

## Créditos

- **Autores:** Bruno Correa Borges Silva ([@BrunoCorrea39](https://github.com/BrunoCorrea39)) e Thomaz Maldonado Bonfim, na disciplina de Sistemas Inteligentes (Engenharia de Computação, UTFPR Apucarana, 2025/2).
- **Base do código:** o pipeline de cálculo de estatísticas e ELO (`utils/`, `train.py`, `hyperparameters/`) veio de um projeto open source de previsão de Wimbledon com XGBoost, publicado por um criador de conteúdo de programação. Não conseguimos recuperar o link original. A partir dele, adaptamos a limpeza, o treino e as previsões (notebooks 0 a 3) para incluir as qualificatórias, os Challengers e a temporada 2025, e desenvolvemos do zero a simulação interativa do Paris Masters com validação contra os resultados reais (notebook 4), a análise dos resultados e o artigo.
- **Dados:** [Jeff Sackmann / tennis_atp](https://github.com/JeffSackmann/tennis_atp), licença CC BY-NC-SA 4.0.

> Projeto acadêmico. Não use para apostas.

---

## English summary

An XGBoost model that predicts ATP match winners and simulates a full tournament bracket. Features are computed with sliding windows over each player's last 3/10/25/50 matches (surface ELO, ELO trend, serve/return dominance, head-to-head), player positions are randomized to avoid leakage, and the train/test split is strictly temporal. Test accuracy was **67.9%**, and the simulation of the **2025 Paris Masters** from the round of 64 hit **60% of 55 matches**, including the champion. Built by Bruno Correa Borges Silva and Thomaz Maldonado Bonfim (UTFPR) on top of an open-source Wimbledon prediction pipeline (original link lost): we adapted the cleaning, training and prediction notebooks and built the Paris Masters bracket simulation and validation from scratch. Data from Jeff Sackmann's tennis_atp (CC BY-NC-SA 4.0).
