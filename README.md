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

- полностью пустые в test признаки удаляются, даты переводятся в календарные числа;
- модели CatBoost с функцией потерь Huber обучаются с двумя наборами параметров и двумя `random_seed`, прогнозы усредняются;
- небольшая часть прогноза берётся от дополнительной модели без дат и нестабильных признаков;
- отдельные модели прогнозируют вес WMAE и сторону дохода относительно центра весов;
- при наличии `salary_6to12m_avg` прогноз дополнительно уточняется по зарплате;
- качество проверяется по WMAE: обучение идёт на январе–марте, проверка — сразу на апреле–июне.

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
