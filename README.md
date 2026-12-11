# DummyJSON E-Commerce API — Автоматизация тестирования в Postman

Сквозной E2E-сценарий тестирования REST API учебного интернет-магазина [DummyJSON](https://dummyjson.com) с использованием цепочки переменных окружения, динамической авторизации по JWT-токену и JS-ассертов.

## Стек и навыки
* **Инструменты:** Postman, Collection Runner, Postman Sandbox (JavaScript / Chai Assertions).
* **Практики QA:** E2E-тестирование API, работа с переменными окружения (`Environment`), проверка статус-кодов, валидация структуры JSON-ответов, контроль SLA по времени ответа, негативное тестирование.

## Сценарий коллекции (5 запросов / 12 автотестов)
1. **POST `01. Auth - Login & Get Token`** — авторизация пользователя, проверка статус-кода `200 OK`, SLA `< 1000 ms`, сохранение `accessToken` и `userId` в переменные окружения.
2. **GET `02. Auth - Get Current User`** — запрос защищённого профиля по заголовку `Bearer {{accessToken}}`, сверка `id` и `username` с сохранёнными данными.
3. **GET `03. Products - Search & Save ID`** — поиск товаров по ключевому слову (`?q=phone`), валидация непустого массива и обязательных полей товара, сохранение `productId`.
4. **POST `04. Carts - Add Product to Cart`** — создание корзины с передачей динамических `{{userId}}` и `{{productId}}`, проверка статуса `201 Created` и расчёта итоговой суммы.
5. **POST `05. Auth - Negative Invalid Login`** — негативная проверка авторизации с неверным паролем, контроль кода `400 Bad Request`, сообщения `Invalid credentials` и отсутствия токена.

## Результаты автоматического прогона (Collection Runner)
![Результаты прогона коллекции в Postman](./run-results.png)

## Как запустить локально
1. Скачайте файлы `DummyJSON_API_Collection.json` и `DummyJSON_Env.json` из этого репозитория.
2. Импортируйте оба файла в Postman через кнопку **Import**.
3. Выберите окружение **DummyJSON Env** в правом верхнем углу экрана.
4. Запустите коллекцию через **Collection Runner**.
## Результаты автоматического прогона (Collection Runner)
![Результаты прогона коллекции в Postman](./DummyJSON_run-results.png)

