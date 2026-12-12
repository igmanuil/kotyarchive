Архив на GitHub Pages
Инструкция по публикации

1. Регистрация
   
   Зарегистрируйся на github.com.
   Установи GitHub Desktop (desktop.github.com) и войди в свой аккаунт.

2. Создание репозитория

   В GitHub Desktop: File -> New repository.
     Name: kotyarchive (или любое другое, латиницей)
     Local path: папка, где будет лежать сайт, например Documents\GitHub
     Нажми Create repository.
   Скопируй всё содержимое в папку нового репозитория.
   Файл .nojekyll скрытый — включи в Проводнике «Вид -> Показать -> Скрытые элементы», чтобы его не потерять.

3. Публикация репозитория

   В GitHub Desktop слева появятся все файлы. Внизу впиши Summary (например «Архив») -> Commit to main.
   Затем Publish repository, СНИМИ галочку «Keep this code private» (Pages бесплатно работает только с публичными) -> Publish.
   Сайт весит 700 мб

4. Запуск сайта
   На github.com открой репозиторий -> Settings -> Pages.
   Source: Deploy from a branch, Branch: main, папка / (root) -> Save.
   Через 1–3 минуты сайт заработает по адресу:
       https://ЛОГИН.github.io/kotyarchive/
   Админка:
       https://ЛОГИН.github.io/kotyarchive/admin.html

5. Подключение админки
   github.com -> аватар -> Settings -> Developer settings -> Personal access tokens -> Fine-grained tokens -> Generate new token.
     Token name: любое, Expiration: до года.
     Repository access: Only select repositories -> выбери kotyarchive.
     Permissions -> Repository permissions -> Contents: Read and write.
     Generate token -> скопируй токен кнопкой копирования (начинается с github_pat_).]
     Токен обязательно нужно сохранить где-нибудь, потому что посмотреть его на сайте можно только один раз - при создании. Открой админку и вставь токен. Токен хранится только в этом браузере. При работе на чужом компьютере надо нажать «Забыть токен».

Возможные ошибки:
   Изменения не видны на сайте: подожди 1–2 минуты и обнови страницу с Ctrl+F5.
   Админка пишет 401: токен скопирован неверно или истёк — выпусти новый (см. п. 5).
   Админка пишет 404: проверь логин, имя репозитория и ветку наверху страницы; 
   Админка пишет 403: у токена нет права Contents: Read and write.
