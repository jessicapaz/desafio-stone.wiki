# Setup

**Pré-requisitos:**
* [Docker](https://docs.docker.com/)
* [Git](https://git-scm.com/)

**Clonar o projeto:**

`$ git clone https://github.com/jessicapaz/desafio-stone.git`

**Inicializar o servidor para desenvolvimento local:**

`$ cd desafio-stone`

`$ sudo docker-compose up`

**Rodar os testes:**

`$ sudo docker-compose run --rm web go test ./...`
