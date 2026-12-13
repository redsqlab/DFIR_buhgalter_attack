---
layout: default
title: "From Invoice Lure to Payment Fraud Attempt / От фишингового письма до попытки платежа"
description: "Technical analysis of a finance workstation intrusion / Технический разбор вторжения на рабочую станцию финансового отдела"
---

# From Invoice Lure to Payment Fraud Attempt / От фишингового письма до попытки платежа

**Technical analysis of a finance workstation intrusion**  
**Технический разбор вторжения на рабочую станцию финансового отдела**

RedSq Threat Research · December 2026 · TLP:CLEAR

## English

The intrusion began with a payment-themed email and a document-like executable. The chain combined a four-module loader, user-scope COM persistence, a registry-resident RAT core, reflective loading, and DHT/DGA command-and-control. The operator reached an authenticated banking session and created a payment document. The payment was not executed.

- [Technical report (EN)](technical-report/)

### Key findings

- The main RAT core never existed as a standalone executable on disk.
- User-scope COM registration loaded the persistence module into `explorer.exe`.
- The encrypted core was stored in the registry and mapped into memory.
- Command and control used DHT bootstrap traffic and a DGA.
- The operator used an already authenticated banking session to create a payment document.
- The payment was not executed; browser profile copies and an outbound transfer followed.

## Русский

Вторжение началось с письма с платёжной тематикой и исполняемого файла под видом документа. Цепочка сочетала четырёхмодульный загрузчик, COM-закрепление уровня пользователя, ядро RAT в реестре, reflective loading и управление через DHT/DGA. Оператор получил доступ к аутентифицированной банковской сессии и создал платёжный документ. Платёж не был исполнен.

- [Технический отчёт (RU)](technical-report/ru/)

### Ключевые выводы

- Основное ядро RAT никогда не существовало на диске как отдельный исполняемый файл.
- COM-регистрация уровня пользователя загружала модуль закрепления в `explorer.exe`.
- Зашифрованное ядро хранилось в реестре и отображалось в памяти.
- Для управления и связи использовались DHT bootstrap-трафик и DGA.
- Оператор использовал уже аутентифицированную банковскую сессию для создания платёжного документа.
- Платёж не был исполнен; после него были созданы копии профиля браузера и зафиксирована исходящая передача.

## About RedSq / О RedSq

RedSq Threat Research analyzes intrusion chains, endpoint persistence, and financial fraud workflows.

RedSq Threat Research анализирует цепочки вторжений, закрепление на конечных точках и процессы финансового мошенничества.
