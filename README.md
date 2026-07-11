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
- `sample_submission.csv`.

Исходные данные не включены в репозиторий.

## Алгоритм

- признаки дат переводятся в календарные числа;
- две модели CatBoost с функцией потерь Huber обучаются с разными `random_seed`, их прогнозы усредняются;
- при наличии зарплаты или средней выплаты прогноз осторожно корректируется этими признаками;
- качество проверяется по WMAE на трёх последних месяцах train с обучением только на предыдущих месяцах.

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
