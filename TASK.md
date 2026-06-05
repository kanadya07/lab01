# Лабораторная работа №1

Данная лабораторная работа посвящена изучению утилит для разработки проектов.

## Задания

1. Ознакомиться со ссылками учебного материала.
2. Выполнить инструкцию учебного материала.
3. Составить отчет и отправить ссылку личным сообщением в Slack.

## Tutorial

```bash
export GITHUB_USERNAME=<имя_пользователя>
export GIST_TOKEN=<сохраненный_токен>
alias edit=<nano|vi|vim|subl>
```

```bash
mkdir -p ${GITHUB_USERNAME}/workspace
cd ${GITHUB_USERNAME}/workspace
pwd
cd ..
pwd
```

```bash
mkdir -p workspace/tasks/
mkdir -p workspace/projects/
mkdir -p workspace/reports/
cd workspace
```

```bash
# Debian
wget https://nodejs.org/dist/v6.11.5/node-v6.11.5-linux-x64.tar.xz
tar -xf node-v6.11.5-linux-x64.tar.xz
rm -rf node-v6.11.5-linux-x64.tar.xz
mv node-v6.11.5-linux-x64 node
```

```bash
ls node/bin
echo ${PATH}
export PATH=${PATH}:`pwd`/node/bin
echo ${PATH}
mkdir scripts
cat > scripts/activate <<EOF
export PATH=\${PATH}:`pwd`/node/bin
EOF
source scripts/activate
```

```bash
gem install gist
```

```bash
(umask 0077 && echo ${GIST_TOKEN} > ~/.gist)
```

## Report

```bash
export LAB_NUMBER=01
git clone https://github.com/tp-labs/lab${LAB_NUMBER} tasks/lab${LAB_NUMBER}
mkdir reports/lab${LAB_NUMBER}
cp tasks/lab${LAB_NUMBER}/README.md reports/lab${LAB_NUMBER}/REPORT.md
cd reports/lab${LAB_NUMBER}
edit REPORT.md
gist REPORT.md
```

## Homework

1. Скачайте библиотеку Boost с помощью утилиты `wget`.
2. Разархивируйте скачанный файл в директорию `~/boost_1_69_0`.
3. Подсчитайте количество файлов в директории `~/boost_1_69_0` не включая вложенные директории.
4. Подсчитайте количество файлов в директории `~/boost_1_69_0` включая вложенные директории.
5. Подсчитайте количество заголовочных файлов, файлов с расширением `.cpp` и остальных файлов.
6. Найдите полный путь до файла `any.hpp` внутри библиотеки Boost.
7. Выведите в консоль все файлы, где упоминается последовательность `boost::asio`.
8. Скомпилируйте Boost.
9. Перенесите все скомпилированные статические библиотеки в директорию `~/boost-libs`.
10. Подсчитайте сколько занимает дискового пространства каждый файл в этой директории.
11. Найдите топ-10 самых тяжелых файлов.
