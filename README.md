# ProfitPredictML

Решение задачи прогнозирования дохода клиента с оптимизацией WMAE.

## Состав репозитория

- `income_prediction_wmae.ipynb` - полный путь от исходных данных до submit;
- `artifacts/submission.csv` - финальный submit;
- `requirements.txt` - зафиксированные зависимости.

## Данные

Создайте каталог `data/` и поместите в него выданные организаторами файлы:

- `train.csv`;
- `test.csv`;
- `sample_submission.csv`;
- `feature_description.csv`.

Исходные данные не включены в репозиторий.

## Запуск

Требуется Python 3.12.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter nbconvert --to notebook --execute income_prediction_wmae.ipynb \
  --output income_prediction_wmae.executed.ipynb \
  --ExecutePreprocessor.timeout=-1
```

После выполнения финальный файл будет сохранён в `artifacts/submission.csv`.
