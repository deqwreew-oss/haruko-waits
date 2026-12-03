<div align="center">

<p>
  <a href="README.md"><img src="https://img.shields.io/badge/English-3b2238?style=for-the-badge" alt="English"></a>
  <a href="README.ru.md"><img src="https://img.shields.io/badge/Русский-ff8fb3?style=for-the-badge" alt="Русский"></a>
</p>

# Харуко ждёт

**3D психологическая аниме-игра от первого лица прямо в браузере**  
*Three.js · WebGL 2 · Rapier3D · Web Audio · текст на RU, EN и PT-BR · озвучка на RU и EN*

<p>
  <a href="https://haruko-waits-vercel.vercel.app/">
    <img src="docs/art/play-banner-ru.png" alt="Поиграть в Харуко ждёт прямо в браузере на haruko-waits-vercel.vercel.app" width="100%">
  </a>
</p>

<p>
  <a href="https://github.com/deqwreew-oss/haruko-waits/releases/latest"><img src="https://img.shields.io/badge/Скачать_офлайн_HTML-v1.0.1_(182_МБ)-8b5cf6?style=for-the-badge&logo=github&logoColor=white" alt="Скачать офлайн HTML"></a>
  <img src="https://img.shields.io/badge/Производительность-~120_FPS_в_среднем-f472b6?style=for-the-badge" alt="120 FPS">
  <img src="https://img.shields.io/badge/Озвучка-224_RU_+_224_EN-c084fc?style=for-the-badge" alt="Двойная озвучка">
  <a href="https://github.com/deqwreew-oss/haruko-waits/stargazers"><img src="https://img.shields.io/github/stars/deqwreew-oss/haruko-waits?style=for-the-badge&color=ffb3c9&labelColor=3b2238" alt="Звёзды"></a>
</p>

<img src="docs/screenshots/hero-menu.jpg" alt="Харуко ждёт — Главное меню" width="100%">

</div>

<br>

