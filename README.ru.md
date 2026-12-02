<div align="center">

<p>
  <a href="README.md"><img src="https://img.shields.io/badge/English-3b2238?style=for-the-badge" alt="English"></a>
  <a href="README.ru.md"><img src="https://img.shields.io/badge/Русский-ff8fb3?style=for-the-badge" alt="Русский"></a>
</p>

<img src="docs/banner-ru.svg" alt="Харуко ждёт" width="100%">

<p>
  <a href="https://github.com/deqwreew-oss/haruko-waits/releases/latest"><img src="https://img.shields.io/badge/Скачать-Haruko--Zhdet.html_(v1.0.1)-ff6fa5?style=for-the-badge&logo=github&logoColor=white" alt="Скачать v1.0.1"></a>
  <img src="https://img.shields.io/badge/Текст_+_озвучка-RU_%7C_EN-c084fc?style=for-the-badge" alt="RU и EN">
  <a href="https://github.com/deqwreew-oss/haruko-waits/stargazers"><img src="https://img.shields.io/github/stars/deqwreew-oss/haruko-waits?style=for-the-badge&color=ffb3c9&labelColor=3b2238" alt="Звёзды"></a>
</p>

<img src="docs/screenshots/hero-menu.jpg" alt="Главное меню" width="100%">

</div>

<br>

## Как поиграть

Скачай один офлайн-файл **`Haruko-Zhdet.html`** (`~182 МБ`) и просто открой его в Chrome, Edge или Firefox. Установка и интернет не нужны:

- **[Скачать последний релиз (v1.0.1)](https://github.com/deqwreew-oss/haruko-waits/releases/latest)**

<img src="docs/divider.svg" alt="" width="100%">

## Рендеры из игры

Все скриншоты сняты напрямую из игры на пресете **Макс.**

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/living-day.jpg" alt="Гостиная днём" width="100%"><br>
      <sub><b>Гостиная (день)</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/living-horror.jpg" alt="Гостиная (хоррор)" width="100%"><br>
      <sub><b>Гостиная (хоррор)</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/bedroom.jpg" alt="Спальня" width="100%"><br>
      <sub><b>Спальня</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/corridor.jpg" alt="Коридор" width="100%"><br>
      <sub><b>Бесконечный коридор</b></sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/dreamcore.jpg" alt="Дримкор" width="100%"><br>
  <sub><b>Дримкор</b></sub>
</p>

<img src="docs/divider.svg" alt="" width="100%">

## Что внутри

3D психологическая аниме-игра в духе MiSide, работающая прямо в браузере. Все комнаты, свет, текстуры, шейдеры, сюжет, музыка и звуки сделаны процедурно кодом (Three.js + WebGL 2 + Rapier3D + Web Audio). Из стороннего использовались только 3D-модель персонажа и озвучка Fish Audio.

- **Русский и английский:** язык переключается на лету в меню. Переведены интерфейс, субтитры, записки, 3D-плакаты в комнатах и вся озвучка (224 RU + 224 EN реплики с липсинком).
- **Графика и FPS:** пресеты `Макс.`, `Высокое`, `Среднее` и `Низкое`, ползунок масштаба рендера, счётчик FPS и 4K WebGL 2 оптимизации из `v1.0.1`.
- **Исправления:** поправленная посадка футболки, плавная физика волос без привязки к FPS и защита от наведения на объекты сквозь стены.

<img src="docs/divider.svg" alt="" width="100%">

## Про код в папке `src/`

> [!NOTE]
> `src/main.js` это собранный Vite-бандл, распакованный из `Haruko-Zhdet.html` (чтобы каждый файл укладывался в лимит GitHub 100 МБ). Это обычная минификация Vite, не обфускация и не малварь. Игра работает на 100% офлайн, не делает никаких сетевых запросов и грузит всё только из `./assets/`. Все скрипты патчей и сборщик лежат обычным читаемым Python-кодом в [`tools/`](tools/).

## Запуск и сборка локально

Запуск распакованной версии (браузеры не дают делать `fetch()` через `file://`):

```bash
python -m http.server 8000
```

Потом открой `http://localhost:8000`.

Собрать обратно единый офлайн-файл (`dist/Haruko-Zhdet.html`):

```bash
python tools/pack_singlefile.py
```

Оригинальный промпт, по которому сделана игра, лежит в [`prompt/MISIDEen_30k.md`](prompt/MISIDEen_30k.md) (API-ключ вырезан).

<img src="docs/divider.svg" alt="" width="100%">

## Авторы

> [!IMPORTANT]
> **3D-модель персонажа: Kley ([@Kleymir_Art](https://x.com/Kleymir_Art) / [@Kleymir_](https://x.com/Kleymir_))**  
> Все права на 3D-модель принадлежат автору. Проект некоммерческий; если автор попросит убрать модель, она будет сразу удалена.

<p>
  <a href="https://x.com/Kleymir_Art"><img src="https://img.shields.io/badge/X-@Kleymir__Art-24172b?style=for-the-badge&logo=x&logoColor=white" alt="Kley в X"></a>
  <a href="https://patreon.com/kleymirabal"><img src="https://img.shields.io/badge/Patreon-kleymirabal-ff424d?style=for-the-badge&logo=patreon&logoColor=white" alt="Patreon Kley"></a>
  <a href="https://kleymir.fanbox.cc"><img src="https://img.shields.io/badge/Fanbox-kleymir.fanbox.cc-f59e0b?style=for-the-badge" alt="Fanbox Kley"></a>
</p>

- **Оптимизация 4K WebGL 2 FPS (`v1.0.1`, PR #1):** [@doldol22312](https://github.com/doldol22312)
- **Озвучка:** Fish Audio (`s2.1-pro-free`)
- **Технологии:** Three.js, Rapier3D, Web Audio API, шрифты SIL OFL
