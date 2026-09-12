# 🎮 Создание игры с помощью нейросетей

<div align="center">

### Методичка для урока информатики · 12+

<img src="https://img.shields.io/badge/⏱_урок-90_минут-7c5cff?style=for-the-badge&labelColor=0d1117" />
<img src="https://img.shields.io/badge/👦_возраст-12+-00d4ff?style=for-the-badge&labelColor=0d1117" />
<img src="https://img.shields.io/badge/📈_уровень-новичок-00ffa3?style=for-the-badge&labelColor=0d1117" />
<img src="https://img.shields.io/badge/💻_стек-HTML_·_CSS_·_JS-ff3d81?style=for-the-badge&labelColor=0d1117" />

<br><br>

> **Нейросеть — это не оракул. Это стажёр, который делает ровно то, что ты попросил.**

<br>

<a href="#-о-чём-это">📖 О чём</a> ·
<a href="#-цель-урока">🎯 Цель</a> ·
<a href="#-план-урока">🗺️ План</a> ·
<a href="#-шпаргалка-как-писать-хорошие-промпты">💡 Промпты</a> ·
<a href="#-полезные-репозитории-и-ресурсы">🔗 Ресурсы</a> ·
<a href="#-итоговая-структура-проекта-ученика">📦 Структура</a>

</div>

---

<div align="center">

```mermaid
flowchart LR
    A[📖 Сюжет] --> B[🎨 Картинки] --> C[⚙️ Механики] --> D[💻 Код] --> E[🎭 Стиль] --> F[🚀 Сборка]
```

</div>

---

## 📖 О чём это

Привет! Это конспект нашего урока, на котором мы с нуля соберём собственную браузерную игру — с сюжетом, картинками, механиками и стилем. Всё — с помощью нейросетей. К концу занятия у каждого будет **своя игра**, которую можно открыть в браузере и показать друзьям.

Документ писался как план для себя и как шпаргалка для ребят. Если что-то забудешь — заглядывай сюда.

---

## 🎯 Цель урока

Научиться **правильно разговаривать с нейросетью**: формулировать промпты так, чтобы получать предсказуемый результат. И на практике пройти весь пайплайн создания игры.

**Что должно получиться у каждого ученика:**

| | Результат |
|:---:|:---|
| 🧩 | Короткий сюжет (лор + цель игрока) |
| 🎨 | 3–5 иллюстраций в едином стиле |
| ⚙️ | Список механик (что игрок делает, что происходит) |
| 💻 | Рабочий HTML/CSS/JS-файл |
| 🚀 | Игра, которая запускается в браузере |

**⏱ Время:** 2 занятия по 45 минут (или 1 блок ~90 минут).

---

## 🌟 Главный принцип урока

> [!IMPORTANT]
> **Нейросеть — это не оракул. Это стажёр, который делает ровно то, что ты попросил. Если попросил плохо — получишь плохо.**

Поэтому весь урок мы тренируем **структуру промпта**:

| Блок промпта | Что писать | Пример |
|:---|:---|:---|
| 🎭 **Роль** | Кто ты | «Ты геймдизайнер детских игр» |
| 🎯 **Задача** | Что сделать | «Придумай сюжет для аркады» |
| 🌍 **Контекст** | Для кого, где | «Для детей 12 лет, веб-игра» |
| 📐 **Формат** | Как отвечать | «Списком, 5 пунктов, до 100 слов» |
| 🚫 **Ограничения** | Что нельзя | «Без насилия, без сложных терминов» |

---

<div align="center">

## 🗺️ План урока

</div>

<div align="center">

<img src="https://img.shields.io/badge/Шаг_1-Сюжет-7c5cff?style=flat-square&labelColor=0d1117" />
<img src="https://img.shields.io/badge/Шаг_2-Картинки-00d4ff?style=flat-square&labelColor=0d1117" />
<img src="https://img.shields.io/badge/Шаг_3-Механики-00ffa3?style=flat-square&labelColor=0d1117" />
<img src="https://img.shields.io/badge/Шаг_4-Код-ff3d81?style=flat-square&labelColor=0d1117" />
<img src="https://img.shields.io/badge/Шаг_5-Стиль-ffb800?style=flat-square&labelColor=0d1117" />
<img src="https://img.shields.io/badge/Шаг_6-Сборка-9aa7b8?style=flat-square&labelColor=0d1117" />

