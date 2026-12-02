<div align="center">

<p>
  <a href="README.md">
    <img src="https://img.shields.io/badge/Language-English%20(README.md)-3b2238?style=for-the-badge" alt="English">
  </a>
  <a href="README.ru.md">
    <img src="https://img.shields.io/badge/Язык-Русский%20(Текущий)-ff8fb3?style=for-the-badge" alt="Русский">
  </a>
</p>

# 🌸 Харуко ждёт · Haruko Waits

**3D психологическая аниме-история от первого лица прямо в браузере**  
*Уютная пастельно-розовая квартира, переходящая в сюрреалистичный психологический триллер — процедурно на Three.js, WebGL 2, Rapier3D WASM и Web Audio*

<p>
  <a href="https://github.com/deqwreew-oss/haruko-waits/releases/latest">
    <img src="https://img.shields.io/badge/Скачать_релиз-Haruko--Zhdet.html_(v1.0.1)-ff6fa5?style=for-the-badge&logo=github&logoColor=white" alt="Скачать последний релиз">
  </a>
  <img src="https://img.shields.io/badge/Движок-Three.js_+_WebGL_2-a855f7?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js WebGL 2">
  <img src="https://img.shields.io/badge/Физика-Rapier3D_WASM-c084fc?style=for-the-badge" alt="Rapier3D WASM">
  <img src="https://img.shields.io/badge/Локализация-RU_%7C_EN_(Текст_+_448_реплик)-f472b6?style=for-the-badge" alt="RU и EN локализация">
  <a href="https://github.com/deqwreew-oss/haruko-waits/stargazers">
    <img src="https://img.shields.io/github/stars/deqwreew-oss/haruko-waits?style=for-the-badge&color=ffb3c9&labelColor=3b2238" alt="Звёзды GitHub">
  </a>
</p>

<img src="docs/screenshots/hero-menu.jpg" alt="Харуко ждёт — Главное меню (живой 3D-рендер на закате)" width="100%">

<p>
  <sub>
    <a href="#-скачать-готовую-игру">Скачать</a> ·
    <a href="#-рендеры-из-игры">Рендеры</a> ·
    <a href="#-особенности-и-улучшения">Особенности</a> ·
    <a href="#-о-коде-и-прозрачности-сборки">О коде</a> ·
    <a href="#-локальный-запуск">Запуск</a> ·
    <a href="#-авторы-и-атрибуция">Авторы</a>
  </sub>
</p>

</div>

---

## 📦 Скачать готовую игру

> [!TIP]
> **Без установки и полностью офлайн:** скачайте единый автономный файл **`Haruko-Zhdet.html`** (`~181.75 МБ`) из раздела Releases и просто откройте его двойным кликом в любом современном браузере с поддержкой WebGL 2 (Chrome, Edge, Firefox). Интернет и локальный сервер не нужны.

