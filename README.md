# QA-портфолио — тестовая документация

[![Docs Check](https://github.com/r0meo-1/test-design-docs/actions/workflows/docs-check.yml/badge.svg)](https://github.com/r0meo-1/test-design-docs/actions/workflows/docs-check.yml)
![Manual QA](https://img.shields.io/badge/Manual%20QA-Test%20Design-0a7)
![License](https://img.shields.io/badge/license-MIT-blue)

Портфолио Романа Неклюдова: тест-план, стратегия, тест-кейсы, чек-листы, баг-репорты и матрица прослеживаемости.

## Пример с проверяемыми доказательствами

[Разбор дефекта проверки повторного GET](examples/api-repeated-read.md): тест отправлял один запрос вместо проверки повторного чтения. Кейс связывает баг-репорт, тест-кейс, регрессионный чек-лист, код исправления и CI.

[PR #1](https://github.com/r0meo-1/api-automation-tests/pull/1) объединён в main 22 сентября 2026 года. Статус и ссылки на проверки сверены 16 ноября 2026 года.

Материалы подготовлены с существенной помощью AI. Кейс посвящён дефекту автотеста на демонстрационном API.

## Учебные сценарии

Документы по бронированию и оплате — учебные примеры. Указанные стенды, суммы и результаты — условия примера, а не отчёты о реальных инцидентах или выполненных прогонах. Workflow Docs Check проверяет наличие файлов, а не работу продукта.

| Раздел | Файлы |
|--------|-------|
| Планирование | [`test-plan.md`](test-plan.md), [`test-strategy.md`](test-strategy.md) |
| Тест-кейсы | [Бронирование](test-cases/booking-flow.md), [оплата](test-cases/payment-flow.md), [доступ](test-cases/auth-and-access.md) |
| Чек-листы | [Smoke, regression, cross-browser, release](checklists/) |
| Баг-репорты | [Учебные примеры](bug-reports/) |
| Прослеживаемость | [Требования, кейсы и границы покрытия](traceability-matrix.md) |

Документы показывают структуру проверок, ожидаемые результаты и приоритеты.

## Связанные репозитории

- [`api-automation-tests`](https://github.com/r0meo-1/api-automation-tests) — демонстрационные Postman/Newman-проверки и регрессия повторного GET.
- [`data-quality-checks`](https://github.com/r0meo-1/data-quality-checks) — SQL-проверки качества данных.

## Контакты

[Портфолио](https://r0meo1.ru) · [@r0meo1](https://t.me/r0meo1) · r0meo1@ya.ru

## Лицензия

[MIT](LICENSE)
