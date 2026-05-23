# Публикация теста в интернете (Render, бесплатно)

## Ссылки после публикации

| Роль | Адрес |
|------|--------|
| Участник | `https://ВАШ-СЕРВИС.onrender.com/` |
| Администратор | `https://ВАШ-СЕРВИС.onrender.com/admin/login` |

Пароль администратора по умолчанию: `admin123` (смените в настройках Render → Environment → `ADMIN_PASSWORD`).

## Шаги (один раз)

1. Зарегистрируйтесь на [render.com](https://render.com) и [github.com](https://github.com).
2. Создайте на GitHub пустой репозиторий (например `teacher-burnout-test`).
3. В папке проекта выполните:

```powershell
cd C:\Users\nv202\teacher-burnout-test
git init
git add .
git commit -m "Web test app"
git branch -M main
git remote add origin https://github.com/ВАШ_ЛОГИН/teacher-burnout-test.git
git push -u origin main
```

4. В Render: **New → Blueprint** → подключите репозиторий → файл `render.yaml` подхватится автоматически.
5. Дождитесь статуса **Live** и откройте URL сервиса.

## Локальный запуск (без интернета)

```powershell
py -m pip install -r requirements.txt
py web_app.py
```

Откройте http://127.0.0.1:5000/ (участник) и http://127.0.0.1:5000/admin/login (администратор).

## Важно

На бесплатном Render диск может очищаться при перезапуске — для постоянного хранения большого числа результатов рассмотрите платный тариф или внешнюю БД.