</div>

---

### 🌌 Шаг 1. Сюжет · `10 мин`

**Что делаем:** придумываем мир, героя и цель.

<details open>
<summary><b>📜 Промпт-шаблон</b></summary>

```
Ты геймдизайнер. Придумай сюжет для короткой браузерной игры.
Жанр: [аркада / платформер / кликер / головоломка].
Для детей 12 лет, игра на 5 минут.
Формат ответа:
— Мир (2 предложения)
— Герой (1 предложение)
— Цель игрока (1 предложение)
— Препятствие (1 предложение)
Без насилия и сложных терминов.
```

</details>

> [!TIP]
> Сгенерируй **3 варианта** и выбери один — так интереснее.

---

### 🎨 Шаг 2. Картинки · `15 мин`

**Что делаем:** генерируем 3–5 иллюстраций под свой сюжет.

<details open>
<summary><b>📜 Промпт-шаблон</b></summary>

```
Нарисуй [что именно] в стиле [стиль].
Стиль: [pixel art / flat cartoon / watercolor / low poly].
Палитра: [тёплая / холодная / неоновая].
Фон: [прозрачный / простой градиент].
Без текста на картинке.
```

</details>

**🛠 Сервисы:**

<img src="https://img.shields.io/badge/Kandinsky-7c5cff?style=flat-square&labelColor=0d1117" />
<img src="https://img.shields.io/badge/Шедеврум-00d4ff?style=flat-square&labelColor=0d1117" />
<img src="https://img.shields.io/badge/Leonardo.ai-00ffa3?style=flat-square&labelColor=0d1117" />
<img src="https://img.shields.io/badge/Bing_Image_Creator-ff3d81?style=flat-square&labelColor=0d1117" />
<img src="https://img.shields.io/badge/Stable_Diffusion-ffb800?style=flat-square&labelColor=0d1117" />

> [!WARNING]
> Сохрани картинки в папку `assets/` и дай им **понятные имена**: `hero.png`, `enemy.png`, `background.png`.

---

### 🔧 Шаг 3. Механики · `10 мин`

**Что делаем:** описываем, что игрок делает и что происходит в ответ.

<details open>
<summary><b>📜 Промпт-шаблон</b></summary>

```
Ты геймдизайнер. Опиши механики для игры по этому сюжету: [вставь сюжет].
Формат: таблица из 3 колонок — Действие игрока | Реакция игры | Условие победы/проигрыша.
Не больше 5 механик. Только простые вещи (прыжок, клик, сбор предметов).
```

</details>

---

### 📺 Шаг 4. Код · `20 мин`

**Что делаем:** отдаём механики нейросети и получаем HTML/CSS/JS.

<details open>
<summary><b>📜 Промпт-шаблон</b></summary>

```
Ты фронтенд-разработчик. Сделай одну HTML-страницу с игрой.
Механики: [вставь таблицу].
Требования:
— Один файл index.html (CSS и JS внутри)
— Canvas 800×600
— Управление: стрелки и пробел
— Картинки подключаются из папки assets/ по именам: hero.png, enemy.png, background.png
— Код с комментариями на русском
— Никаких внешних библиотек
```

</details>

> [!TIP]
> Если код не работает — не переписывай всё, а скажи нейросети: *«Вот ошибка в консоли: … Исправь только это.»*

---

### 🎭 Шаг 5. Стиль · `15 мин`

**Что делаем:** приводим игру к единому виду.

- 🔤 Подбираем шрифт (например, `Press Start 2P` для пикселя)
- 🎨 Цвета интерфейса — под палитру картинок
- 🖼 Добавляем экран «Старт» и «Game Over»
- ✅ Проверяем, что все картинки на месте

<details open>
<summary><b>📜 Промпт-шаблон</b></summary>

```
Обнови CSS в моём файле: сделай стиль в духе [pixel art / минимализм].
Шрифт: [название]. Цвета: [список hex].
Добавь экран старта с кнопкой "Играть" и экран проигрыша с кнопкой "Заново".
```

