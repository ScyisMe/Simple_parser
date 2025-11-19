# Парсер товаров с сайта brain.com.ua

Проект содержит три парсера для сбора информации о товарах с сайта brain.com.ua:
1. **Requests/BS4** - парсер на основе библиотек requests и BeautifulSoup4
2. **Selenium** - парсер с использованием Selenium WebDriver
3. **Playwright** - парсер с использованием Playwright

## Структура проекта

```
braincomua_project/
├── braincomua_project/          # Основной проект Django
│   ├── settings.py               # Настройки Django
│   ├── urls.py                   # URL конфигурация
│   └── ...
├── parser_app/                   # Приложение Django для парсинга
│   ├── models.py                 # Модель Product
│   └── ...
├── modules/                      # Скрипты парсеров
│   ├── load_django.py            # Файл для загрузки Django
│   ├── 1_parse_requests_bs4.py   # Парсер Requests/BS4
│   ├── 1_parse_selenium.py       # Парсер Selenium
│   ├── 1_parse_playwright.py     # Парсер Playwright
│   ├── 2_save_to_db.py           # Сохранение в БД
│   ├── 3_export_to_csv.py        # Экспорт в CSV
│   ├── test_write_to_db.py       # Тест записи в БД
│   └── test_read_from_db.py      # Тест чтения из БД
├── results/                      # Результаты парсинга
│   ├── *.json                    # JSON файлы с данными
│   └── *.csv                     # CSV экспорт
├── json/                         # Образцы JSON файлов (если нужны)
└── files/                        # Сохраненные файлы (фото и т.д.)
```

## Установка и настройка

### 1. Установка зависимостей

```bash
uv sync
```

Или через pip:
```bash
pip install -r requirements.txt
```

### 2. Настройка базы данных PostgreSQL

1. Создайте базу данных:
```sql
CREATE DATABASE braincomua_db;
```

2. Обновите настройки в `braincomua_project/settings.py`:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'braincomua_db',
        'USER': 'your_user',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

### 3. Применение миграций

```bash
cd braincomua_project
python manage.py makemigrations
python manage.py migrate
```

### 4. Установка браузеров для Selenium/Playwright

Для Selenium:
- Установите ChromeDriver или используйте webdriver-manager

Для Playwright:
```bash
playwright install chromium
```

## Использование

### Запуск парсеров

1. **Requests/BS4 парсер:**
```bash
cd modules
python 1_parse_requests_bs4.py
```

2. **Selenium парсер:**
```bash
cd modules
python 1_parse_selenium.py
```

3. **Playwright парсер:**
```bash
cd modules
python 1_parse_playwright.py
```

### Сохранение данных в БД

```bash
cd modules
python 2_save_to_db.py
```

### Экспорт в CSV

```bash
cd modules
python 3_export_to_csv.py
```

### Тестирование подключения к БД

Запись в БД:
```bash
cd modules
python test_write_to_db.py
```

Чтение из БД:
```bash
cd modules
python test_read_from_db.py
```

## Важные замечания

⚠️ **ВАЖНО**: 
- Все XPath селекторы и CSS классы должны быть подобраны **ВРУЧНУЮ** через DevTools браузера
- Не копируйте селекторы из примеров - они являются шаблонными и требуют адаптации под реальную структуру сайта
- Перед использованием парсеров проверьте актуальность селекторов на сайте

## Собираемые данные

Каждый парсер собирает следующую информацию о товаре:
- Полное название товара
- Цвет
- Объем памяти
- Продавец
- Цена обычная
- Цена акционная (если есть)
- Все фото товара (ссылки)
- Код товара
- Количество отзывов
- Серия
- Диагональ экрана
- Разрешение дисплея
- Характеристики товара (словарь)

## Модель данных

Модель `Product` в `parser_app/models.py` содержит все необходимые поля для хранения информации о товаре.

## Лицензия

Проект создан в учебных целях.

