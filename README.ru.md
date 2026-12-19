[English version](README.md)

# zx0ride

**zx0ride** — консольная утилита для сжатия данных в двух независимых форматах: прямом [**ZX0 v2**](https://github.com/einar-saukas/ZX0) , [**ZX02**](https://github.com/dmsc/zx02) и [**QP**](https://github.com/spectreob/quick-packer).

## Форматы и уровни

| Формат | Уровень | Глубина поиска / максимальное смещение | По умолчанию |
|---|---|---:|---|
| ZX0 | fast | 140 | |
| ZX0 | balanced | 280 | да |
| ZX0 | slow | 2 240 | |
| ZX0 | qp | Quick Packer; лимит 1-65,280 байт; однопоточный | |
| ZX02 | fast | 1 024 | да |
| ZX02 | slow | 2 176 | |

ZX0 сохраняет исходный многопоточный поиск совпадений. ZX02 использует отдельный кодировщик, ориентированный на скорость, и работает в одном потоке.

## Использование

По умолчанию используется формат ZX0 с уровнем balanced:

~~~bash
zx0ride picture.bin
zx0ride --method zx0 --level fast picture.bin
zx0ride --method zx0 --level slow --threads auto picture.bin
zx0ride --method zx0 --level qp small-file.bin
~~~

Для ZX02 по умолчанию используется быстрый профиль:

~~~bash
zx0ride --method zx02 picture.bin
zx0ride --method zx02 --level slow picture.bin
~~~

Параметр `--output FILE` задаёт имя выходного файла, а `--force` разрешает перезапись существующего файла. По умолчанию к имени добавляется `.zx0` или `.zx02`. Только ZX0 поддерживает `--threads auto`, `--threads all` или явное количество потоков от 1 до 64.

## Результаты тестирования

- [Результаты тестирования ZX0](benchmarks-zx0.ru.md)
- [Результаты тестирования ZX02](benchmarks-zx02.ru.md)
