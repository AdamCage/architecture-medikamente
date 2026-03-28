# Задание 1. Анализ безопасности системы

## Содержание

### Аудит и защита данных

- [`audit.md`](audit.md) — список проблемных зон в текущей системе (10 пунктов)
- [`data_protection.md`](data_protection.md) — классификация данных, механизм тегирования, инструменты и меры по этапам потока данных

### Диаграммы потоков данных (DFD)

Диаграммы выполнены в нотации Yourdon-DeMarco:
- внешние сущности — прямоугольники
- процессы — овалы (с нумерацией)
- хранилища данных — обозначения с префиксом D и номером

Каждая диаграмма содержит аннотации с текущими проблемами (As-Is) и рекомендациями по защите (To-Be).

| # | Диаграмма | Файл |
|---|---|---|
| 0 | Контекстная диаграмма (Level 0) | [`diagrams/0_context.puml`](diagrams/0_context.puml) |
| 1 | Регистрация пациента | [`diagrams/1_patient_registration.puml`](diagrams/1_patient_registration.puml) |
| 2 | Запись на приём к специалисту | [`diagrams/2_appointment_booking.puml`](diagrams/2_appointment_booking.puml) |
| 3 | Оплата медицинских услуг | [`diagrams/3_payment.puml`](diagrams/3_payment.puml) |
| 4 | Приём у врача-специалиста | [`diagrams/4_doctor_appointment.puml`](diagrams/4_doctor_appointment.puml) |
| 5 | Бухгалтерский учёт | [`diagrams/5_accounting.puml`](diagrams/5_accounting.puml) |
| 6 | Складской учёт ТМЦ | [`diagrams/6_warehouse.puml`](diagrams/6_warehouse.puml) |
| 7 | Работа с лабораторией анализов | [`diagrams/7_laboratory.puml`](diagrams/7_laboratory.puml) |
