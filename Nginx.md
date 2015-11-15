Главный Nginx работает следующим образом:

0. Файлы сервиса лежат в `/home/service-name/`
1. `http://service-name.teamN.e.ructf.org/` с помощью обратного прокси отправляет запросы на 127.0.0.1:<service-port>
2. `http://*.teamN.e.ructf.org/static/*` отдаёт файлы из `/home/static/`
Там лежит общая статика, используйте её в своих сервисах, имена файлов можно посмотреть в [[https://github.com/HackerDom/ructfe-2015/tree/master/static]].
Пример использования:
`<link rel="stylesheet" href="/static/inc/bootstrap/css/bootstrap.min.css>`
3. `http://teamN.e.ructf.org/index.html` отдаёт страницу `/home/static/index.html` (она же отдаётся при запросе в корень `http://teamN.e.ructf.org`)
4. `http://teamN.e.ructf.org/service-name` редиректит на `http://service-name.e.ructf.org`
5. `http://service-name.teamN.e.ructf.org/home` редиректит на `http://teamN.e.ructf.org` (поэтому не используйте имя home у себя, до вас такой запрос не дойдёт!)