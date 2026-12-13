# Avito Bootcamp Ranking

Решение задачи ранжирования объявлений по NDCG@10.

## Запуск

1. Установите Python 3.11 или новее.
2. Создайте и активируйте виртуальное окружение:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

3. Установите зависимости:

```bash
pip install -r requirements.txt
```

4. Поместите `train.csv.gz` и `test.csv.gz` в одну папку с ноутбуком.
5. Запустите JupyterLab:

```bash
jupyter lab
```

6. Откройте `solution.ipynb` и выполните все ячейки по порядку.

Ноутбук самостоятельно:

- читает и подготавливает данные;
- создаёт числовые, исторические и текстовые признаки;
- проводит временную валидацию;
- обучает Huber-регрессию, L2-регрессию и классификаторы открытия и контакта;
- формирует ранговый ансамбль четырёх моделей;
- сохраняет `submission.csv`, `submission-top10.txt` и `validation.json`.

Временная проверка на последнем дне train: `0.29497018` NDCG@10.

## Упаковка прогноза

Если требуется повторно упаковать полный прогноз, удалите старый `submission-top10.txt` и выполните:

```bash
python pack_submission.py submission.csv --candidates test.csv.gz --output submission-top10.txt
```

`packed_sample_submission.csv` содержит пример упакованного ответа из комплекта задания.

При необходимости пути к данным и результатам меняются в первой ячейке через `DATA_DIR` и `OUTPUT_DIR`. Чтобы пропустить валидацию, установите `VALIDATE = False`.

На macOS для LightGBM может понадобиться:

```bash
brew install libomp
```
