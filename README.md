# Detecção de Fraudes em Transações Financeiras

## Contexto
Em um cenário onde milhares de transações financeiras ocorrem a cada segundo, a fraude representa uma ameaça constante.  
A identificação precisa e ágil de comportamentos suspeitos é fundamental para proteger instituições e clientes.  

Este projeto foi desenvolvido para transformar um conjunto de dados realista do Kaggle em uma solução completa: desde o pré-processamento até o deploy de um modelo de Machine Learning otimizado e pronto para uso via API.

## Objetivo
- Detectar transações fraudulentas com alta precisão.
- Criar um pipeline de dados integrando engenharia e ciência de dados.
- Garantir escalabilidade e aplicabilidade prática da solução.

## Bibliotecas Utilizadas
- **pandas** — manipulação de dados
- **numpy** — operações numéricas
- **seaborn** e **matplotlib.pyplot** — visualização de dados
- **scikit-learn** (`sklearn.ensemble`, `sklearn.linear_model`, `sklearn.tree`, `sklearn.metrics`, `sklearn.model_selection`, `sklearn.preprocessing`) — modelagem, avaliação e pré-processamento
- **xgboost** — modelo de gradiente boosting otimizado
- **lightgbm** — modelo de boosting eficiente
- **imblearn.combine**, **imblearn.over_sampling**, **imblearn.under_sampling** — técnicas de balanceamento de classes
- **warnings** — controle de mensagens e avisos

## Pipeline da Solução
1. **Coleta de Dados**  
   Dataset *Credit Card Fraud Detection* do Kaggle.
2. **Análise Exploratória**  
   Estatísticas descritivas, visualizações e identificação de padrões.
3. **Pré-processamento**  
   Limpeza, tratamento de valores ausentes, normalização e balanceamento de classes.
4. **Treinamento de Modelos**  
   Testes com múltiplos algoritmos, incluindo XGBoost e LightGBM.
5. **Avaliação**  
   Métricas como acurácia, precisão, recall e F1-score.
6. **Deploy**  
   Modelo exportado e pronto para integração em API.

## Resultados
- Alta acurácia e recall para detecção de fraudes.
- Redução significativa de falsos negativos.
- Pipeline replicável para outros conjuntos de dados.

## Como Executar
1. Clone o repositório:
   ```bash
   git clone https://github.com/seuusuario/fraud-detection.git
   cd fraud-detection
