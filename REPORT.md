# Отчет по лабораторной работе №1

## Тема работы

Изучение базовых утилит для разработки проектов.

## Цель работы

Познакомиться с командной строкой, переменными окружения, структурой рабочего
каталога, установкой инструментов и оформлением отчета.

## Ход работы

### 1. Настройка переменных окружения

Сначала я задала имя пользователя GitHub, токен для `gist` и алиас для
редактора.

```bash
export GITHUB_USERNAME=kanadya07
export GIST_TOKEN=<token>
alias edit=nano
```

### 2. Создание рабочего пространства

После этого была создана рабочая директория и несколько папок для заданий,
проектов и отчетов.

```bash
mkdir -p ${GITHUB_USERNAME}/workspace
cd ${GITHUB_USERNAME}/workspace
mkdir -p tasks projects reports
pwd
```

### 3. Установка Node.js

По инструкции была скачана и распакована версия Node.js для Linux.

```bash
wget https://nodejs.org/dist/v6.11.5/node-v6.11.5-linux-x64.tar.xz
tar -xf node-v6.11.5-linux-x64.tar.xz
rm -rf node-v6.11.5-linux-x64.tar.xz
mv node-v6.11.5-linux-x64 node
```

### 4. Настройка PATH

Чтобы команды из `node/bin` были доступны из терминала, я добавила эту папку в
переменную `PATH` и сохранила команду активации в отдельный скрипт.

```bash
ls node/bin
echo ${PATH}
export PATH=${PATH}:`pwd`/node/bin
mkdir scripts
cat > scripts/activate <<EOF
export PATH=\${PATH}:`pwd`/node/bin
EOF
source scripts/activate
```

### 5. Установка и настройка gist

Для отправки отчета была установлена утилита `gist`.

```bash
gem install gist
(umask 0077 && echo ${GIST_TOKEN} > ~/.gist)
```

### 6. Подготовка отчета

Дальше был скачан шаблон лабораторной работы и подготовлен отчет.

```bash
export LAB_NUMBER=01
git clone https://github.com/tp-labs/lab${LAB_NUMBER} tasks/lab${LAB_NUMBER}
mkdir reports/lab${LAB_NUMBER}
cp tasks/lab${LAB_NUMBER}/README.md reports/lab${LAB_NUMBER}/REPORT.md
cd reports/lab${LAB_NUMBER}
edit REPORT.md
gist REPORT.md
```

### 7. Домашняя работа

Команды для домашней работы по Boost вынесены в файл `HOMEWORK.md`.

## Что находится в репозитории

1. `TASK.md`
2. `REPORT.md`
3. `HOMEWORK.md`

## Вывод

Во время выполнения лабораторной работы я познакомилась с базовыми командами
Unix, настройкой переменных окружения, установкой инструментов и подготовкой
отчета в формате Markdown.

## Ссылка на репозиторий

https://github.com/kanadya07/lab01
