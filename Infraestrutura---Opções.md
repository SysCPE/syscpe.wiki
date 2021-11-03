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

# Opções de hosting:
- Site estático:
  - GitHub pages
  - Hostgator (o cursinho tem o plano P)
- Container:
  - AWS: [EC2](https://aws.amazon.com/free/?all-free-tier.sort-by=item.additionalFields.SortRank&all-free-tier.sort-order=asc&awsf.Free%20Tier%20Types=tier%2312monthsfree%7Ctier%23always-free&awsf.Free%20Tier%20Categories=categories%23databases%7Ccategories%23containers) (750h/mes por um ano)
  - [Heroku](https://www.heroku.com/dynos) (450h/mes, sleep depois de 30 min)
- Banco de dados:
  - AWS: [Amazon RDS](https://aws.amazon.com/free/?all-free-tier.sort-by=item.additionalFields.SortRank&all-free-tier.sort-order=asc&awsf.Free%20Tier%20Types=tier%2312monthsfree%7Ctier%23always-free&awsf.Free%20Tier%20Categories=categories%23databases%7Ccategories%23containers) (750h/mes por um ano)
  - Azure: [Azure DB for PostgreSQL](https://azure.microsoft.com/en-us/free/?v=a&adobe_mc_sdid=SDID%3D2180E4E6823911B5-1B33968DEFA12049%7CMCORGID%3DEA76ADE95776D2EC7F000101%40AdobeOrg%7CTS%3D1632953841&adobe_mc_ref=https%3A%2F%2Fwww.google.com%2F) (750h/mes por um ano)
  - [Heroku](https://www.heroku.com/pricing#data-services) (1GiB ou 10k linhas)
  - Hostgator (MySQL)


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