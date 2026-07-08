# MCMEG-REMPTO — Benchmark CNNs

Resultados exportados do MLflow para o benchmark de arquiteturas de deep learning (ResNet18, ResNet50, ResNet152, DenseNet121, MobileNetV2 e o foundation model histopatológico Phikon) aplicadas a classificação de resposta a tratamento (Resistente/Sensível) em imagens de histopatologia.

Este repositório contém os **resultados exportados e agregados**, não os pesos brutos dos modelos nem os artefatos completos do MLflow (que somam dezenas de GB e incluem checkpoints `.pt`/`.pth` acima do limite de tamanho de arquivo do GitHub). Ele existe para disponibilizar os números e figuras usados no paper de forma leve, versionada e citável.

## Conteúdo

| Arquivo/pasta | Descrição |
|---|---|
| `summary.xlsx` | Resumo por run: acurácia de ensemble/student, recall por classe, AUC, balanced accuracy. |
| `metrics.xlsx` | Todas as métricas por run (treino, validação, teste, por fold, por classe). |
| `params.xlsx` | Hiperparâmetros de cada run (arquitetura, learning rate, batch size, CV folds, etc.). |
| `artifacts.xlsx` | Lista de artefatos (arquivos) registrados por run no MLflow, com caminho e tamanho. |
| `mlflow_results.csv` / `mlflow_results.xlsx` | Export consolidado bruto de todos os runs do MLflow. |
| `experiments.json` | Metadados completos dos experimentos e runs em formato JSON. |
| `figures/` | Curvas ROC e matrizes de confusão (ensemble e student) por run, nomeadas como `<Arquitetura>__<run_name>__<tipo_de_figura>.png`. |

## Contexto

Estes resultados sustentam o estudo sobre vazamento de dados em nível de paciente (*patient-level data leakage*) e desbalanceamento de classes na avaliação de modelos de deep learning em patologia computacional. O pipeline completo passou por três rodadas experimentais:

1. **Round 1** — split aleatório em nível de imagem (com vazamento de paciente).
2. **Round 2** — split correto por paciente (`GroupShuffleSplit`), expondo desbalanceamento severo de classes.
3. **Round 3** — correção do desbalanceamento (loss ponderada por classe + seleção de checkpoint por balanced accuracy) no MobileNetV2, seguida de benchmark contra o Phikon (linear probe congelado vs. fine-tuning parcial).

## Reprodutibilidade

Todos os runs foram rastreados via [MLflow](https://mlflow.org/) (servidor local, backend SQLite, artefatos em disco). Os identificadores de run (`run_id`, `run_name`) em `metrics.xlsx`/`params.xlsx`/`experiments.json` permitem rastrear cada número reportado no paper até seu experimento de origem.
