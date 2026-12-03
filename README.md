# freighturn-sync

Служебный репозиторий: сообщает приложению [vk-turn-proxy](https://github.com/LeadRider/vk-turn-proxy),
что в ядре [free-turn-proxy](https://github.com/LeadRider/free-turn-proxy) появился новый коммит в `master`.
Раз в 15 минут сравнивает `master` с `state/core-master.txt` и при изменении шлёт `repository_dispatch`.
