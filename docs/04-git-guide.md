\# Работа с Git и GitHub



\## 1. Настройка Git



```bash

git config --global user.name "Ваше Имя"

git config --global user.email "your@email.com"

git config --global --list

```



\## 2. Создание локального репозитория



```bash

cd cinema-ticket-system

git init

git branch -M main

```



\## 3. Первый коммит



```bash

git status

git add .

git commit -m "Initial commit: project structure"

```



\## 4. Ветки



```bash

git checkout -b feature/analysis

git add .

git commit -m "Add requirements"

git checkout main

git merge feature/analysis

```



\## 5. Подключение GitHub



```bash

git remote add origin https://github.com/kasperdaniil9-dot/cinema-ticket-system.git

git remote -v

git push -u origin main

git push -u origin feature/analysis

```



\## 6. Клонирование и получение изменений



```bash

git clone https://github.com/kasperdaniil9-dot/cinema-ticket-system.git

git fetch origin

git pull origin main

```



\## 7. Временное сохранение изменений



```bash

git stash push -m "WIP"

git stash pop

```



\## 8. История коммитов



```bash

git log --oneline --graph --all

```

