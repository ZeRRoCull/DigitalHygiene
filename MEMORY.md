# MEMORY.md — Прогресс выполнения плана

> Этот файл ведётся автоматически. Обновляй после каждого завершённого этапа.

---

## Статус проекта

**Текущая фаза:** Инициализация репозитория и планирование  
**Общий прогресс:** 0%  
**Последнее обновление:** 2026-12-18

---

## Фазы плана

| # | Фаза | Описание | Статус | Коммит |
|---|------|----------|--------|--------|
| 1 | Инициализация | Git init, создание MEMORY.md и PLAN.md | ✅ Выполнено | `init: project setup` |
| 2 | Архитектура расширения | WXT + React + TS, Manifest V3, side panel, базовая структура | ⏳ Ожидание | `chore(ext): scaffold with WXT + React + TS` |
| 3 | MVP: Аудит расширений + Трекеры (база) | Список расширений с рисками и RU-объяснениями + базовая статистика трекеров (DuckDuckGo Radar) за неделю | ⏳ Ожидание | `feat(ext): MVP — audit extensions + basic tracker stats` |
| 4 | MVP: Проверка паролей | k-anonymity API (HIBP), локальный разбор CSV выгрузки | ⏳ Ожидание | `feat(ext): MVP — password check via k-anonymity and CSV import` |
| 5 | Трекеры и куки (расширенная) | Множественные базы (Disconnect, EasyPrivacy, WhoTracks.me), классификация кук, тренды за 30 дней, графики | ⏳ Ожидание | `feat(ext): trackers — multi-database, cookie classification, charts` |
| 6 | Чек-листы приватности | Интерактивные гайды для Google, Яндекс, VK, Telegram, Windows, браузер | ⏳ Ожидание | `feat(ext): privacy checklists` |
| 7 | Fingerprint и WebRTC | Canvas, WebGL, шрифты, утечка IP, оценка уникальности | ⏳ Ожидание | `feat(ext): fingerprint & WebRTC leak test` |
| 8 | Итоговый скор и UI | Сводный балл 0-100, топ-5 приоритетных действий, история, шаринг | ⏳ Ожидание | `feat(ext): hygiene score 0-100, top-5 actions, share card` |
| 9 | Локализация (RU/EN) | Полный перевод интерфейса, переключатель языка в настройках | ⏳ Ожидание | `feat(i18n): full RU/EN localization` |
| 10 | Публикация | GitHub Releases (авто-сборка через Actions), README с инструкцией ручной установки, опционально Edge Add-ons | ⏳ Ожидание | `chore(release): v1.0.0 — GitHub Releases workflow` |

---

## Заметки

- Язык интерфейса: **Русский (основной)** + **Английский** — переключатель в UI
- Архитектура: браузерное расширение (Manifest V3) + опционально веб-страница для проверок без доступа к браузеру
- Стек: **WXT** + **React** + **TypeScript**
- Данные хранятся локально: `chrome.storage` + IndexedDB
- Базы трекеров и вредоносных расширений — JSON в репозитории, обновляются с версиями
- Публикация: **GitHub Releases** (ручная установка через Developer Mode), опционально Edge Add-ons
- MVP включает: аудит расширений + проверка паролей + базовая статистика трекеров (DuckDuckGo Tracker Radar)