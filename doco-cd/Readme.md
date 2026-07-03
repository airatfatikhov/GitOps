# Doco CD 

Это легковесный декларативный инструмент непрерывной доставки GitOps, который автоматически развертывает и обновляет проекты/сервисы Docker Compose и стеки Swarm с помощью опроса и веб-хуков.

Его можно рассматривать как простую альтернативу Docker, подобную Portainer или ArgoCD.

# Структура doco-cd
````
.doco-cd.yml
apps/
├── wordpress/
│   ├── .doco-cd.yml
│   ├── docker-compose.yml
│   └── .env
├── nginx/
│   ├── .doco-cd.yml
│   └── docker-compose.yaml
└── misc/
    └── image.png
````

# Конфигурационный файл

poll-config.yaml - файл в котором происходит обращение к провайдеру, откуда необходимо сканировать данные

* reference - ветка
* target - название т.е .doco-cd.prod.yaml(stage,test)
* 