# ORFO 3 Russian Spelling Corrector Archive

> Архив файлов ORFO 3.0, старого русского орфографического корректора и словарного комплекта для DOS/ранних PC-систем.

[![Archive](https://img.shields.io/badge/type-software%20archive-2f80ed)](#содержимое)
[![Platform](https://img.shields.io/badge/platform-DOS-lightgrey)](#как-использовать)
[![Version](https://img.shields.io/badge/version-3.0-green)](#что-известно)
[![Status](https://img.shields.io/badge/status-preserved-yellow)](#дисклеймер)

## О репозитории

Репозиторий сохраняет комплект ORFO 3.0 с дискетного архива: установщик, словари, файлы обучения, драйверы памяти, клавиатурные раскладки и дополнительные тезаурусные данные.

Файлы не изменялись и предоставлены как архив для восстановления старых рабочих сред, изучения состава комплекта и запуска в изолированной DOS-совместимой среде.

## Что известно

Из файла `!README!`:

- продукт: ORFO 3.0;
- язык комплекта: русский;
- упоминается совместимость с текстовым процессором Lexicon;
- для проблем с мышью описан запуск `ORFO /m`;
- для жестких дисков больше 100 MB описан запуск `ORFO /e`.

## Содержимое

| Раздел | Что внутри |
| --- | --- |
| `INSTALL.EXE` | установщик ORFO |
| `ORFO.VOC`, `COMMON.VOC` | основные словари |
| `DICCOR.EXE`, `DICPLUS.EXE` | словарные/корректорские утилиты |
| `THES-*.DIC`, `THES-*.1` | тезаурусные данные |
| `LEARN*.DAT`, `LEARN.MSG` | файлы обучения |
| `*.OKB`, `*.COD` | раскладки/кодировки |
| `EMSADAPT.DRV`, `XMSADAPT.DRV`, `EXTADAPT.DRV` | драйверы/адаптеры памяти |
| `2 часть/` | вторая часть комплекта с тезаурусными файлами |

Подробная карта файлов находится в [`FILES.md`](FILES.md).

## Структура

```text
.
├── CHECKSUMS.txt
├── FILES.md
├── README.md
└── ORFO 3 Russian Spelling Corrector/
    ├── !README!
    ├── INSTALL.EXE
    ├── ORFO.VOC
    ├── DICCOR.EXE
    ├── DICPLUS.EXE
    └── 2 часть/
```

## Как использовать

1. Работайте только в изолированной среде: DOSBox, виртуальная машина или отдельная тестовая DOS-система.
2. Перед запуском проверьте файлы по [`CHECKSUMS.txt`](CHECKSUMS.txt).
3. Начинайте с установщика:

```text
ORFO 3 Russian Spelling Corrector/INSTALL.EXE
```

## Контрольные суммы

Проверить отдельный файл в PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath "ORFO 3 Russian Spelling Corrector\INSTALL.EXE"
```

Полный список SHA-256 находится в [`CHECKSUMS.txt`](CHECKSUMS.txt).

## Дисклеймер

Репозиторий является архивной копией старого программного обеспечения. Все права на ORFO, документацию, словари и торговые марки принадлежат их законным правообладателям. Запускайте старые исполняемые файлы только в безопасной изолированной среде.
