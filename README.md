# Шығармашылық апталығы — сайт на GitHub Pages

Один файл `index.html` (3D-юрта и все данные внутри). Сборка не нужна.

## Как опубликовать (через браузер)

1. На github.com нажми **New repository**, имя например `yurt-week`, тип **Public**, **Create repository**.
2. На странице репозитория: **Add file → Upload files**, перетащи `index.html`, `.nojekyll` и `README.md` (сначала распакуй zip). Нажми **Commit changes**.
3. **Settings → Pages**. В поле *Source* выбери **Deploy from a branch**, ветку **main**, папку **/ (root)**, нажми **Save**.
4. Через 1–2 минуты сайт откроется по адресу `https://ТВОЙ-ЛОГИН.github.io/yurt-week/`.

## Через git

```bash
git init
git add .
git commit -m "site"
git branch -M main
git remote add origin https://github.com/ТВОЙ-ЛОГИН/yurt-week.git
git push -u origin main
```
Дальше — шаг 3 выше.

## Заметки

- Файл весит около 9 МБ, это в пределах лимитов GitHub (в браузер можно грузить файлы до 25 МБ).
- Для 3D нужен интернет: библиотека three.js подгружается с cdnjs.
- Тексты, даты и мероприятия меняются в блоке `CONFIG` в начале скрипта в `index.html`. Можно править прямо на GitHub (значок карандаша) и сохранять, сайт обновится сам.
