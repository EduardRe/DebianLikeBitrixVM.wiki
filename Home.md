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