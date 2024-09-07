# Документация по вызовам методов меню из консоли
## Создать сайт
Вызов со всеми параметрами
```
/root/vm_menu/bash_scripts/actions/create_site.sh --domain example.com --mode full --db_name test --db_user user --db_password 12345 --path_site_from_links /var/www/html/bx-site --is_ssl N --is_ssl_www N --ssl_email admin@example.com --is_redirect_to_https Y
```
Вызов с минимальным набором параметров
```
/root/vm_menu/bash_scripts/actions/create_site.sh --domain example.com --mode full --db_name test --db_user user --db_password 12345 --path_site_from_links /var/www/html/bx-site
```
Описание параметров
| Параметр | Описание | Обязательность | По умолчанию | Пример |
|----------|----------|:--------------:|:------------:|--------|
| domain | Домен сайта | Да | - | example.com |
| mode | Режим создания сайта (full - полноценный сайт, link - сайт на симлинках)| Да (только full или link) | - | full или link |
| db_name | Название базы данных | Да (если mode full) | - | db_test |
| db_user | Пользователь базы данных | Да (если mode full) | - | user_test |
| db_password | Пароль базы данных | Да (если mode full) | - | 12345 |
| path_site_from_links | Полный путь к сайту (для создание символических ссылок на bitrix, upload, images, local) | Да (если mode link) | - | /var/www/html/bx-site |
| is_ssl | Выпуск SSL Let`s Encrypt сертификата | Нет | N | Y или N |
| is_ssl_www | Выпускать SSL сертификат для WWW | Нет | N | Y или N |
| ssl_email | Email для Let`s Encrypt сертификата | Нет | admin@domain - где domain домен сайта (admin@example.com) | admin@example.com |
| is_redirect_to_https | Редирект с http на https | Нет | N | Y или N |