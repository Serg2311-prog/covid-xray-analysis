# Анализ метаданных COVID-19 Chest X-Ray Dataset

Учебный итоговый проект по дисциплине «Инфраструктура Big Data».

## Цель

Разработать аналитическую систему эпидемиологического мониторинга COVID-19 на основе метаданных рентгеновских снимков с использованием PySpark и Spark SQL.

## Краткое описание задачи

Проект загружает `metadata.csv`, выполняет очистку и оценку качества данных, считает пять обязательных SQL-запросов, применяет UDF, сохраняет результат в Parquet и строит визуализации. Анализируются только метаданные, без постановки медицинских диагнозов по изображениям.

## Источник данных

- Репозиторий: [ieee8023/covid-chestxray-dataset](https://github.com/ieee8023/covid-chestxray-dataset)
- Файл: `metadata.csv`
- В проекте используется копия метаданных в `data/metadata.csv`. Изображения не загружаются.
- Лицензия `metadata.csv`: **CC BY-NC-SA 4.0** (по заявлению авторов набора; учебное некоммерческое использование).
- Рекомендуемая атрибуция: Cohen J.P., Morrison P., Dao L. *COVID-19 image data collection* (2020).

Обновление файла:

```powershell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/ieee8023/covid-chestxray-dataset/master/metadata.csv" -OutFile "data\metadata.csv"
```

## Технологии

- Python 3.11+ (проверено на 3.13)
- PySpark 4.0.5 (локальный режим `local[2]`)
- Spark SQL, DataFrame API, UDF
- pandas, pyarrow, matplotlib, seaborn
- Jupyter Notebook
- JDK 17+

## Структура проекта

```text
covid-xray-analysis/
├── analysis.ipynb
├── presentation.pdf
├── README.md
├── requirements.txt
├── .gitignore
├── .gitattributes
├── data/
│   └── metadata.csv
└── results/
    ├── summary.csv
    ├── diagnosis_stats.csv
    ├── figures/
    │   ├── age_distribution.png
    │   ├── diagnosis_distribution.png
    │   ├── diagnosis_view_heatmap.png
    │   ├── missing_values_before.png
    │   └── temporal_trends.png
    └── parquet/
        └── covid_meta/
```

## Требования к окружению

- Windows PowerShell
- Python 3.11+
- JDK 17+ (`JAVA_HOME`)
- Для записи Parquet на Windows: Hadoop `winutils.exe` (`HADOOP_HOME`)

Notebook сам ищет Java в таком порядке:

1. переменная `JAVA_HOME`;
2. каталоги `jdk*` внутри `.\.jdk\`;
3. каталоги `jdk*` внутри `%USERPROFILE%\tools\`.

Аналогично для Hadoop/`winutils`: `HADOOP_HOME`, затем `.\.hadoop\`, затем `%USERPROFILE%\tools\hadoop`.

На Windows при путях с кириллицей notebook автоматически использует short path для Spark.

### Пример подготовки Java и winutils

```powershell
# JDK 17 (портативный Temurin) — распаковать в %USERPROFILE%\tools\jdk-17...
# winutils: положить winutils.exe и hadoop.dll в %USERPROFILE%\tools\hadoop\bin\
# либо использовать локальные .\.jdk\ и .\.hadoop\ (если есть)

$env:JAVA_HOME = (Get-ChildItem "$env:USERPROFILE\tools" -Directory -Filter "jdk*").FullName | Select-Object -First 1
$env:HADOOP_HOME = "$env:USERPROFILE\tools\hadoop"
$env:PATH = "$env:JAVA_HOME\bin;$env:HADOOP_HOME\bin;" + $env:PATH
```

## Установка зависимостей

```powershell
cd covid-xray-analysis
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Запуск

```powershell
.\.venv\Scripts\Activate.ps1
# JAVA_HOME / HADOOP_HOME должны быть заданы (см. выше)
python -m notebook analysis.ipynb
```

Выполните все ячейки сверху вниз (Kernel → Restart & Run All). Менять исходный код не требуется.

После успешного выполнения обновляются:

- `analysis.ipynb` с результатами
- `results/figures/*.png`
- `results/parquet/covid_meta/`
- `results/summary.csv`
- `results/diagnosis_stats.csv`

## Краткие результаты

По фактическому прогону notebook:

- исходных записей: **950**
- уникальных пациентов: **472**
- диагностических категорий после унификации: **13**
- записей COVID-19: **584** (~61.5%)
- пропуски до очистки: age ≈ 25%, date ≈ 30%

Основные выводы:

1. Число снимков больше числа пациентов.
2. COVID-19 доминирует в нормализованной разметке.
3. Возраст и дата имеют заметную неполноту; часть дат задана только годом.
4. Помесячная динамика отражает наполнение публичного датасета, а не заболеваемость населения.
5. Распределение проекций и диагнозов описательное, без причинно-следственных выводов.

## Основные ограничения

- Датасет нерепрезентативен для населения и клинической практики.
- Анализ выполняется только по метаданным.
- Заполнение возраста медианой не используется в ранжировании «топ по возрасту».
- На Windows для Spark нужны JDK и (для Parquet) winutils; пути с кириллицей обрабатываются через short path.

## Презентация

Три слайда (16:9): архитектура, ключевые статистики, визуализации и выводы.

[presentation.pdf](presentation.pdf) — презентация по требованиям ТЗ.