- **[Скачать актуальный релиз (`v1.0.1`) — `Haruko-Zhdet.html`](https://github.com/deqwreew-oss/haruko-waits/releases/latest)** *(включает 4K WebGL 2 оптимизации FPS, фикс наведения сквозь стены, двойную озвучку RU/EN, исправленную футболку и физику волос)*

*(В самом репозитории лежит распакованная сборка и все 481 ресурс по отдельности — каждый файл меньше 40 МБ.)*

---

## 🎨 Рендеры из игры

*Все скриншоты ниже сняты в реальном времени в разрешении 1280×720 напрямую из игры на пресете графики **Макс.***

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/living-day.jpg" alt="Глава 1 — Уютная пастельная гостиная и Харуко" width="100%"><br>
      <sub><b>Глава 1 · Гостиная и Харуко</b> — солнечная пастельная квартира, ретро-приставка и исправленная футболка <code>home_fixed</code></sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/living-horror.jpg" alt="Хоррор-режим квартиры и глитч-окна" width="100%"><br>
      <sub><b>Контраст · Изнанка и глитч-окна</b> — переход от домашнего уюта к психологическому триллеру</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/bedroom.jpg" alt="Спальня Харуко и вид из окна" width="100%"><br>
      <sub><b>Спальня Харуко</b> — туалетный столик с подсветкой, доска с заметками и вид на город за окном</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/corridor.jpg" alt="Глава 5 — Бесконечный коридор" width="100%"><br>
      <sub><b>Глава 5 · Бесконечный коридор</b> — лиминальная перспектива с запечённым глобальным освещением</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/dreamcore.jpg" alt="Сюрреалистичный мир Dreamcore" width="100%"><br>
  <sub><b>Дримкор · Последнее сохранение</b> — парящие фрагменты квартиры, арка из сакуры, экран-ядро и остановленные часы 17:40</sub>
</p>

---

## ✨ Особенности и улучшения

| Раздел | Что внутри |
| :--- | :--- |
| **🎨 Графика и 4K FPS** | Чёткий пресет **Макс.** по умолчанию (`pixelRatio: 2`, тени `4096/1024`, `4× MSAA`, `5`-ступенчатый bloom, `14`-семпловый SSAO), плюс пресеты **Высокое**, **Среднее**, **Низкое**, ползунок **Масштаба рендера** (`50%–100%`) и опциональный **Счётчик FPS**. Включает фикс `resolveStencilBuffer: false` в WebGL 2, объединённый финальный проход AO/контуров, одноканальные `R8` таргеты, умное обновление теней и отключение рендера зеркала при закрытой двери ванной (`19 → 120+ FPS` в 4K Max из PR #1). |
| **🌍 Полная локализация RU / EN** | Мгновенное переключение **RU \| EN** прямо в главном меню, меню паузы и настройках — переведено 100% интерфейса, глав, субтитров, записок, инвентаря, 2D-сцен и внутриигровых 3D-плакатов/надписей на стенах. |
| **🎙️ Двойная озвучка (448 реплик)** | Все **224 оригинальные русские реплики** + **224 английские реплики** (Fish Audio `s2.1-pro-free` с сохранением тегов эмоций) вшиты вместе с ленивой распаковкой MP3 (без замедления запуска), выбором языка озвучки (`Авто / Русский / English`), 3D-акустикой комнат и синхронизацией губ под оба языка. |
| **👗 Исправления модели и физики** | Недеструктивное выравнивание домашней футболки (`home_fixed`) с переносом 8 корректирующих морфов для движений рук, переписанная критически демпфированная физика волос (одинаковое плавное поведение на 30–240+ FPS без «сдувания» при ходьбе) и точная проверка стен/закрытых дверей в `Interaction.pick()`, исключающая наведение и подсветку объектов сквозь стены. |
| **🎵 Процедурный мир и звук** | Все комнаты, мебель, текстуры, шейдеры, карты глобального освещения, шаги, эмбиент и адаптивная музыка созданы процедурно кодом. |

---

## 🔍 О коде и прозрачности сборки

> [!NOTE]
> **Почему `src/main.js` минифицирован?**  
> Изначально игра была собрана в виде единого автономного production-бандла Vite (`Haruko-Zhdet.html`), включающего Three.js, Rapier3D WASM и код самой игры. Чтобы выложить проект на GitHub без превышения лимита в 100 МБ на файл, этот бандл был распакован на `index.html`, `src/` и `assets/`.
>
> - **Это обычная минификация Vite/Rollup — не обфускация и не малварь.**
> - **100% офлайн и ноль сетевых запросов:** игра ничего никуда не отправляет и не подгружает внешние скрипты. Все модели, текстуры, лайтмапы и озвучка грузятся строго локально из `./assets/`.
> - **Открытые и читаемые патчи:** все пост-сборочные правки (словарь перевода RU/EN, переключение озвучки, исправление футболки, физика волос, защита от наведения сквозь стены и упаковщик) лежат в виде обычного читаемого Python-кода в [`tools/`](tools/).

---

## 🚀 Локальный запуск (распакованная версия)

Браузеры блокируют `fetch()` по протоколу `file://`, поэтому для распакованной версии поднимите любой статический HTTP-сервер в корне репозитория:

```bash
python -m http.server 8000
```

После этого откройте в браузере **`http://localhost:8000`**.

---

## 🔧 Сборка однофайлового HTML

Чтобы заново упаковать автономный офлайн-файл `dist/Haruko-Zhdet.html` из файлов этого репозитория:

```bash
python tools/pack_singlefile.py
```

Готовый файл сохранится в `dist/Haruko-Zhdet.html`.

---

## 📁 Структура репозитория

```text
haruko-waits/
├── index.html                   # Точка входа для запуска распакованной версии
├── src/
│   ├── style.css                # Стили интерфейса и встроенные шрифты (SIL OFL)
│   ├── bootstrap.js             # Рантайм RU/EN локализации и загрузчик ресурсов
│   └── main.js                  # Production-бандл Vite (Three.js, Rapier3D, локации, сюжет, звук)
├── assets/
│   ├── bake/                    # 5 предрасчитанных GI-карт освещения (*.hkgi)
│   ├── haruko/                  # 3D-модель персонажа (haruko.glb) и текстуры WebP
│   ├── voice/                   # 224 оригинальные русские реплики (*.mp3 + manifest.json)
│   └── voice_en/                # 224 английские реплики (*.mp3 + manifest.json)
├── docs/
│   └── screenshots/             # 6 реальных 3D-рендеров, снятых на пресете Макс.
├── prompt/
│   └── MISIDEen_30k.md          # Оригинальный промпт создания (API-ключ Fish Audio скрыт)
└── tools/
    ├── pack_singlefile.py       # Сборщик автономного Haruko-Zhdet.html
    └── patches/                 # Читаемые исходники патчей (RU/EN, озвучка, футболка, волосы, стены)
```

---

## 📝 Промпт создания

Оригинальный промпт, по которому создавалась игра, находится в [`prompt/MISIDEen_30k.md`](prompt/MISIDEen_30k.md) *(API-ключ Fish Audio заменён на плейсхолдер `<YOUR_FISH_AUDIO_API_KEY>`)*.

---

## 💜 Авторы и атрибуция

> [!IMPORTANT]
> **3D-модель персонажа — Kley (`@Kleymir_Art`)**  
> Базовая 3D-модель персонажа, использованная в этом проекте, создана художником **Kley** ([@Kleymir_Art](https://x.com/Kleymir_Art) · основной аккаунт: [@Kleymir_](https://x.com/Kleymir_)).  
> Все права на 3D-модель персонажа принадлежат исключительно оригинальному автору. Проект является некоммерческим экспериментом; по первому требованию правообладателя модель будет незамедлительно удалена.

<p>
  <a href="https://x.com/Kleymir_Art">
    <img src="https://img.shields.io/badge/Автор_в_X-@Kleymir__Art-1f1726?style=for-the-badge&logo=x&logoColor=white" alt="Kley в X">
  </a>
  <a href="https://patreon.com/kleymirabal">
    <img src="https://img.shields.io/badge/Patreon-Поддержать_Kley-ff424d?style=for-the-badge&logo=patreon&logoColor=white" alt="Patreon Kley">
  </a>
  <a href="https://kleymir.fanbox.cc">
    <img src="https://img.shields.io/badge/Fanbox-kleymir.fanbox.cc-f59e0b?style=for-the-badge" alt="Fanbox Kley">
  </a>
</p>

- **Оптимизация 4K WebGL 2 FPS (`v1.0.1` / PR #1):** [@doldol22312](https://github.com/doldol22312)
- **Синтез озвучки:** Fish Audio (`s2.1-pro-free`)
- **Технологии и шрифты:** Three.js, Rapier3D, Web Audio API, шрифты SIL OFL (Nunito, Comfortaa, Neucha, Rubik Glitch, Press Start 2P)
- **Вдохновение:** жанр психологического аниме-хоррора, популяризированный *MiSide* (оригинальные сюжет, комнаты, диалоги и код)
