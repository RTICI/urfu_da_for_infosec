# ДЗ по "Программные инструменты анализа данных в задачах ИБ"

Бердюгин Кирилл Александрович, РИ-431002.
Тема: антифрод (поиск мошеннических транзакций по банковским картам).

## ДЗ 1
Ноутбук с постановкой задачи, выбором метрики и EDA: [HW_1/hw_1_antifraud_eda.ipynb](HW_1/hw_1_antifraud_eda.ipynb)

## ДЗ 2
Ноутбук с бейзлайнами, градиентным бустингом, подбором гиперпараметров и интерпретацией (SHAP и permutation importance): [HW_2/hw_2_antifraud_modeling.ipynb](HW_2/hw_2_antifraud_modeling.ipynb)

## Данные
Используется датасет Sparkov (`fraudTest.csv`, ~555 тыс. транзакций, ~143 МБ). В репозиторий сам csv не залит, потому что он больше лимита гитхаба, но в ноутбуках есть ячейка, которая сама его скачивает:
https://huggingface.co/SquareBracket/fraud_detection/resolve/main/fraudTest.csv

## Как запустить
Локально:
```bash
pip install -r requirements.txt
jupyter notebook HW_2/hw_2_antifraud_modeling.ipynb
```
Либо можно просто открыть любой из ноутбуков в Google Colab.
