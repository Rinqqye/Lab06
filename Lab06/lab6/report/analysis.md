# Лабораторная работа №6. Анализ платформенного решения (CMS/low-code)

**Тема:** Анализ платформенного решения (CMS/low-code)  
**Платформа:** Wix  
**Учебный цифровой продукт:** Сайт студии фотографии с услугами и портфолио  
**Вариант:** 5  
**Выполнил:** Емельянов Павел

> **Примечание.** Возможности Wix изучены по документации. Структура сайта и примеры съёмок разработаны для учебного проекта.

## 1. Выбранная платформа и источники

### 1.1. Назначение и класс решения

[Wix](https://www.wix.com/) — визуальный конструктор сайтов со встроенной системой управления контентом (CMS). Страницы можно собирать без программирования. Для нестандартных функций доступна разработка на JavaScript с помощью Velo [2](https://support.wix.com/en/article/cms-content-management-system-an-overview), [12](https://support.wix.com/en/article/developing-custom-websites).

**Способ предоставления:** облачный сервис. Сайт работает на серверах Wix. Подключение собственного домена не меняет место размещения [1](https://support.wix.com/en/article/exporting-or-embedding-your-wix-site-elsewhere).

**Проект «Кадр»** — сайт небольшой фотостудии, которая проводит портретные и предметные съёмки. Посетитель может узнать стоимость услуги, оценить работы фотографа и договориться о съёмке.

**Ключевые функции проекта:**

1. Просмотр услуг, цен и продолжительности съёмок.
2. Выбор фотосерии по обложке в портфолио.
3. Просмотр фотографий на отдельной странице серии.
4. Отправка заявки и уведомление менеджера по электронной почте.
5. Обновление цен и публикация новых серий сотрудником студии.

**Условия исследования:** изучены инструкции для Wix Editor и Wix CMS. Вход в редактор и покупка тарифа не выполнялись. В редакторе Wix Harmony порядок подключения данных отличается [6](https://support.wix.com/en/article/cms-displaying-dynamic-content-in-a-repeater).

**Условие запуска.** Wix сообщает об ограничении доступа к своим сервисам для резидентов России с 12 сентября 2024 года [18](https://support.wix.com/en/article/about-wixcom-services-operations-in-russia). Вариант задания не указывает страну студии. В разделах 2–7 технические возможности оцениваются для владельца, которому сервис доступен. Для студии с владельцем-резидентом России рекомендация приведена отдельно.

### 1.2. Источники

| № | Источник | Для чего используется |
|---|---|---|
| 1 | Хостинг Wix | Условия размещения и переноса сайта |
| 2–7 | Wix Editor и CMS | Шаблоны, списки, страницы серий и галереи |
| 8–10 | Коллекции CMS | Типы полей, связи и права доступа |
| 11–12 | Wix Editor и Velo | Публикация сайта и добавление собственного кода |
| 13–15 | Wix Forms и Automations | Приём заявок и оповещение менеджера |
| 16–17 | Управление данными CMS | Экспорт и ограничения объёма данных |
| 18 | Условия доступа к Wix | Региональные ограничения |

**Дата обращения:** 20.12.2026. Ссылки приведены в конце отчёта.

## 2. Страницы, шаблоны и компоненты

### 2.1. Структура интерфейса проекта

Для сайта студии предлагаются пять страниц.

- **Главная** — краткое описание студии и переход к услугам.
- **Услуги** — виды съёмки, стоимость и длительность.
- **Портфолио** — карточки серий с обложками.
- **Страница серии** — название, галерея и кнопка перехода к заявке.
- **Заявка** — выбор услуги, адрес для ответа и комментарий.

### 2.2. Шаблоны и элементы

Шаблон сайта задаёт исходное оформление. Повторитель позволяет оформить одну карточку сразу для всех записей списка [3](https://support.wix.com/en/article/wix-editor-getting-a-new-template-for-your-site), [6](https://support.wix.com/en/article/cms-displaying-dynamic-content-in-a-repeater).

«Услуги» и «Портфолио» показывают списки записей. У каждой серии есть собственный адрес. При переходе по нему Wix подставляет фотографии выбранной съёмки в общий макет [4](https://support.wix.com/en/article/cms-setting-up-a-dynamic-list-page), [5](https://support.wix.com/en/article/cms-setting-up-a-dynamic-item-page).

| Элемент | Назначение на сайте | Способ настройки | Статус вывода |
|---|---|---|---|
| Шаблон сайта | Задать исходный вид страниц | Выбрать подходящий макет, изменить оформление и содержимое | Подтверждено [3](https://support.wix.com/en/article/wix-editor-getting-a-new-template-for-your-site) |
| Динамическая страница серии | Показать одну съёмку | Связать страницу с коллекцией серий и задать структуру адреса | Подтверждено [5](https://support.wix.com/en/article/cms-setting-up-a-dynamic-item-page) |
| Повторитель (Repeater) | Вывести карточки в одном стиле | Оформить одну карточку и связать её элементы с полями коллекции | Подтверждено [6](https://support.wix.com/en/article/cms-displaying-dynamic-content-in-a-repeater) |
| Текст | Показать название услуги | Привязать текстовый элемент к полю названия | Подтверждено [6](https://support.wix.com/en/article/cms-displaying-dynamic-content-in-a-repeater) |
| Изображение | Вывести обложку серии | Указать поле с изображением в настройках подключения | Подтверждено [6](https://support.wix.com/en/article/cms-displaying-dynamic-content-in-a-repeater) |
| Кнопка | Открыть выбранную серию | Связать действие кнопки с динамической страницей записи | Переход предложен для проекта [4](https://support.wix.com/en/article/cms-setting-up-a-dynamic-list-page), [5](https://support.wix.com/en/article/cms-setting-up-a-dynamic-item-page) |
| Wix Pro Gallery | Показать кадры одной съёмки | Подключить галерею к полю Media Gallery | Подтверждено [7](https://support.wix.com/en/article/cms-connecting-the-media-gallery-collection-field-type-to-a-pro-gallery) |
| Wix Forms | Принять запрос клиента | Добавить поля для выбора услуги, почты и комментария | Поля выбраны для проекта [13](https://support.wix.com/en/article/wix-forms-adding-and-setting-up-a-form-on-your-site) |

### 2.3. Пример последовательности настройки

**Задача:** настроить карточки фотосерий на странице «Портфолио».

1. Создать в CMS коллекцию «Серии», добавить название, обложку и несколько пробных записей.
2. Создать динамическую страницу отдельной серии и страницу списка «Портфолио».
3. Поместить на страницу списка повторитель с изображением, текстом и кнопкой.
4. Нажать **Connect to CMS** и выбрать dataset коллекции «Серии». Dataset связывает элементы страницы с записями CMS.
5. Подключить изображение к полю «Обложка», текст к «Названию», а кнопку к странице текущей серии.
6. В режиме **Preview** открыть две разные карточки и сравнить заголовки и фотографии. После проверки опубликовать сайт через **Publish** [4](https://support.wix.com/en/article/cms-setting-up-a-dynamic-list-page)–[6](https://support.wix.com/en/article/cms-displaying-dynamic-content-in-a-repeater), [11](https://support.wix.com/en/article/wix-editor-saving-previewing-and-publishing-your-site).

Размер обложки, оформление текста и расположение кнопки меняются визуально. Если студия захочет рассчитывать стоимость по индивидуальной формуле с доплатой за каждый час и ретушь, в проекте для этого понадобится отдельный расчётный модуль, например на Velo [12](https://support.wix.com/en/article/developing-custom-websites). Это проектное решение, которое нужно проверить на тестовых заказах.

## 3. Контент и способы настройки

### 3.1. Модель контента

Редактор добавляет в коллекцию запись и заполняет её поля. Тип поля определяет, какие значения можно вводить и как их выводить на странице [2](https://support.wix.com/en/article/cms-content-management-system-an-overview), [8](https://support.wix.com/en/article/cms-formerly-content-manager-about-your-collection-fields). Ниже предложена структура данных студии.

| Сущность | Поле | Тип / смысл | Связь |
|---|---|---|---|
| Услуга | Название | Text — Например, «Студийный портрет» | — |
| Услуга | Цена от | Number — Минимальная стоимость съёмки в валюте студии | — |
| Услуга | Длительность | Number — Количество минут | — |
| Услуга | Описание | Text — Что входит в стоимость | — |
| Серия | Название | Text — Например, «Портрет у окна» | — |
| Серия | Обложка | Image — Превью для списка | — |
| Серия | Фотографии | Media Gallery — Кадры для страницы серии | — |
| Серия | Услуга | Reference — ссылка на запись | Серия → Услуга |

**Связь один ко многим.** «Портрет у окна» и «Вечерний свет» могут ссылаться на одну услугу «Студийный портрет» [9](https://support.wix.com/en/article/cms-using-reference-fields-to-display-content-from-multiple-collections). Цена хранится только у услуги. При изменении цены редактор исправит одну запись. Если серия должна относиться сразу к нескольким услугам, одиночную ссылку придётся пересмотреть.

Заявки хранятся отдельно в таблице ответов Wix Forms [14](https://support.wix.com/en/article/wix-forms-viewing-and-managing-a-submissions-table). Выбранная услуга передаётся как текстовое значение формы. Автоматическая синхронизация вариантов формы с CMS в модели не предполагается. При переименовании услуги нужно обновить и форму.

### 3.2. Способы настройки

| Категория | Пример для проекта | Ограничение |
|---|---|---|
| Без программирования | Изменить размер обложки, добавить поле цены, проверить страницу через Preview и опубликовать через Publish [6](https://support.wix.com/en/article/cms-displaying-dynamic-content-in-a-repeater), [8](https://support.wix.com/en/article/cms-formerly-content-manager-about-your-collection-fields), [11](https://support.wix.com/en/article/wix-editor-saving-previewing-and-publishing-your-site) | Стоимость по индивидуальной формуле потребует отдельного расчёта |
| Через готовые настройки | Установить режим Read-only для вывода данных и разрешить посетителям только чтение коллекции [10](https://support.wix.com/en/article/cms-working-with-the-dataset-mode-and-collection-permissions) | Режим dataset и права самой коллекции нужно проверять отдельно |
| Через код и внешние сервисы | Рассчитать стоимость на Velo или связать сайт с календарём [12](https://support.wix.com/en/article/developing-custom-websites) | Нужно проверить доступ к календарю и обработку одновременных запросов |

**Штатное изменение.** Чтобы показать длительность съёмки, достаточно вывести уже имеющееся числовое поле в карточке услуги.

**Требует проверки.** При мгновенной записи двух клиентов на одно время календарь должен подтвердить только один запрос. Простая отправка формы такой гарантии не даёт.

## 4. Интеграции и обмен данными

### 4.1. Доступные механизмы

| Механизм | Назначение | Направление данных | Источник / ограничение |
|---|---|---|---|
| Wix Automations | Уведомить менеджера | Wix Forms → Automations → почта студии | Проверить форму и получателя [13](https://support.wix.com/en/article/wix-forms-adding-and-setting-up-a-form-on-your-site)–[15](https://support.wix.com/en/article/wix-forms-choosing-who-gets-notified-about-form-submissions) |
| Экспорт CSV | Выгрузить прайс для сверки | CMS → файл → табличный редактор | Разовая копия без синхронизации [16](https://support.wix.com/en/article/cms-formerly-content-manager-exporting-content-from-your-collection) |

### 4.2. Сценарий интеграции

**Проектная задача:** сообщить менеджеру о новой заявке на съёмку.

1. Посетитель открывает страницу «Заявка», выбирает услугу, указывает адрес для ответа и желаемую дату в комментарии.
2. После нажатия «Отправить» Wix Forms принимает значения полей и сохраняет ответ в таблице формы [14](https://support.wix.com/en/article/wix-forms-viewing-and-managing-a-submissions-table).
3. Событие отправки выбранной формы запускает правило Wix Automations [15](https://support.wix.com/en/article/wix-forms-choosing-who-gets-notified-about-form-submissions).
4. Действие **Send an email** отправляет менеджеру уведомление о новом запросе. В проекте достаточно указать название формы без контактных данных клиента.
5. Менеджер открывает таблицу ответов, проверяет свободное время и связывается с клиентом. До согласования дата остаётся свободной.

**Два риска интеграции.** Если уведомление попадёт в спам, менеджер может пропустить заявку. Поэтому в конце смены он сверяет почту с таблицей ответов. Если получателем останется бывший сотрудник, сведения о заявках уйдут постороннему. При смене команды нужно проверить получателей и права доступа к ответам.

**Статус:** сценарий спроектирован по инструкциям Wix. Доставка письма не проверялась.

## 5. Логическая схема цифрового продукта

![Страницы фотостудии, чтение двух коллекций CMS и отправка заявки](product_scheme.svg)

**Исходный файл схемы:** [product_scheme.svg](product_scheme.svg)

**Граница ответственности.** Синим показаны страницы проекта, зелёным — механизмы Wix и размещённые в них данные, оранжевым — внешний почтовый ящик. Стрелки показывают переходы, передачу данных и ссылку между записями. Названия коллекций и маршрут посетителя предложены для учебного сайта. Внутреннее устройство серверов Wix на схеме не рассматривается.

**Путь пользовательского действия — просмотр фотосерии:**

1. Посетитель открывает «Услуги». Через dataset карточки получают названия и цены из коллекции «Услуги».
2. Посетитель переходит в «Портфолио». Повторитель показывает обложки из коллекции «Серии».
3. По кнопке на карточке «Портрет у окна» открывается уникальный адрес этой серии.
4. Dataset динамической страницы предоставляет данные выбранной записи. Wix Pro Gallery выводит содержимое поля «Фотографии» [5](https://support.wix.com/en/article/cms-setting-up-a-dynamic-item-page), [7](https://support.wix.com/en/article/cms-connecting-the-media-gallery-collection-field-type-to-a-pro-gallery).
5. Посетитель видит кадры выбранной съёмки и может перейти к заявке. Просмотр не изменяет записи в коллекциях.

## 6. Ограничения кастомизации и зависимость от платформы

| Риск | Когда возникает проблема | Основание | Как снизить риск |
|---|---|---|---|
| Смена шаблона | Студия хочет заменить оформление всего готового сайта одним действием | В Wix Editor для перехода на другой шаблон создают новый сайт [3](https://support.wix.com/en/article/wix-editor-getting-a-new-template-for-your-site) | До наполнения проверить макет на вертикальных и горизонтальных кадрах |
| Квоты CMS | Архив серий и число записей растут | Квоты зависят от плана [17](https://support.wix.com/en/article/cms-understanding-collection-storage-limits-and-quotas) | Оценить прирост записей за год и отдельно проверить объём хранилища фотографий |
| Расхождение справочников | Услугу переименовали, а в форме осталось старое название | В проекте варианты формы и коллекция редактируются отдельно [8](https://support.wix.com/en/article/cms-formerly-content-manager-about-your-collection-fields), [13](https://support.wix.com/en/article/wix-forms-adding-and-setting-up-a-form-on-your-site) | При обновлении прайса проверять форму и отправлять тестовую заявку |
| Потеря уведомлений | Адрес менеджера изменился | Получатели задаются в автоматизации [15](https://support.wix.com/en/article/wix-forms-choosing-who-gets-notified-about-form-submissions) | Проверять доставку после смены адреса и сверять заявки с таблицей [14](https://support.wix.com/en/article/wix-forms-viewing-and-managing-a-submissions-table) |
| Зависимость от Wix | Студия хочет переехать на свой сервер | Экспорт CSV доступен, работа сайта зависит от хостинга Wix [1](https://support.wix.com/en/article/exporting-or-embedding-your-wix-site-elsewhere), [16](https://support.wix.com/en/article/cms-formerly-content-manager-exporting-content-from-your-collection) | Хранить оригиналы кадров, выгрузки коллекций и описание логики отдельно |
| Недоступность сервиса | Аккаунт принадлежит резиденту России | Ограничение самого поставщика [18](https://support.wix.com/en/article/about-wixcom-services-operations-in-russia) | До начала работ проверить доступность сервиса для владельца. При ограничении выбрать другую основу |

### 6.1. Оценка переносимости

**Зависимость от поставщика (vendor lock-in).** В CSV можно передать названия услуг, описания и цены. Для переноса портфолио студии стоит завести постоянные коды серий и услуг, а также хранить соответствие кодов и файлов фотографий. На пробном переносе нужно восстановить одну услугу и две связанные серии и проверить порядок кадров. Отдельно придётся воспроизвести шаблоны страниц, привязки dataset, форму и правило отправки писем. Выгрузка коллекции их не восстанавливает [1](https://support.wix.com/en/article/exporting-or-embedding-your-wix-site-elsewhere), [16](https://support.wix.com/en/article/cms-formerly-content-manager-exporting-content-from-your-collection).

**Предлагаемые меры:**

1. Хранить оригиналы кадров вне Wix в папках с кодами серий.
2. После изменения прайса выгружать коллекции в CSV и проверять связи между записями.
3. Сохранить макеты страниц и описание правила уведомления менеджера.

## 7. Применимость платформы и рекомендации

### 7.1. Матрица применимости

| Тип проекта | Ключевые требования | Оценка | Обоснование |
|---|---|---|---|
| Лендинг | Описание одной акции, примеры работ, заявка | Подходит | Достаточно шаблона и формы с уведомлением [3](https://support.wix.com/en/article/wix-editor-getting-a-new-template-for-your-site), [15](https://support.wix.com/en/article/wix-forms-choosing-who-gets-notified-about-form-submissions). |
| Корпоративный сайт | Страницы компании, команда, новости, контакты | Подходит при условиях | Новости удобно выводить через общий макет [5](https://support.wix.com/en/article/cms-setting-up-a-dynamic-item-page). Компания должна принять облачное размещение [1](https://support.wix.com/en/article/exporting-or-embedding-your-wix-site-elsewhere). |
| Регулярно обновляемый каталог | Сотни карточек, цены и обложки | Подходит при условиях | Повторитель выводит записи без ручной вёрстки каждой карточки [6](https://support.wix.com/en/article/cms-displaying-dynamic-content-in-a-repeater). Нужно проверить квоты и порядок обновления данных [17](https://support.wix.com/en/article/cms-understanding-collection-storage-limits-and-quotas). |
| Внутренний сервис с ролями | Несколько этапов согласования, журнал решений, размещение на сервере организации | Не рекомендуется в заданных условиях | Права коллекций регулируют доступ [10](https://support.wix.com/en/article/cms-working-with-the-dataset-mode-and-collection-permissions). Обязательное размещение на собственном сервере несовместимо с моделью Wix [1](https://support.wix.com/en/article/exporting-or-embedding-your-wix-site-elsewhere). Поддержка требуемого журнала не проверялась. |

### 7.2. Рекомендация для фотостудии «Кадр»

**Для студии, которой доступен сервис, рекомендую Wix со штатными CMS, Forms и Automations.** Внешним получателем будет обычная почта студии. Отдельная CRM на первом этапе не требуется.

1. Фотограф сможет публиковать новую серию, заполняя запись по готовому образцу.
2. Менеджер сможет менять цену в одном месте, даже если услуга связана с десятками серий.
3. Для приёма заявки и оповещения менеджера достаточно формы и правила отправки письма.

**Два компромисса.** При переезде придётся заново собрать страницы и автоматизации. Кроме того, менеджер вручную проверяет свободное время и подтверждает запись.

**Когда пересмотреть выбор.** Если потребуется мгновенное бронирование нескольких залов, сначала нужно проверить защиту от двойной записи. Контрольный тест — два одновременных запроса на один зал и час. Допустимо только одно подтверждение. До успешного теста стоит сохранить ручное согласование.

**Для владельца-резидента России** из-за ограничения Wix [18](https://support.wix.com/en/article/about-wixcom-services-operations-in-russia) рекомендую разработать сайт на доступном хостинге с самостоятельно размещаемой CMS. Модель услуг и серий можно сохранить.

### 7.3. Выводы

**Вывод 1.** Повторитель позволяет вывести десятки серий по одному образцу [6](https://support.wix.com/en/article/cms-displaying-dynamic-content-in-a-repeater). При добавлении съёмки фотографу достаточно заполнить новую запись.

**Вывод 2.** Связь между серией и услугой позволяет хранить цену в одном месте [9](https://support.wix.com/en/article/cms-using-reference-fields-to-display-content-from-multiple-collections). При смене прайса редактировать каждую серию не придётся.

**Вывод 3.** Формы и уведомления подходят для приёма запросов [14](https://support.wix.com/en/article/wix-forms-viewing-and-managing-a-submissions-table), [15](https://support.wix.com/en/article/wix-forms-choosing-who-gets-notified-about-form-submissions). Подтверждение времени в предложенной модели остаётся за менеджером.

**Вывод 4.** Экспорт коллекций сохраняет данные, но для переезда придётся восстановить оформление и автоматизации [1](https://support.wix.com/en/article/exporting-or-embedding-your-wix-site-elsewhere), [16](https://support.wix.com/en/article/cms-formerly-content-manager-exporting-content-from-your-collection).

### 7.4. Ограничения исследования

- Редактор Wix и административная панель не тестировались.
- Скорость загрузки галереи и доставка уведомлений не измерялись.
- Лимиты конкретного тарифа и доступ владельца к сервису нужно проверить до запуска.
- Схема отражает проект сайта фотостудии. Внутреннее устройство Wix не исследовалось.

## Источники

1. Wix. Exporting or Embedding Your Wix Site Elsewhere: <https://support.wix.com/en/article/exporting-or-embedding-your-wix-site-elsewhere>
2. Wix. CMS (Content Management System): An Overview: <https://support.wix.com/en/article/cms-content-management-system-an-overview>
3. Wix. Wix Editor: Getting a New Template for Your Site: <https://support.wix.com/en/article/wix-editor-getting-a-new-template-for-your-site>
4. Wix. CMS: Adding and Setting Up a Dynamic List Page: <https://support.wix.com/en/article/cms-setting-up-a-dynamic-list-page>
5. Wix. CMS: Adding and Setting Up a Dynamic Item Page: <https://support.wix.com/en/article/cms-setting-up-a-dynamic-item-page>
6. Wix. CMS: Displaying Collection Content in a Repeater: <https://support.wix.com/en/article/cms-displaying-dynamic-content-in-a-repeater>
7. Wix. CMS: Connecting the Media Gallery Collection Field Type to a Pro Gallery: <https://support.wix.com/en/article/cms-connecting-the-media-gallery-collection-field-type-to-a-pro-gallery>
8. Wix. CMS: About Your Collection Fields: <https://support.wix.com/en/article/cms-formerly-content-manager-about-your-collection-fields>
9. Wix. CMS: Using Reference Fields to Display Content from Multiple Collections: <https://support.wix.com/en/article/cms-using-reference-fields-to-display-content-from-multiple-collections>
10. Wix. CMS: Working with Dataset Modes and Collection Permissions: <https://support.wix.com/en/article/cms-working-with-the-dataset-mode-and-collection-permissions>
11. Wix. Wix Editor: Saving, Previewing and Publishing Your Site: <https://support.wix.com/en/article/wix-editor-saving-previewing-and-publishing-your-site>
12. Wix. Developing Custom Websites: <https://support.wix.com/en/article/developing-custom-websites>
13. Wix. Wix Forms: Adding and Setting Up a Form on Your Site: <https://support.wix.com/en/article/wix-forms-adding-and-setting-up-a-form-on-your-site>
14. Wix. Wix Forms: Viewing and Managing a Submissions Table: <https://support.wix.com/en/article/wix-forms-viewing-and-managing-a-submissions-table>
15. Wix. Wix Forms: Choosing Who Gets Notified About Form Submissions: <https://support.wix.com/en/article/wix-forms-choosing-who-gets-notified-about-form-submissions>
16. Wix. CMS: Exporting Content from Your Collection: <https://support.wix.com/en/article/cms-formerly-content-manager-exporting-content-from-your-collection>
17. Wix. CMS: Understanding Collection Storage Limits and Quotas: <https://support.wix.com/en/article/cms-understanding-collection-storage-limits-and-quotas>
18. Wix. About Wix.com Services & Operations in Russia: <https://support.wix.com/en/article/about-wixcom-services-operations-in-russia>

**Дата обращения ко всем источникам:** 20.12.2026.
