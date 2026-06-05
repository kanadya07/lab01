# Домашняя работа к лабораторной работе №1

## 1. Скачать библиотеку Boost

```bash
cd ~
wget https://sourceforge.net/projects/boost/files/boost/1.69.0/boost_1_69_0.tar.gz
```

## 2. Разархивировать файл в директорию `~/boost_1_69_0`

```bash
tar -xzf boost_1_69_0.tar.gz -C ~
```

## 3. Посчитать количество файлов без вложенных директорий

```bash
find ~/boost_1_69_0 -maxdepth 1 -type f | wc -l
```

## 4. Посчитать количество файлов с вложенными директориями

```bash
find ~/boost_1_69_0 -type f | wc -l
```

## 5. Посчитать заголовочные, `.cpp` и остальные файлы

Количество заголовочных файлов:

```bash
find ~/boost_1_69_0 -type f \( -name '*.h' -o -name '*.hpp' \) | wc -l
```

Количество файлов с расширением `.cpp`:

```bash
find ~/boost_1_69_0 -type f -name '*.cpp' | wc -l
```

Количество остальных файлов:

```bash
find ~/boost_1_69_0 -type f ! -name '*.h' ! -name '*.hpp' ! -name '*.cpp' | wc -l
```

## 6. Найти полный путь до файла `any.hpp`

```bash
find ~/boost_1_69_0 -type f -name 'any.hpp'
```

## 7. Вывести файлы, где упоминается `boost::asio`

```bash
grep -R -l 'boost::asio' ~/boost_1_69_0
```

## 8. Скомпилировать Boost

```bash
cd ~/boost_1_69_0
./bootstrap.sh
./b2
```

## 9. Перенести статические библиотеки в `~/boost-libs`

```bash
mkdir -p ~/boost-libs
find ~/boost_1_69_0 -type f -name '*.a' -exec cp {} ~/boost-libs/ \;
```

## 10. Посчитать размер каждого файла в `~/boost-libs`

```bash
du -h ~/boost-libs/*
```

## 11. Найти топ-10 самых тяжелых файлов

```bash
du -ah ~/boost-libs | sort -rh | head -10
```
