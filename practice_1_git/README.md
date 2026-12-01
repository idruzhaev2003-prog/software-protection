# Super Project v2.0

Практическая работа 1 — Git и организация проекта.

Дружаев И.М., группа 25-КМ-ИБ1.

[Отчёт Word](report/ПЗ1_Чертоганов_Дружаев_25-КМ-ИБ1.docx)

## Запуск

```sh
python3 main.py
```

Результат: `Hello, Student!`.

## Выполнение

Создана ветка `feature/add_greeting`, выполнено fast-forward-слияние.
Для `hotfix/readme_update` воспроизведён конфликт заголовка README; оставлена версия v2.0.
Ветка `feature/config` слита через `--no-ff`, конфигурация сохранена в `config.ini`.

## Результаты

[Журнал команд](results/git-session.txt) · [Маркеры конфликта](results/conflict.txt).

Первые три коммита:

- `f044919 Initial commit`
- `a5378a5 feat: initial project structure added`
- `646621d feat: add personalized greeting function`

После выполнения заданий папка практической переименована в `practice_1_git`.
Граф разработки доступен через `git log --oneline --graph --all` из корня репозитория.