</details>

---

### ⚙️ Шаг 6. Сборка и тест · `10 мин`

**Чек-лист:**

- [x] ✅ Файл `index.html` открывается в браузере
- [ ] ⬜ Картинки отображаются
- [ ] ⬜ Управление работает
- [ ] ⬜ Есть победа и проигрыш
- [ ] ⬜ Игра не ломается, если долго играть

---

## 💡 Шпаргалка: как писать хорошие промпты

<table>
<thead>
<tr>
<th align="center">❌ Плохо</th>
<th align="center">✅ Хорошо</th>
</tr>
</thead>
<tbody>
<tr>
<td>«Сделай игру»</td>
<td>«Сделай аркаду на canvas 800×600, где герой ловит звёзды»</td>
</tr>
<tr>
<td>«Нарисуй что-нибудь»</td>
<td>«Нарисуй кота-космонавта в pixel art, синий фон»</td>
</tr>
<tr>
<td>«Почини»</td>
<td>«Вот ошибка: <code>hero is not defined</code>. Исправь строку 42»</td>
</tr>
</tbody>
</table>

> [!NOTE]
> 🔁 **Правило трёх итераций:** первый ответ — черновик, второй — уточнение, третий — рабочий вариант.

---

<div align="center">

## 📚 Полезные репозитории и ресурсы

</div>

### 🎮 Референсы и примеры игр

#### 🌟 Классика жанра (простые, читаемые, идеальны для обучения)

