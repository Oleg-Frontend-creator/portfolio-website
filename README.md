# ModernStack · первая версия портфолио

**[Открыть актуальный сайт ↗](https://modernstack.ru/)**　 · 　[Новые кейсы и открытый код](https://github.com/Oleg-Frontend-creator)

В этом репозитории хранится ранняя версия моего сайта на HTML, CSS и JavaScript. Для неё я разделил стили и скрипты по страницам и настроил сборку через Webpack. Текущую версию ModernStack я разработал отдельно на Next.js.

## Что можно посмотреть

- [Главную страницу](src/pages/index.html) с услугами и подборкой работ.
- Шаблоны [кейса](src/pages/project-details.html) и [услуги](src/pages/service-details.html).
- [Точки входа JavaScript](src/js/entries) и [конфигурацию Webpack](webpack.config.js), которые разделяют код первого экрана и отложенные модули.

## Локальная сборка

Понадобится Node.js версии 20 или новее.

```bash
npm install
npm run dev
```

Для сборки оптимизированной версии выполните `npm run build`.

---

[Олег Галузинский](https://github.com/Oleg-Frontend-creator)　 · 　[Портфолио](https://modernstack.ru/)　 · 　[Обсудить проект в Telegram](https://t.me/galuzinsky_oleg)
