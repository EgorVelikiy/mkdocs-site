# 🚀 Инструкция по созданию и развертыванию сайта на **MkDocs**

## 📋 Шаги выполнения

## 1. **Создание репозитория** 📂
   - Создать новый репозиторий на GitHub с именем `mkdocs-site`

---

## 2. **Клонирование репозитория локально** 💻
```bash
git clone https://github.com/EgorVelikiy/mkdocs-site 
cd mkdocs-site
```

## 3. **Создание виртуального окружения** 🐍
```bash
virtualenv env
```

## 4. **Установка Mkdocs** 📦
```bash
env\Scripts\activate
pip install mkdocs
```

## 5. **Создание проекта** 🎯
```bash
mkdocs new ./
```

## 6. **Проверка работы** 🔍
```bash
mkdocs serve
```
   
## 7. **Сборка проекта** 🏗️
```bash
mkdocs build
```

   В результате появится папка /site с готовыми HTML-файлами

## 8. **Деплой на GitHub Pages** 🌐
```bash
mkdocs gh-deploy
```
   
    