| Репозиторий | О чём |
|:---|:---|
| [**chvin/react-tetris**](https://github.com/chvin/react-tetris) | Классический тетрис на React |
| [**jakesgordon/javascript-tetris**](https://github.com/jakesgordon/javascript-tetris) | Чистый JS-тетрис без библиотек |
| [**end3r/Gamedev-Canvas-workshop**](https://github.com/end3r/Gamedev-Canvas-workshop) | Воркшоп по canvas: кирпичи, змейка |
| [**patorjk/JavaScript-Snake**](https://github.com/patorjk/JavaScript-Snake) | Змейка на canvas — минималистично |
| [**CodeExplainedRepo/Snake-JavaScript**](https://github.com/CodeExplainedRepo/Snake-JavaScript) | Змейка с понятным кодом |
| [**CodeExplainedRepo/Tetris-JavaScript**](https://github.com/CodeExplainedRepo/Tetris-JavaScript) | Тетрис с объяснениями |
| [**CodeExplainedRepo/Ping-Pong-JavaScript**](https://github.com/CodeExplainedRepo/Ping-Pong-JavaScript) | Пинг-понг — идеально для первого урока |
| [**CodeExplainedRepo/Breakout-JavaScript**](https://github.com/CodeExplainedRepo/Breakout-JavaScript) | Арканоид/брейкаут |
| [**CodeExplainedRepo/Flappy-Bird-JavaScript**](https://github.com/CodeExplainedRepo/Flappy-Bird-JavaScript) | Флэппи-бёрд на canvas |

#### 🚀 Аркады и платформеры

| Репозиторий | О чём |
|:---|:---|
| [**straker/angry-birds**](https://github.com/straker/angry-birds) | Физика на canvas |
| [**straker/angry-birds-2**](https://github.com/straker/angry-birds-2) | Продолжение с улучшениями |
| [**kittykatattack/learningPixi**](https://github.com/kittykatattack/learningPixi) | Туториал по Pixi.js — 2D-игры |
| [**photonstorm/phaser**](https://github.com/photonstorm/phaser) | Phaser — популярный фреймворк для 2D |
| [**photonstorm/phaser3-examples**](https://github.com/photonstorm/phaser3-examples) | Примеры игр на Phaser 3 |
| [**kittykatattack/hexi**](https://github.com/kittykatattack/hexi) | Мини-фреймворк для игр |
| [**jslegenddev/phaser-game**](https://github.com/jslegenddev/phaser-game) | Пример платформера |
| [**mozdevs/games**](https://github.com/mozdevs/games) | Коллекция мини-игр от Mozilla |
| [**Matt-Esch/Matt-Esch.github.io**](https://github.com/Matt-Esch/Matt-Esch.github.io) | Демки на canvas |

#### 🧠 Головоломки и кликеры

| Репозиторий | О чём |
|:---|:---|
| [**f/list-of-games**](https://github.com/f/list-of-games) | Огромный список open-source игр |
| [**Roobyx/2048**](https://github.com/Roobyx/2048) | 2048 — простая логика |
| [**gabrielecirulli/2048**](https://github.com/gabrielecirulli/2048) | Оригинальная 2048 |
| [**LeaVerou/2048**](https://github.com/LeaVerou/2048) | 2048 с акцентом на CSS |
| [**codekirei/2048**](https://github.com/codekirei/2048) | Ещё одна реализация |
| [**tehnolog/sudoku**](https://github.com/tehnolog/sudoku) | Судоку на JS |
| [**ellisonleao/simple-sudoku**](https://github.com/ellisonleao/simple-sudoku) | Простая судоку |
| [**f/puzzle**](https://github.com/f/puzzle) | Пятнашки |

#### 🕹 Ретро и необычное

| Репозиторий | О чём |
|:---|:---|
| [**pixijs/pixijs**](https://github.com/pixijs/pixijs) | PixiJS — быстрый 2D-рендер |
| [**pixijs/pixi.js**](https://github.com/pixijs/pixijs) | (то же, актуальный репо) |
| [**kittykatattack/learningPixi**](https://github.com/kittykatattack/learningPixi) | Гайд по Pixi |
| [**gamelab/kiwi.js**](https://github.com/gamelab/kiwi.js) | Kiwi.js — игровой движок |
| [**melonjs/melonJS**](https://github.com/melonjs/melonJS) | MelonJS — лёгкий движок |
| [**craftyjs/Crafty**](https://github.com/craftyjs/Crafty) | Crafty — компонентный движок |
| [**babylonjs/Babylon.js**](https://github.com/BabylonJS/Babylon.js) | 3D на JS (для вдохновения) |
| [**threejs/three.js**](https://github.com/mrdoob/three.js) | Three.js — 3D в браузере |

#### 📚 Обучающие подборки и воркшопы

| Репозиторий | О чём |
|:---|:---|
| [**mdn/beginner-html-site-styled**](https://github.com/mdn/beginner-html-site-styled) | Простой старт по HTML/CSS |
| [**mdn/learning-area**](https://github.com/mdn/learning-area) | Примеры для обучения вебу |
| [**mdn/game-development**](https://github.com/mdn/game-development) | MDN о разработке игр |
| [**mdn/canvas-api**](https://github.com/mdn/canvas-api) | Всё про canvas |
| [**freeCodeCamp/freeCodeCamp**](https://github.com/freeCodeCamp/freeCodeCamp) | Задачи по JS |
| [**goldbergyoni/nodebestpractices**](https://github.com/goldbergyoni/nodebestpractices) | Про структуру кода (для учителя) |
| [**dwyl/learn-javascript**](https://github.com/dwyl/learn-javascript) | Учим JS по шагам |
| [**workshopper/javascripting**](https://github.com/workshopper/javascripting) | Интерактивный JS-воркшоп |

#### 🎬 Видео-референсы (YouTube-каналы с кодовыми играми)

| Канал | О чём |
|:---|:---|
| [**Chris Courses**](https://www.youtube.com/@ChrisCourses) | Canvas-игры с нуля |
| [**Kenny Yip Coding**](https://www.youtube.com/@KennyYipCoding) | Много простых JS-игр |
| [**Coding with Russ**](https://www.youtube.com/@CodingWithRuss) | Аркады на canvas |
| [**Web Dev Simplified**](https://www.youtube.com/@WebDevSimplified) | Основы JS через игры |
| [**Traversy Media**](https://www.youtube.com/@TraversyMedia) | Практические проекты |

#### 🏆 Подборки «топ игр на GitHub»

| Репозиторий | О чём |
|:---|:---|
| [**leereilly/games**](https://github.com/leereilly/games) | Гигантский список игр на GitHub |
| [**Calinou/awesome-gamedev**](https://github.com/Calinou/awesome-gamedev) | Awesome-список по геймдеву |
| [**ellisonleao/magictools**](https://github.com/ellisonleao/magictools) | Инструменты для игр |
| [**Kavex/GameDev-Resources**](https://github.com/Kavex/GameDev-Resources) | Ресурсы для разработки игр |
| [**rafaelstz/awesome-games**](https://github.com/rafaelstz/awesome-games) | Ещё одна подборка |

---

### 🎨 Ресурсы и ассеты

| Ресурс | О чём |
|:---|:---|
| [**kenney.nl/assets**](https://kenney.nl/assets) | Тысячи бесплатных 2D-ассетов (CC0) |
| [**opengameart.org**](https://opengameart.org) | Открытая графика и звуки |
| [**itch.io/game-assets/free**](https://itch.io/game-assets/free) | Бесплатные тайлсеты и спрайты |
| [**google/fonts**](https://github.com/google/fonts) | Шрифты (в т.ч. Press Start 2P) |
| [**craftpix.net/freebies**](https://craftpix.net/freebies/) | Бесплатные ассеты для 2D-игр |
| [**gameartguppy.com**](https://www.gameartguppy.com) | Бесплатная графика для игр |
| [**freesound.org**](https://freesound.org) | Звуки (CC-лицензии) |
| [**sfxr.me**](https://sfxr.me) | Генератор ретро-звуков онлайн |
| [**cooltext.com**](https://cooltext.com) | Логотипы и надписи для игр |

---

### 🧠 Промпт-инжиниринг

| Репозиторий | О чём |
|:---|:---|
| [**dair-ai/Prompt-Engineering-Guide**](https://github.com/dair-ai/Prompt-Engineering-Guide) | Большой гайд по промптам |
| [**f/awesome-chatgpt-prompts**](https://github.com/f/awesome-chatgpt-prompts) | Коллекция промптов |
| [**mattnigh/ChatGPT3-Free-Prompt-List**](https://github.com/mattnigh/ChatGPT3-Free-Prompt-List) | Бесплатный список промптов |
| [**promptslab/Awesome-Prompt-Engineering**](https://github.com/promptslab/Awesome-Prompt-Engineering) | Awesome-подборка |
| [**brexhq/prompt-engineering**](https://github.com/brexhq/prompt-engineering) | Практические советы |

---

## 📝 Итоговая структура проекта ученика

```
my-game/
├── 📄 index.html
├── 📁 assets/
│   ├── 🖼 hero.png
│   ├── 🖼 enemy.png
│   └── 🖼 background.png
└── 📘 README.md
```

<details>
<summary><b>📘 Шаблон README.md</b></summary>

```markdown
# Название игры
Автор: [имя]
Жанр: [аркада/...]
Управление: [стрелки, пробел]
Промпты: [ссылка на файл с промптами]
```

</details>

---

## 🏁 Что дальше

<table>
<tr>
<td>🔊</td>
<td>Добавить звук (<a href="https://freesound.org">freesound.org</a>)</td>
</tr>
<tr>
<td>🏆</td>
<td>Сделать таблицу рекордов через <code>localStorage</code></td>
</tr>
<tr>
<td>🌐</td>
<td>Опубликовать игру на <b>GitHub Pages</b> — и показать друзьям по ссылке</td>
</tr>
<tr>
<td>🎨</td>
<td>Нарисовать собственные спрайты в <a href="https://www.piskelapp.com">Piskel</a> или <a href="https://www.aseprite.org">Aseprite</a></td>
</tr>
<tr>
<td>🎵</td>
<td>Добавить музыку с <a href="https://opengameart.org">OpenGameArt</a></td>
</tr>
</table>

---

<div align="center">

<img src="https://img.shields.io/badge/Удачи_на_уроке!-7c5cff?style=for-the-badge&labelColor=0d1117" />
<img src="https://img.shields.io/badge/Пусть_код_работает-00d4ff?style=for-the-badge&labelColor=0d1117" />
<img src="https://img.shields.io/badge/Нейросети_—это_круто-00ffa3?style=for-the-badge&labelColor=0d1117" />

<br><br>


</div>