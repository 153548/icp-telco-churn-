# ИЦП: Прогнозирование оттока клиентов (Telco Customer Churn)

Учебный проект по дисциплине «Индивидуальный цифровой проект» (СИИ, 5 семестр).
* **Студент:** Пяткин Иван Александрович
* **Группа:** ОБ-СИИ24

## Постановка задачи
* **Тип задачи:** Бинарная классификация (`Churn`: уйдет клиент или останется).
* **Датасет:** [Telco Customer Churn (Kaggle)](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
* **Цель:** Заранее выявлять клиентов с высоким риском оттока для удержания их с помощью целевых предложений.

## Структура репозитория
```text
icp-telco-churn/
├── data/
│   ├── raw/                  # Исходный датасет (не изменяется)
│   │   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│   └── processed/            # Очищенные данные после аудита
│       └── telco_churn_cleaned.csv
├── notebooks/
│   └── 02_data_audit.ipynb   # Ноутбук с первичным аудитом данных (Этап 2)
├── reports/
│   └── figures/              # Сохраненные графики распределений и boxplot
├── .gitignore
├── requirements.txt
└── README.md
