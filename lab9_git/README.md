# Практическое задание 9. Git

## Оценка 3

### Шаг 1. git status
![Шаг 1](screenshots/01.png)
Находимся на ветке master.

### Шаг 2. git log (вместо этого скриншота можно взять тот, где полный git log)
![Шаг 2](screenshots/02.png)
Вывод журнала коммитов.

### Шаг 3. Создание файла sort.c
![Шаг 3](screenshots/03.png)
Создан файл sort.c, содержащий функцию пузырьковой сортировки.

### Шаг 4. git status (после создания)
![Шаг 4](screenshots/01.png)
Файл sort.c появился в разделе Untracked (красный), Git его видит, но еще не отслеживает.

### Шаг 5 и 6. Добавление в stage (git add) и status
![Шаг 5-6](screenshots/05.png)
После команды git add файл переместился в Changes to be committed (зеленый).

### Шаг 7 и 8. Первый коммит и status
![Шаг 7-8](screenshots/06.png)
Файл закоммичен, рабочая директория чиста (nothing to commit).

### Шаг 9 и 10. Изменение файла и status
![Шаг 9-10](screenshots/07.png)
В файл sort.c добавлен комментарий. Git заметил изменения (файл снова красный, modified).

### Шаг 11 и 12. Добавление изменения (add) и status
![Шаг 11-12](screenshots/08.png)
Изменение добавлено в stage (файл зеленый, modified).

### Шаг 13, 14, 15. Коммит и журнал
![Шаг 13-15](screenshots/09.png)
Сделан коммит. В git log --oneline видны два новых коммита (Add sort.c и Add comment).

### Шаг 16. Финальный коммит
![Шаг 16](screenshots/08.png)
Последние изменения закоммичены.

### Шаг 17. Отправка на GitHub (git push)
![Шаг 17](screenshots/11.png)
Все локальные изменения успешно отправлены на удаленный репозиторий GitHub.




---
##  ветки

### Шаг 1-2. Создание ветки mybranch
![Создание ветки](screenshots/12.png)
Создана новая ветка `mybranch` с помощью команды `git checkout -b mybranch`. Вывод `git branch` показывает, что мы находимся в новой ветке (звездочка).

### Шаг 3-5. Проверка статуса
![Статус в новой ветке](screenshots/13.png)
При переключении на новую ветку вывод `git status` изменился: теперь он пишет `On branch mybranch`. Рабочая директория чиста.

### Шаг 6-8. Создание file1.txt и коммит
![Создание file1.txt](screenshots/14.png)
![Коммит file1.txt](screenshots/15.png)
В ветке `mybranch` создан файл `file1.txt` с моим именем, добавлен в индекс и закоммичен.

### Шаг 9-10. Возврат в master
![Возврат в master](screenshots/16.png)
![Лог в master](screenshots/17.png)
Выполнен возврат в ветку `master`. В журнале коммитов (`git log`) нет коммита с файлом `file1.txt`. Ветки независимы.

### Шаг 11-12. Создание file2.txt в master и граф
![Создание file2.txt](screenshots/18.png)
![Коммит file2.txt](screenshots/19.png)
![Граф веток](screenshots/20.png)
В основной ветке создан и закоммичен файл `file2.txt`. 

### Шаг 13-15. Разница между ветками
![Разница веток](screenshots/21.png)
Переключились обратно в `mybranch`. Команда `git diff mybranch master` показала разницу: в `mybranch` есть `file1.txt`, а в `master` — `file2.txt`.

### Шаг 16-17. Отправка на GitHub
![Push веток](screenshots/22.png)
Все изменения в ветке `mybranch` закоммичены . Также выполнен `git push` для ветки `master`, чтобы синхронизировать ее.