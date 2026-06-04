# Переключение раскладок ru/en в Ubuntu (GNOME, Wayland)

Инструкция для **Ubuntu 24.04 / GNOME** с локалью **ru_RU.UTF-8**.

Цель: две раскладки (английская и русская), переключение **Super+Space** и **Alt+Shift** с первого нажатия.

---

## Шаг 1. Добавить две раскладки в интерфейсе

1. **Параметры** → **Клавиатура** → **Раскладка** (или **Язык и регион** → **Ввод текста**).
2. Нажмите **+** и добавьте:
   - **English (US)**
   - **Russian**
3. В списке должно быть **ровно две** раскладки — не одна и не три.

---

## Шаг 2. Настроить переключение через терминал

Откройте терминал и выполните **все команды подряд**:

```bash
# Две раскладки в системе GNOME
gsettings set org.gnome.desktop.input-sources sources "[('xkb', 'us'), ('xkb', 'ru')]"

# Без XKB Alt+Shift — иначе конфликт и двойное нажатие
gsettings set org.gnome.desktop.input-sources xkb-options "[]"

# Super+Space и Alt+Shift — только через GNOME
gsettings set org.gnome.desktop.wm.keybindings switch-input-source "['<Super>space', '<Shift>Alt_L', '<Alt>Shift_L']"
gsettings set org.gnome.desktop.wm.keybindings switch-input-source-backward "['<Shift><Super>space', '<Shift>Alt_R', '<Alt>Shift_R']"

# IBus не перехватывает переключение
gsettings set org.freedesktop.ibus.general use-system-keyboard-layout false
gsettings set org.freedesktop.ibus.general.hotkey next-engine "[]"
gsettings set org.freedesktop.ibus.general.hotkey next-engine-in-menu "[]"
gsettings set org.freedesktop.ibus.general.hotkey triggers "[]"

ibus restart
```

Проверка:

```bash
gsettings get org.gnome.desktop.input-sources sources
gsettings get org.gnome.desktop.input-sources xkb-options
gsettings get org.gnome.desktop.wm.keybindings switch-input-source
```

Ожидаемый результат:

- `sources`: `[('xkb', 'us'), ('xkb', 'ru')]`
- `xkb-options`: `@as []` (пусто)
- `switch-input-source`: `['<Super>space', '<Shift>Alt_L', '<Alt>Shift_L']`

---

## Шаг 3. Убрать дубликат на уровне системы (важно)

Иначе Alt+Shift может срабатывать дважды или не совпадать с Super+Space:

```bash
sudo sed -i 's/^XKBOPTIONS=.*/XKBOPTIONS=""/' /etc/default/keyboard
sudo localectl set-x11-keymap us,ru pc105 "" ""
```

---

## Шаг 4. GNOME Tweaks (если установлен)

1. Установка (если нет): `sudo apt install gnome-tweaks`
2. **Tweaks** → **Клавиатура** → **Дополнительные параметры раскладки**
3. **Снимите все галочки** про переключение групп:
   - Alt+Shift
   - Ctrl+Shift
   - Caps Lock и т.п.

Дублирование здесь — частая причина «со второго раза» или «не переключается».

---

## Шаг 5. Применить настройки

**Выйдите из сеанса и войдите снова** (или перезагрузите компьютер).

На Wayland горячие клавиши часто не подхватываются без перелогина.

---

## Шаг 6. Проверка

| Действие | Ожидание |
|----------|----------|
| **Super+Space** (Win + пробел) | en ↔ ru с первого нажатия |
| **Alt+Shift** | en ↔ ru с первого нажатия |
| Индикатор раскладки | Меняется US / RU |

Проверяйте в обычном поле ввода (браузер, текстовый редактор), не только в IDE.

---

## Скрипт для повторного применения

```bash
bash ~/.local/bin/fix-keyboard-layout.sh
```

После запуска — снова **выйти из сеанса и войти**.

---

## Чего не делать

| Неправильно | Почему |
|-------------|--------|
| Одна раскладка в списке | Super+Space нечего переключать |
| Явно **us + ru** + `grp:alt_shift_toggle` в Tweaks и gsettings | Тройной цикл раскладок, RU→EN с двух нажатий |
| Только `grp:alt_shift_toggle` без двух раскладок в GNOME | Super+Space не работает |
| `<Alt>Shift` в gsettings | В GNOME это не работает как горячая клавиша |
| Две раскладки + IBus `next-engine` на Alt+Shift | Двойное переключение |

---

## Если что-то не работает

1. **Параметры → Клавиатура** — снова две раскладки (US + RU).
2. Выполните шаги 2 и 3 из этой инструкции.
3. Перелогиньтесь.
4. В **Параметры → Клавиатура → Комбинации клавиш → Ввод** проверьте, что «Переключить источники ввода» — **Super+Space** (не пусто и не занято другим действием).

---

## Краткая шпаргалка

```
Раскладки:  English (US) + Russian  (две в списке)
Super+Space → переключение
Alt+Shift   → переключение
xkb-options → пусто
/etc/default/keyboard → XKBOPTIONS=""
После настройки → выход из сеанса
```
