# Dendropark Poltava · frontend

[English](#english) | [Українська](#українська)

## English

A React web application for the Poltava dendropark, with visitor-facing pages and an administration interface.

### Project background and my contribution

This was a real-world social-impact project, developed free of charge for a client who did not have a budget for software development. It was part of a practical initiative that gave recent course graduates their first experience working on real client projects, rather than a classroom exercise.

I contributed to developing the technical specification and worked with a team of course graduates to build the application. A separate designer created the design mockups. The implementation was a collaborative effort; the repository does not represent my individual code alone.

### Historical deployment

The team built both the public-facing frontend and an administration interface for managing the content of the actual website. The project was deployed to public web hosting for the client, as confirmed by the project participant. The current availability of the original hosted site, its exact address, and the deployment dates have not been independently verified.

The features below describe the source code in this repository.

### Features visible in the code

- Visitor pages: park description, locations, visitor notices, calendar and event chronicles, services, contact information, and ways to help the park.
- Administrative routes for products, trails (named `trials` in the code), locations, documents, donations, services and events.
- Login and client-side route handling for the administration interface.
- Ukrainian and English interface localization with i18next.
- Lazy-loaded pages and client-side routing.

### Technology and structure

React 18, JavaScript, Vite 4, React Router 6, Axios, i18next/react-i18next, SCSS, and Ant Design (among other UI dependencies declared in [package.json](package.json)).

| Path | Purpose |
| --- | --- |
| [src/App.jsx](src/App.jsx) | Main application routes |
| [src/pages](src/pages) | Visitor-facing pages |
| [src/components](src/components) | Reusable components and layouts |
| [src/adminPanel](src/adminPanel) | Administration pages and API client modules |
| [src/context](src/context) | Shared React context |
| [src/utils/localization](src/utils/localization) | Localization configuration and dictionaries |

The frontend API client uses the relative base URL `/api`. The companion [backend repository](https://github.com/NadyaHristuk/Dendropark-Poltava-Back) contains the corresponding Express routes. The Vite configuration does not currently specify a development proxy, so a matching backend and same-origin routing or a local proxy are needed for API-dependent features.

### Local development status

This is an older project snapshot. A fresh install/build has not yet been verified: the package manifest and lockfile differ (including the `@esbuild/linux-x64` declaration), and the postinstall script explicitly installs a Linux x64 package. Reconcile those files and confirm a compatible Node.js/npm environment before attempting a reproducible install. No current public deployment is claimed.

Once the dependencies and API environment are ready, the existing scripts are:

```bash
npm run dev       # start the Vite development server
npm run build     # produce the production bundle
npm run preview   # preview the built bundle
```

The `deploy` script is intentionally not part of local verification.

---

## Українська

React-застосунок для Полтавського дендропарку зі сторінками для відвідувачів та адміністративним інтерфейсом.

### Історія проєкту та мій внесок

Це реальний соціальний проєкт, розроблений безоплатно для замовника, який не мав бюджету на розробку програмного забезпечення. Він був частиною практичної ініціативи, що давала випускникам курсу перший досвід роботи над реальними проєктами для замовників, а не лише навчальними завданнями.

Я брала участь у розробці технічного завдання та працювала над застосунком разом із командою випускників. Макети підготувала окрема дизайнерка. Реалізація була спільною роботою команди; код репозиторію не є виключно моїм особистим внеском.

### Історичне розгортання

Команда розробила як публічну частину сайту, так і адміністративний інтерфейс для керування вмістом реального сайту. За підтвердженням учасниці проєкту, застосунок був розгорнутий на публічному вебхостингу для замовника. Поточна доступність оригінального сайту, його точна адреса та дати розгортання незалежно не перевірені.

Нижче описано можливості, наявні у вихідному коді.

### Функціональність, представлена в коді

- Сторінки для відвідувачів: опис парку й локацій, оголошення, календар і хроніка подій, послуги, контакти та способи допомоги парку.
- Адміністративні маршрути для товарів, маршрутів у парку (позначені в коді як `trials`), локацій, документів, благодійної допомоги, послуг і подій.
- Вхід до адміністративного інтерфейсу та клієнтська перевірка маршрутів.
- Українська й англійська локалізації через i18next.
- Відкладене завантаження сторінок і клієнтська маршрутизація.

### Технології та структура

React 18, JavaScript, Vite 4, React Router 6, Axios, i18next/react-i18next, SCSS та Ant Design (серед інших UI-залежностей у [package.json](package.json)).

| Шлях | Призначення |
| --- | --- |
| [src/App.jsx](src/App.jsx) | Основні маршрути застосунку |
| [src/pages](src/pages) | Сторінки для відвідувачів |
| [src/components](src/components) | Компоненти та макети сторінок |
| [src/adminPanel](src/adminPanel) | Адміністративні сторінки та модулі API |
| [src/context](src/context) | Спільний React-контекст |
| [src/utils/localization](src/utils/localization) | Налаштування локалізації та словники |

API-клієнт використовує відносну базову адресу `/api`. У [репозиторії серверної частини](https://github.com/NadyaHristuk/Dendropark-Poltava-Back) є відповідні маршрути Express. У конфігурації Vite наразі не задано dev-проксі, тому для функцій, що потребують даних API, необхідні серверна частина та маршрутизація через той самий origin або локальний проксі.

### Стан локального запуску

Це попередня версія проєкту. Встановлення залежностей і збирання з чистого клонування ще не перевірено: маніфест залежностей і lockfile відрізняються (зокрема декларацією `@esbuild/linux-x64`), а postinstall-скрипт явно встановлює пакет для Linux x64. Перед відтворюваним встановленням потрібно узгодити ці файли й перевірити сумісність Node.js/npm. Наявність актуального публічного розгортання не підтверджено.

Після підготовки залежностей та API-середовища можна використовувати наявні скрипти:

```bash
npm run dev       # локальний сервер Vite
npm run build     # збирання застосунку
npm run preview   # перегляд зібраного застосунку
```

Скрипт `deploy` не належить до локальної перевірки.
