# 💻 Команды Brigadier и администрирование

**Agrarian Reform** полностью интегрирован с командным движком Brigadier и системой `/gamerule`.

---

## 📊 Инфоблок команд

| Property | Value |
| :--- | :--- |
| **Командный движок** | Mojang Brigadier (`net.minecraft.commands`) |
| **Primary Admin Entry**| `/gamerule agrarian_reform:<rule>` |
| **Уровень прав** | Уровень 2 (Требуются права оператора / администратора) |
| **Автодополнение (Tab)** | Динамическое дополнение для всех правил пространства имен |

---

## 🛠️ Примеры использования и администрирования

### 1. Управление почвой и защитой
```bash
# Включить полный иммунитет к вытаптыванию для спокойной игры
/gamerule agrarian_reform:total_trample_immunity true

# Включить реалистичную физику вытаптывания (требуется Мягкий шаг)
/gamerule agrarian_reform:total_trample_immunity false
```

### 2. Настройка орошения и погоды
```bash
# Увеличить радиус орошения от источника воды до 10 блоков
/gamerule agrarian_reform:hydration_source_range 10

# Увеличить ускорение от дождя на 2 дополнительные стадии за такт
/gamerule agrarian_reform:rain_growth_acceleration 2
```

### 3. Калибровка глобальной скорости роста
```bash
# Ускорить рост всех культур в 2 раза (200%)
/gamerule agrarian_reform:global_growth_multiplier 200

# Приостановить рост всех культур в мире (0%)
/gamerule agrarian_reform:global_growth_multiplier 0
```

---

*See also: [[Игровые правила (GameRules)|ru_ru-GameRules]] and [[Двухуровневая конфигурация|ru_ru-Configuration]]*.
