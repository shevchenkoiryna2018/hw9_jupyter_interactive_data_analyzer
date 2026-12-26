# ДЗ №9 — Jupyter Interactive Data Analyzer

Інтерактивний аналіз та візуалізація даних із CSV-файлів за допомогою Pandas, Matplotlib та ipywidgets.

## Встановлення залежностей

```bash
pip install -r requirements.txt
```

## Запуск

1. Відкрити `interactive_data_analyzer.ipynb` у PyCharm або Jupyter Notebook.
2. Запустити першу Code Cell.
3. Ввести шлях до CSV-файлу та натиснути `Load CSV`.
4. Запустити другу Code Cell.
5. Обрати параметр, товщину лінії та діапазон даних.

Для завантаження іншого CSV-файлу достатньо змінити шлях та натиснути `Load CSV`. Повторно запускати клітинки не потрібно.

## Набори даних

- `data/electricity_data_kwh.csv` — дані про споживання електроенергії.
- `data/sensor_data.csv` — згенеровані дані показників датчиків (50 записів).