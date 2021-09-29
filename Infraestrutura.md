Ideia: deixar a aplicação mais portátil possível para que possa ser inserida em diferentes infraestruturas.
- Container p/ rodar o back-end
- ORM p/ comunicar com o banco de dados

# Stack:
- Front-end:
  - React/TS
- Back-end:
  - Node/TS
  - Framework Koa
  - ORM Sequelize
  - BD PostgreSQL
  - Docker & docker-compose

# Heroku:
- Suporta todas as principais linguagens (Node, Python, Java, Go, etc.)
- Dyno gratuito com 550 (1000, caso a conta seja ativada com cartão de crédito) horas mensais
- App dorme depois de 30 minutos de inatividade (implica em um delay na hora do primeiro acesso, mas não deve ser crítico)
- Integração com o GitHub p/ deploy automático ou manual
- Possibilidade de dar [deploy a partir de uma imagem Docker](https://devcenter.heroku.com/categories/deploying-with-docker)
- Oferece um [banco de dados Postgres](https://www.heroku.com/postgres) (Plano gratuito tem limite de 1GB de armazenamento e 10.000 linhas de dados!)

# Firebase
- Funções as a service (p/ contas com cartão de crédito)
- Banco NoSQL integrado (firestore)
- Autenticação imbutida (p/ chamar as funções e p/ conectar ao banco)
- Menos portátil do que um container/banco SQL com ORM
- 1 GiB de armazenamento no Firestore

# Vercel/Next.js
- Acoplamento próximo do front/back-end (pode ser uma vantagem no nosso caso)
- Hospedagem gratuita(?) pela Vercel (talvez não para uma organização do GitHub)
- Usa funções como serviço "por baixo dos panos"

# Aplicação estática armazenada no Hostgator/Next
- Compilar a aplicação Next.js estaticamente e servimos pelo Hostgator
- Back-end do Next seria rodado em algum container com Node
- Banco de dados MySQL do Hostgator
- Dá pra usar alguma ORM de Node como a Sequelize