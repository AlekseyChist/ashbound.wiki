<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Технический стек</h1>
<h2>Обзор</h2>

Параметр | Значение
-- | --
Движок | Godot 4.7
Рендерер | Mobile renderer
Язык | GDScript
Целевая платформа | Android
VCS | Git + GitHub


<hr>
<h2>Roadmap технических задач</h2>
<ul>
<li>[ ] Контроллер персонажа (движение, камера)</li>
<li>[ ] Система инвентаря</li>
<li>[ ] Диалоговая система</li>
<li>[ ] Система репутации фракций</li>
<li>[ ] Таймер апокалипсиса (глобальное состояние мира)</li>
<li>[ ] Экономическая система</li>
<li>[ ] AI для NPC</li>
<li>[ ] Сохранение/загрузка</li>
<li>[ ] Android экспорт и тестирование</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Технический стек

## Обзор

| Параметр | Значение |
|---|---|
| Движок | Godot 4.7 |
| Рендерер | Mobile renderer |
| Язык | GDScript |
| Целевая платформа | Android |
| VCS | Git + GitHub |

---

## Рабочее окружение

**Основная машина:** Windows PC "chupa"  
Путь проекта: `C:\Users\prost\Documents\AshBound`

**Предыдущая разработка:** MacBook Air M4 с Godot 4.5.1

---

## Структура проекта

```
ashbound/
├── assets/
│   ├── characters/      # FBX/GLB модели персонажей (Mixamo)
│   ├── environment/     # Kenney Medieval Kit (CC0)
│   └── ...
├── scenes/
│   ├── test_level.tscn  # Тестовый уровень
│   └── ...
├── scripts/             # GDScript файлы
├── project.godot        # Конфиг проекта
└── icon.svg
```

---

## Ассеты

### Источники

| Тип | Источник | Лицензия |
|---|---|---|
| Персонажи | [[Mixamo](https://www.mixamo.com/)](https://www.mixamo.com) | Бесплатно для использования |
| Окружение | [[Kenney Medieval Kit](https://kenney.nl/)](https://kenney.nl) | CC0 (полное право использования) |

### Форматы
- **GLB** — предпочтительный формат для 3D-ассетов (лучшая совместимость с Godot)
- Mixamo экспортируется в FBX → конвертация или прямой импорт через Godot

---

## Git Flow

```
main
  └── dev
        ├── feature/player-controller
        ├── feature/inventory-system
        ├── feature/faction-reputation
        └── ...
```

**Правила:**
- `main` — только стабильные релизы, через Pull Request
- `dev` — текущая разработка, точка интеграции
- `feature/*` — каждая новая система в отдельной ветке
- Коммиты в формате: `feat:`, `fix:`, `refactor:`, `docs:`

**Аутентификация:** SSH ключи (не HTTPS)

**В редакторе:** Godot Git Plugin — version control прямо из Godot Editor, без переключения в терминал.

---

## Технические решения

### Почему GDScript, не C#
- Нативная интеграция с Godot без дополнительных зависимостей
- Быстрее итерировать на ранних стадиях
- Меньше overhead для мобильной сборки

### Почему Mobile renderer
- Оптимизация под целевую платформу (Android)
- Меньше нагрузка на GPU
- Ограничения: нет некоторых эффектов Forward+ рендерера

### Почему GLB > FBX
- Открытый стандарт, лучше поддерживается Godot
- Меньше размер файла
- Встроенная поддержка анимаций и материалов

---

## Сборка под Android

*(Детали будут добавлены по мере настройки)*

**Требования:**
- Android SDK
- JDK 17+
- Godot Android Export Templates
- Подпись APK для релиза

**Команда экспорта через CLI:**
```bash
godot --headless --export-release "Android" ./builds/ashbound.apk
```

---

## Настройка локальной разработки

```bash
# 1. Клонировать репозиторий
git clone git@github.com:AlekseyChist/ashbound.git

# 2. Открыть в Godot 4.7+
# File → Open Project → выбрать папку ashbound/

# 3. Создать рабочую ветку
git checkout dev
git checkout -b feature/your-feature-name

# 4. После работы — PR в dev
git push origin feature/your-feature-name
```

---

## Известные проблемы и решения

| Проблема | Решение |
|---|---|
| macOS security restrictions при импорте ассетов | Разрешить в System Preferences → Security |
| SSL authentication при git push | Использовать SSH вместо HTTPS |
| FBX персонаж отображается зеркально | Исправить transform в .tscn (см. `test_level.tscn`) |

---

## Roadmap технических задач

- [ ] Контроллер персонажа (движение, камера)
- [ ] Система инвентаря
- [ ] Диалоговая система
- [ ] Система репутации фракций
- [ ] Таймер апокалипсиса (глобальное состояние мира)
- [ ] Экономическая система
- [ ] AI для NPC
- [ ] Сохранение/загрузка
- [ ] Android экспорт и тестирование