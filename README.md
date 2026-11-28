# Sona Journal — клиент (Flutter: Android, Windows, Linux)

Клиент к **Sona Journal API** (`../openapi.json`, v0.1.0) — школьный электронный журнал.

## Запуск

```bash
flutter pub get
flutter run -d linux          # Linux (нужны clang, cmake, ninja, pkg-config, gtk3-devel)
flutter run -d windows        # Windows (собирать нужно на Windows с Visual Studio)
flutter run -d <android-id>   # Android
flutter build apk --release   # APK
flutter build windows         # Windows .exe
flutter build linux --release # Linux: build/linux/x64/release/bundle/sona_journal
```

Адрес сервера по умолчанию `http://localhost:8787`, его можно сменить на экране входа (кнопка «Сервер»).
В эмуляторе Android для локального сервера используйте `http://10.0.2.2:8787`.

## Языки, тема и стиль

- Языки: русский, кыргызча, English. Меняются на экране входа (значок перевода) или в «Профиль → Настройки».
- Тема: как в системе, светлая или тёмная. Эффект стекла (размытие) можно отключить на слабых устройствах.
- Стиль Liquid Glass: полупрозрачные панели с размытием фона (`lib/theme/glass.dart`), работает на всех платформах.
- Переводы лежат в `lib/l10n/app_*.arb` (шаблон — `app_ru.arb`). После правки ARB код генерируется автоматически
  при `flutter run`/`build` или вручную: `flutter gen-l10n`.

## Настройка «Учителя видят оценки всех классов»

Серверная настройка `teachers_view_all_grades` (`GET/PATCH /api/settings`).
- Администратор включает её в «Профиль → Настройки → Настройки школы».
- Учитель при включённой настройке выбирает в «Журнале» любой класс и предмет. Чужие уроки открываются
  только для просмотра. Значение перечитывается при каждом открытии журнала.
- Учитель и администратор могут открыть карточку ученика (дневник, оценки, посещаемость, табель):
  нажатием на ученика в списке класса или на имя в журнале.
- Если сервер не знает `/api/settings` (404), настройка считается выключенной.

## Структура

```
lib/
  api/models.dart          модели из components/schemas
  api/api_client.dart      SonaApi — все эндпоинты, Bearer JWT, ApiException
  state/session.dart       сессия: адрес сервера, токен (shared_preferences), /auth/me
  state/settings.dart      язык, тема, эффект стекла (shared_preferences)
  theme/glass.dart         тема Liquid Glass: GlassPanel, GlassBackground, GlassScaffold, showGlassDialog
  l10n/                    ARB-переводы ru/ky/en и сгенерированный AppLocalizations; labels.dart — подписи enum и валидаторы
  widgets/common.dart      AsyncView, выбор периода, чипы оценок/посещаемости, валидаторы
  screens/
    login_screen.dart      вход, создание первого администратора (/auth/setup), адрес сервера
    home_shell.dart        навигация по ролям (NavigationRail на широком экране, NavigationBar на узком)
    profile_screen.dart    профиль, смена пароля, выход
    settings_screen.dart   язык, тема, эффект стекла
    admin/                 пользователи, классы, предметы, учебная нагрузка
    teacher/               уроки, карточка урока (оценки + посещаемость), журнал класса
    student/student_area.dart  дневник, оценки, посещаемость, табель (ученик и родитель)
```






## Разделы по ролям

| Роль | Разделы |
|---|---|
| admin | Пользователи, Классы, Предметы, Нагрузка, Журнал, Профиль |
| teacher | Уроки, Журнал, Классы, Профиль |
| student / parent | Дневник, Оценки, Посещаемость, Табель, Профиль (у родителя — выбор ребёнка) |



The "First run" button is now hidden in a normal build. It only appears in a dev build or when the app is built with IsFirstRun. flutter analyze found no issues, and all 91 tests pass with and without IsDev.

- lib/state/session.dart: added the Session.allowFirstRun setting. It's on in a dev build or when IsFirstRun=true is passed.
- lib/screens/login_screen.dart: the button is shown only when that setting is on. Without it, the screen can't switch into setup mode.

flutter run                                # Production: no server address, no "First run"
flutter run --dart-define=IsFirstRun=true  # Production + "First run" button (to create the admin)
flutter run --dart-define=IsDev=true       # dev: everything available
