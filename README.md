# Лабораторная работа №1 — HTML и CSS

Тема: «Изучение HTML-тегов и CSS-стилей». Сайт об истории города Енакиево (вариант 6).

## Цель работы

Изучить структуру HTML-документа и теги разметки, применить стилизацию CSS/SCSS и создать многостраничный сайт.

## Страницы сайта

| Страница | Файл | Содержимое |
| --- | --- | --- |
| Главная | `index.html` | Описание города, галерея из 6 фотографий, блок актуальных событий |
| О разработчике | `about.html` | Фотография, краткая биография, диаграмма навыков |
| История | `history.html` | Таблица из 10 значимых событий |
| Инфраструктура | `infrastructure.html` | Географическое положение, встроенная Яндекс Карта, транспорт |
| Культура и искусство | `culture.html` | Музей Г. Т. Берегового, Дворец культуры, фестиваль и выставки |
| Обратная связь | `contact.html` | Форма с полями «Имя», «Email», «Сообщение» и HTML5-валидацией |

Все страницы связаны общим навигационным меню. Форма обратной связи учебная: сообщения никуда не отправляются, так как у сайта нет серверной части.

## Используемые технологии

- HTML5: семантические теги `header`, `nav`, `main`, `section`, `article`, `footer`, `figure`, `figcaption`, `details`, `summary`, `mark`, `time`.
- SCSS (Sass): переменные, миксин `flex-center`, вложенность.
- CSS3: Flexbox, Grid, позиционирование `fixed`, `relative` и `absolute`, обтекание через `float`, псевдоклассы и псевдоэлемент `::before`.

## Структура проекта

```text
enakievo-site/
├── index.html
├── about.html
├── history.html
├── infrastructure.html
├── culture.html
├── contact.html
├── css/
│   ├── style.scss      # исходные стили
│   ├── style.css       # скомпилированные стили
│   └── style.css.map
├── images/             # фотографии города и разработчика
└── README.md
```

## Запуск

1. Скачайте или клонируйте репозиторий.
2. Откройте файл `index.html` в браузере.

Для отображения карты нужен интернет.

После изменения `style.scss` стили нужно скомпилировать заново (требуется установленный Sass):

```bash
sass css/style.scss css/style.css
```

Ссылка на сайт: https://smi92.github.io/enakievo-site/

## Emmet-инструкции

### Главная (index.html)

```text
html:5>(header>nav>ul>li*6>a)+(main>(section.city-description>h1+p)+(section.gallery>h2+figure*6>img+figcaption)+(section.news>h2+article>h3+time+p))+footer>p
```

### О разработчике (about.html)

```text
html:5>(header>nav>ul>li*6>a)+(main>section.about-dev>h1+(div.dev-profile>img.dev-photo+div.dev-bio>h2+p*2)+(div.skills-section>h2+div.skill-bar*4>span.skill-name+div.skill-progress>div.skill-fill))+footer>p
```

### История (history.html)

```text
html:5>(header>nav>ul>li*6>a)+(main>section.history-section>h1+p+table.history-table>caption+(thead>tr>th*3)+(tbody>tr*10>td*3))+footer>p
```

### Инфраструктура (infrastructure.html)

```text
html:5>(header>nav>ul>li*6>a)+(main>section.infra-section>h1+(article.geo-position>h2+p+div.map-container>iframe)+(article.transport>h2+p+ul.transport-list>li*3>strong))+footer>p
```

### Культура (culture.html)

```text
html:5>(header>nav>ul>li*6>a)+(main>section.culture-section>h1+(article.culture-article>h2+(p>mark)+details>summary+p)+(article.culture-article>h2+p+ul>li*3))+footer>p
```

### Обратная связь (contact.html)

```text
html:5>(header>nav>ul>li*6>a)+(main>section.contact-section>h1+p+form.feedback-form>fieldset>legend+(div.form-group>label+input:text)+(div.form-group>label+input:email)+(div.form-group>label+textarea)+button:submit.submit-btn)+footer>p
```

## Автор

Кириллов Данил, ИВТ-3
