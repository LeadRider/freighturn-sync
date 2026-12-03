# freighturn-sync

Служебный репозиторий: сообщает приложению [turn-proxy-android](https://github.com/LeadRider/turn-proxy-android),
что в ядре [free-turn-proxy](https://github.com/LeadRider/free-turn-proxy) появился новый коммит в `master`.
Раз в 15 минут сравнивает `master` с `state/core-master.txt` и при изменении шлёт `repository_dispatch`.
