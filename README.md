# Домашки по курсу "Программные инструменты анализа данных в задачах ИБ" (УрФУ)

Бердюгин Кирилл Александрович, РИ-431002.
Тема: антифрод (поиск мошеннических транзакций по банковским картам).

## ДЗ 1
Ноутбук с постановкой задачи, выбором метрики и EDA: [HW_1/hw_1_antifraud_eda.ipynb](HW_1/hw_1_antifraud_eda.ipynb)

## Данные
Используется датасет Sparkov (`fraudTest.csv`, ~555 тыс. транзакций, ~143 МБ). В репозиторий сам csv не залит, потому что он больше лимита гитхаба, но в ноутбуке есть ячейка, которая сама его скачивает:
https://huggingface.co/SquareBracket/fraud_detection/resolve/main/fraudTest.csv

## Как запустить
Локально:
```bash
pip install -r requirements.txt
jupyter notebook HW_1/hw_1_antifraud_eda.ipynb
```
Либо можно просто открыть ноутбук в Google Colab.
