# Stepper Library for К1921ВГ015 (RISC-V)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/platform-K1921VG015-blue)](https://niiet.ru/)
[![RISC-V](https://img.shields.io/badge/ISA-RV32IMFC-green)](https://riscv.org/)

Библиотека управления шаговым двигателем для российского 32-разрядного микроконтроллера **К1921ВГ015** на ядре RISC-V.

## 📦 Особенности

- ✅ Два режима работы: **GPIO** (блокирующий) и **Таймерный** (аппаратный, не блокирующий)
- ✅ Поддержка 16-битных таймеров TMR0–TMR2 для генерации STEP сигнала
- ✅ Управление направлением через отдельный GPIO
- ✅ Плавная регулировка скорости в реальном времени
- ✅ Возможность использования DMA для разгона/торможения
- ✅ Совместимость с официальным SDK НИИЭТ
- ✅ API с единым интерфейсом для обоих режимов

## 🔧 Требования

| Компонент | Версия / Модель |
|-----------|----------------|
| Микроконтроллер | К1921ВГ015 |
| Toolchain | RISC-V GCC (`-march=rv32imfc_zba_zbb_zbc_zbs -mabi=ilp32f`) |
| SDK | NIIET RISCV SDK (официальный) |
| Отладчик | J-Link, ST-Link (JTAG режим) |
| Среда | Syntacore IDE / любой CMake проект |

## 📥 Установка

### 1. Клонирование репозитория

```bash
git clone https://github.com/yourusername/stepper-k1921vg015.git
cd stepper-k1921vg015
