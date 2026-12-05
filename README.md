![Java Focus Light Preview](./assets/preview.png)

# Java Focus Light

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
![Visual Studio Code](https://img.shields.io/badge/Visual_Studio_Code-007ACC?logo=visualstudiocode&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Theme](https://img.shields.io/badge/Theme-Light-F7F4EA)

**Less noise. More focus.**

[English](#english) | [Русский](#русский)

---

## English

### About

Java Focus Light is a minimalist Visual Studio Code theme
created for relaxed, comfortable and focused programming.

Its warm background, muted colors, balanced contrast and
semantic syntax highlighting are designed to reduce visual
distractions and make source code easier to read.

The theme was created primarily for Java developers,
but can also be used with other programming languages.

### Features

- Warm and comfortable color palette
- Balanced contrast
- Semantic syntax highlighting
- Clear visual hierarchy
- Distinct colors for classes, methods and variables
- Bold highlighting for important language constructs
- Minimal visual noise
- Designed for long coding sessions
- No additional CSS modifications required

### Color palette

| Element | Color |
| --- | --- |
| Background | `#F7F4EA` |
| Foreground | `#303C43` |
| Keywords | `#704482` |
| Classes | `#245D83` |
| Methods | `#12665F` |
| Fields | `#795222` |
| Constants | `#93521C` |
| Strings | `#38652E` |
| Annotations | `#805C13` |
| Comments | `#626D70` |

### Recommended settings

For a comfortable coding experience, it is recommended
to use [JetBrains Mono](https://www.jetbrains.com/lp/mono/).

Add the following configuration to your `settings.json`:

```json
{
    "workbench.colorTheme": "Java Focus Light",
    "editor.fontFamily": "'JetBrains Mono', monospace",
    "editor.fontSize": 16,
    "editor.fontWeight": "400",
    "editor.lineHeight": 26,
    "editor.letterSpacing": 0.2,
    "editor.fontLigatures": false,
    "editor.semanticHighlighting.enabled": true,
    "editor.minimap.enabled": false,
    "editor.cursorBlinking": "solid",
    "editor.cursorSmoothCaretAnimation": "off",
    "editor.smoothScrolling": false,
    "editor.bracketPairColorization.enabled": true,
    "terminal.integrated.fontFamily": "JetBrains Mono",
    "terminal.integrated.fontSize": 14
}
```

On Ubuntu, JetBrains Mono can be installed using:

```bash
sudo apt install fonts-jetbrains-mono
```

### Installation

1. Download or clone this repository.
2. Copy the extension folder containing `package.json`
   into the Visual Studio Code extensions directory.
3. Restart Visual Studio Code.
4. Press `Ctrl+K`, followed by `Ctrl+T`.
5. Select **Java Focus Light**.

Extension directories:

| Operating system | Directory |
| --- | --- |
| Linux | `~/.vscode/extensions/` |
| Windows | `%USERPROFILE%\.vscode\extensions\` |
| macOS | `~/.vscode/extensions/` |

### Design philosophy

A development environment should help developers concentrate
on their code rather than compete for their attention.

Java Focus Light prioritizes readability, visual hierarchy,
simplicity and consistency.

Instead of using excessive saturation and decorative effects,
the theme uses meaningful colors and typography to distinguish
different elements of source code.

The theme follows general principles of visual readability.
Its effect on concentration has not been scientifically validated.

---

## Русский

### О теме

Java Focus Light — минималистичная цветовая тема для
Visual Studio Code, созданная для спокойной, комфортной
и сосредоточенной работы с исходным кодом.

Тёплый фон, приглушённые цвета, сбалансированная
контрастность и семантическая подсветка синтаксиса
призваны уменьшить визуальный шум и облегчить чтение кода.

Тема разрабатывалась преимущественно для Java-разработчиков,
но также подходит для других языков программирования.

### Особенности

- Мягкая и комфортная цветовая палитра
- Сбалансированная контрастность
- Семантическая подсветка синтаксиса
- Чёткая визуальная иерархия
- Различимые цвета классов, методов и переменных
- Выделение важных конструкций языка жирным шрифтом
- Минимальное количество визуального шума
- Ориентация на продолжительную работу с кодом
- Отсутствие необходимости в сторонних CSS-модификациях

### Цветовая палитра

| Элемент | Цвет |
| --- | --- |
| Фон | `#F7F4EA` |
| Основной текст | `#303C43` |
| Ключевые слова | `#704482` |
| Классы | `#245D83` |
| Методы | `#12665F` |
| Поля | `#795222` |
| Константы | `#93521C` |
| Строки | `#38652E` |
| Аннотации | `#805C13` |
| Комментарии | `#626D70` |

### Рекомендуемые настройки

Для комфортной работы рекомендуется использовать шрифт
[JetBrains Mono](https://www.jetbrains.com/lp/mono/).

Добавьте следующие параметры в файл `settings.json`:

```json
{
    "workbench.colorTheme": "Java Focus Light",
    "editor.fontFamily": "'JetBrains Mono', monospace",
    "editor.fontSize": 16,
    "editor.fontWeight": "400",
    "editor.lineHeight": 26,
    "editor.letterSpacing": 0.2,
    "editor.fontLigatures": false,
    "editor.semanticHighlighting.enabled": true,
    "editor.minimap.enabled": false,
    "editor.cursorBlinking": "solid",
    "editor.cursorSmoothCaretAnimation": "off",
    "editor.smoothScrolling": false,
    "editor.bracketPairColorization.enabled": true,
    "terminal.integrated.fontFamily": "JetBrains Mono",
    "terminal.integrated.fontSize": 14
}
```

Для установки JetBrains Mono в Ubuntu выполните:

```bash
sudo apt install fonts-jetbrains-mono
```

### Установка

1. Скачайте или клонируйте репозиторий.
2. Скопируйте папку расширения, содержащую `package.json`,
   в каталог расширений Visual Studio Code.
3. Перезапустите Visual Studio Code.
4. Нажмите `Ctrl+K`, затем `Ctrl+T`.
5. Выберите тему **Java Focus Light**.

Каталоги расширений:

| Операционная система | Каталог |
| --- | --- |
| Linux | `~/.vscode/extensions/` |
| Windows | `%USERPROFILE%\.vscode\extensions\` |
| macOS | `~/.vscode/extensions/` |

### Философия дизайна

Среда разработки должна помогать программисту
сосредоточиться на коде, а не отвлекать его внимание.

Основными принципами Java Focus Light являются
читаемость, простота, визуальная иерархия
и последовательность оформления.

Вместо чрезмерно насыщенных цветов и декоративных
эффектов тема использует осмысленное цветовое
и типографическое выделение элементов исходного кода.

Тема основана на общих принципах визуальной читаемости.
Её влияние на концентрацию экспериментально не проверялось.

---

## Contributing / Участие в разработке

Contributions, suggestions, bug reports and pull requests
are welcome.

Предложения, сообщения об ошибках и pull request
приветствуются.

## License / Лицензия

This project is distributed under the
GNU General Public License v3.0 (GPLv3).

You are free to use, study, modify and redistribute
this theme under the terms of the license.

Проект распространяется под лицензией
GNU General Public License v3.0 (GPLv3).

Вы можете свободно использовать, изучать, изменять
и распространять тему при соблюдении условий лицензии.

See [LICENSE](./LICENSE) for details.

---

**Less noise. More focus.**

Developed by Maksim Golyadkin.
