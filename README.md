# Models Training

Scripts para treinar os modelos de análise de sentimento.

## Estrutura

```
models-training/
├── baseline_model.py      # Definição do modelo baseline (DNN Pool)
├── production_model.py    # Definição do modelo produção (BiLSTM)
├── train_baseline.py      # Script de treino do baseline
├── train_production.py    # Script de treino de produção
├── run_training.py        # Script principal para executar treinos
└── README.md             # Este arquivo
```

## Como usar

### 1. Treinar apenas o modelo baseline:
```bash
cd models-training
python run_training.py --model baseline
```

### 2. Treinar apenas o modelo de produção:
```bash
cd models-training
python run_training.py --model production
```

### 3. Treinar ambos os modelos:
```bash
cd models-training
python run_training.py --model both
```

### 4. Especificar arquivo de dados:
```bash
cd models-training
python run_training.py --model baseline --data caminho/para/Reviews.csv
```

## Execução individual

Você também pode executar os scripts individualmente:

```bash
cd models-training
python train_baseline.py      # Treina só o baseline
python train_production.py    # Treina só a produção
```

## MLflow Tracking

Todos os treinos são automaticamente registrados no MLflow:
- **URI**: https://mlflow-server-273169854208.us-central1.run.app
- **Runs**: baseline_dnn_pool e production_bilstm64_dnn
- **Métricas**: Loss, accuracy, F1, ROC-AUC, threshold ótimo
- **Parâmetros**: Todos os hiperparâmetros dos modelos

## Modelos salvos

Os modelos treinados são salvos em:
- `../models/baseline_dnn_pool.keras`
- `../models/production_bilstm64_dnn.keras`# deeplearning-infnet-project-models
