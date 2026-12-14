# sfh-schedule

Публичное расписание отправлений СФХ (sfh.importmarket.space)

Страница `index.html` читает расписание из `data.json`. Файл — JSON-массив записей. Пока расписание не сверено, массив пустой.

Формат записи:

```json
{"party":"44СФХ","departure":"YYYY-MM-DD","arrival":"YYYY-MM-DD"}
```

- `party` — партия
- `departure` — дата отправки, `YYYY-MM-DD`
- `arrival` — дата прибытия, `YYYY-MM-DD`
