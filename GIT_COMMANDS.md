

\# Основные команды Git



\## 1. git init



Создаёт новый локальный Git-репозиторий в текущей директории.



Пример:

```bash

mkdir my-project

cd my-project

git init

```



\## 2. git clone



Клонирует существующий удалённый репозиторий на локальный компьютер.



Пример:

```bash

git clone https://github.com/username/my-project.git

```



\## 3. git add



Добавляет изменения в индекс (подготавливает файлы к коммиту).



Пример:

```bash

git add README.md

```



Для добавления всех изменений:

```bash

git add .

```



\## 4. git commit



Сохраняет подготовленные изменения в истории репозитория.



Пример:

```bash

git commit -m "Добавлен файл README"

```



\## 5. git push



Отправляет локальные коммиты в удалённый репозиторий.



Пример:

```bash

git push origin main

```



Для отправки новой ветки:

```bash

git push -u origin feature/git-commands

```



\## 6. git pull



Получает изменения из удалённого репозитория и объединяет их с текущей локальной веткой.



Пример:

```bash

git pull origin main

```



\## Дополнительные команды



Посмотреть текущую ветку и состояние файлов:

```bash

git status

```



Посмотреть список веток:

```bash

git branch

```



Создать новую ветку и переключиться на неё:

```bash

git switch -c feature/git-commands

```



Переключиться на другую ветку:

```bash

git switch main

```



