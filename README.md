# РИ Shaman king: Отражения — сайт для Vercel

## Содержимое архива
- `index.html` — исправленная страница сайта.
- `assets/background.jpg` — загруженное вами изображение, используемое как фон.
- `supabase-setup.sql` — SQL для таблицы заявок и RLS-политик.
- `README.md` — инструкция.

## Публикация на Vercel
1. Распакуйте архив на компьютере.
2. Загрузите всю папку `shaman-king-vercel-ready` в GitHub (важно: вместе с папкой `assets`).
3. В Vercel нажмите Add New → Project и импортируйте репозиторий.
4. Выберите Framework Preset: Other. Для обычного статического HTML команда сборки не нужна.
5. Нажмите Deploy.

Файл `index.html` должен находиться в корне проекта, а папка `assets` — рядом с ним. Не загружайте только один HTML, иначе фон не найдётся.

## Настройка Supabase (для входа и регистрации заявок)
1. Откройте Supabase → Project Settings → API.
2. Скопируйте Project URL и Publishable key (или anon public key).
3. В `index.html` найдите `SUPABASE_URL` и `SUPABASE_ANON_KEY` и замените значения `YOUR_...`.
4. Откройте SQL Editor в Supabase, вставьте `supabase-setup.sql` и выполните.
5. В Authentication → URL Configuration добавьте домен Vercel в Site URL и Redirect URLs.

Не вставляйте в HTML секретный `service_role` key. Publishable/anon key предназначен для клиентского кода, а безопасность строк обеспечивается RLS.

## Примечания
- Фон использует локальный файл `assets/background.jpg`, поэтому он будет загружаться вместе с сайтом.
- Даты, площадки и количество мест в карточках — демонстрационные; обновите их перед запуском.
- Раздел «Участники» не показывает чужие личные данные.
- Авторизация и отправка заявок заработают после настройки Supabase и создания таблицы.