> [!TIP]
> **Поиграть можно прямо здесь без скачивания:** **[https://haruko-waits-vercel.vercel.app/](https://haruko-waits-vercel.vercel.app/)**  
> Нужна полностью офлайн-версия? Скачай один файл **`Haruko-Zhdet.html`** (`~182 МБ`) из **[последнего релиза (v1.0.1)](https://github.com/deqwreew-oss/haruko-waits/releases/latest)** и просто открой его в Chrome, Edge или Firefox.

<img src="docs/art/divider.svg" alt="" width="100%">

## Как сделана игра

Игра сделана **ваншотом** плюс **одной правкой для оптимизации**:

1. **Ваншот на Sonnet Next:** вся игра (3D-комнаты, свет, шейдеры, сюжет, музыка, звуки, интерфейс) была собрана с одного промпта ([`prompt/MISIDEen_30k.md`](prompt/MISIDEen_30k.md)) с помощью нескольких субагентов. Из стороннего использовались только 3D-модель персонажа и озвучка Fish Audio.
2. **Оптимизация на Gemini 4 Neon:** второй промпт делался только для оптимизации (в среднем ~120 FPS) и полировки (английский перевод и озвучка, фиксы волос, футболки и стен, 4K WebGL 2), чтобы получить плавный опыт от игры. **Больше ничего не менялось** — Неон не трогал модель, сюжет, локации и саму основу игры.

<img src="docs/art/divider.svg" alt="" width="100%">

## Скриншоты

*Все кадры сняты в реальном времени в 1280×720 напрямую из игры на пресете графики **Макс.***

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/living-day.jpg" alt="Гостиная (день)" width="100%"><br>
      <sub><b>Гостиная (день)</b> — солнечная пастельная квартира и Харуко</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/living-horror.jpg" alt="Гостиная (хоррор)" width="100%"><br>
      <sub><b>Гостиная (хоррор)</b> — тёмный контраст и глитч-окна</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/bedroom.jpg" alt="Спальня" width="100%"><br>
      <sub><b>Спальня</b> — туалетный столик, заметки и вид из окна</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/corridor.jpg" alt="Бесконечный коридор" width="100%"><br>
      <sub><b>Бесконечный коридор</b> — запечённый свет и аномалии</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/dreamcore.jpg" alt="Дримкор" width="100%"><br>
  <sub><b>Дримкор</b> — парящие фрагменты квартиры, арка из сакуры и остановленные часы 17:40</sub>
</p>

<img src="docs/art/divider.svg" alt="" width="100%">

## Что внутри

| Раздел | Подробности |
| :--- | :--- |
| **Онлайн или офлайн** | Мгновенный запуск в браузере на **[haruko-waits-vercel.vercel.app](https://haruko-waits-vercel.vercel.app/)** или полностью офлайн через один файл `Haruko-Zhdet.html`. |
| **~120 FPS и 4K пресеты** | Пресеты `Макс.`, `Высокое`, `Среднее` и `Низкое`, ползунок масштаба рендера (`50%–100%`), счётчик FPS и 4K WebGL 2 оптимизации из `v1.0.1` (фикс MSAA stencil, умные тени, отключение зеркала за закрытой дверью). |
| **Текст на RU, EN и PT-BR** | Переключатель **RU \| EN \| PT** в меню и настройках. Интерфейс, субтитры, записки и надписи переведены на бразильский португальский. Озвучка доступна на русском и английском (по 224 реплики с липсинком). |
| **Полировка и фиксы** | Выровнена посадка белой футболки, плавная физика волос без привязки к FPS (30–240+ FPS) и точная проверка стен/дверей, чтобы объекты не подсвечивались сквозь стены. |

<img src="docs/art/divider.svg" alt="" width="100%">

## Локальный запуск и код в `src/`

Браузеры блокируют `fetch()` по протоколу `file://`, поэтому для распакованной версии подними любой локальный HTTP-сервер в корне репозитория:

```bash
python -m http.server 8000
```

После этого открой **`http://localhost:8000`**.  
Чтобы собрать обратно единый офлайн-файл (`dist/Haruko-Zhdet.html`), выполни:

```bash
python tools/pack_singlefile.py
```

> [!NOTE]
> **Почему `src/main.js` минифицирован?** Это обычный production-бандл Vite, распакованный из `Haruko-Zhdet.html`, чтобы каждый файл был меньше лимита GitHub 100 МБ (не обфускация и не малварь). Игра работает 100% офлайн без сетевых запросов и грузит всё только из `./assets/`. Читаемые скрипты патчей и упаковщик лежат в [`tools/`](tools/).

<img src="docs/art/divider.svg" alt="" width="100%">

## Авторы

- **Идея и промпт:** Just a dragon ([@Waguri_Kaoruko8](https://x.com/Waguri_Kaoruko8))
- **Генерация игры по промпту:** [@uiduqwer](https://t.me/uiduqwer) (Telegram)
- **Оптимизация 4K WebGL 2 (`v1.0.1`, PR #1):** [@doldol22312](https://github.com/doldol22312) с **Gemini 4 Neon**
- **Оптимизация FPS, фиксы, EN локализация и оформление README:** **Gemini 4 Neon**
- **Озвучка:** Fish Audio (`s2.1-pro-free`)
- **Технологии:** Three.js, Rapier3D, Web Audio API, шрифты SIL OFL

> [!IMPORTANT]
> **3D-модель персонажа — Kley ([@Kleymir_Art](https://x.com/Kleymir_Art) / [@Kleymir_](https://x.com/Kleymir_))**  
> Все права на 3D-модель принадлежат автору. Проект некоммерческий; если автор попросит убрать модель, она будет сразу удалена.

<p>
  <a href="https://x.com/Kleymir_Art"><img src="https://img.shields.io/badge/Автор_в_X-@Kleymir__Art-24172b?style=for-the-badge&logo=x&logoColor=white" alt="Kley в X"></a>
  <a href="https://patreon.com/kleymirabal"><img src="https://img.shields.io/badge/Patreon-kleymirabal-ff424d?style=for-the-badge&logo=patreon&logoColor=white" alt="Patreon Kley"></a>
  <a href="https://kleymir.fanbox.cc"><img src="https://img.shields.io/badge/Fanbox-kleymir.fanbox.cc-f59e0b?style=for-the-badge" alt="Fanbox Kley"></a>
</p>
