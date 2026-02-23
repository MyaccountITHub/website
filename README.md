# 📚 Страница книг

Многостраничный сайт книжного магазина. Учебный проект — КТ 4.

## Страницы сайта

| Файл | Описание |
|------|----------|
| `index.html` | Главная страница с хитами продаж |
| `catalog.html` | Каталог книг с фильтрами по жанру |
| `about.html` | О нас: история, статистика, команда |
| `contacts.html` | Контакты и форма обратной связи |
| `style.css` | Все стили сайта |

## История Git

```
* cb92e50 (HEAD -> main)  merge: слияние ветки new-design в main
|\
| * b577ef3 (new-design)  new-design: добавлены стили страниц
|/
* b9f58e9                 feat: добавлены страницы каталога, о нас и контактов
* eb6c963                 Initial commit: добавлены index.html и style.css
```

## Как опубликовать на GitHub (шаги 7–10)

```bash
# 1. Создать репозиторий на github.com (кнопка «New repository»)
# 2. Подключить удалённый репозиторий:
git remote add origin https://github.com/ВАШ_ЛОГИН/kt4-site.git

# 3. Отправить код:
git push -u origin main

# 4. Поделиться доступом (шаг 8):
#    GitHub → Settings → Collaborators → Add people → введите логин партнёра

# 5. Опубликовать исходный код (шаг 10):
#    GitHub → Settings → Pages → Source: Deploy from branch → main → Save
#    Сайт будет доступен по адресу: https://ВАШ_ЛОГИН.github.io/kt4-site/
```

## Роли при командной работе

| Роль | Задачи |
|------|--------|
| **Разработчик 1** | index.html, style.css (base), ветка main |
| **Разработчик 2** | catalog.html, about.html, contacts.html, ветка new-design |

---
© 2026 Страница книг
