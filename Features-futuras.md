# Feature Futuras
- Autenticação no back-end/criação de contas: temos um middleware de autenticação com JWT configurado para ser usado com o Auth0 (no diretório `src/api/middlewares.ts`), porém não criamos o fluxo necessário para criação de novas contas, verificação de e-mails, etc. Seria necessário estudar a [SDK do Auth0](https://github.com/auth0/node-auth0) para ver como permitir que novas contas sejam criadas. Caso não queiram usar o Auth0 (por ser um serviço pago e ter uma documentação obtusa), a autenticação pode ser feita "manualmente" salvando as credenciais no banco de dados.
Sugerimos que, em ambas as formas, seja criado um Middleware que autentica a requisição e preenche o corpo com dados para identificar o usuário. Feito isso, basta colocar esse middleware em todas as rotas que devem ser protegidas por autenticação (em `src/api/**/index.ts`).

- Autorização: uma vez autenticado o usuário, é necessário verificar se ele tem permissões para realizar a operação requisitada. Uma forma de fazer isso seria ter uma tabela no BD com todos os tipos de permissões que se deseja dar (por exemplo, "Listar membros do administrativo", "editar departamentos", etc.); e ter uma tabela N..N associando MembrosAdministrativo/Departamentos/GTs a essas permissões. Com isso, poderia ser criado um middleware que recebe o nome de uma permissão e rejeita a requisição caso o usuário autenticado não a possua. Mais concretamente, seria algo como:
```ts
// Permissions seria um Enum cujo valor seria a string ou ID da permissão no BD
DepartmentRouter.post('/update-department', bodyParser(), authenticate(), checkPermission(Permissions.UpdateDepartment), updateDepartment);
```

- Histórico dos membros do Administrativo: o Modelo Relacional que propusemos contém as tabelas que pensamos para armazenar os dados do histórico.
A ideia é criar uma tabela de histórico dos membros do administrativo, que contém um "evento" (por exemplo tranferência, desligamento, promoção à diretoria, etc.). As funções do back-end que geram eventos relevantes deverão criar novas entradas nessa tabela para serem consultadas posteriormente.
  - Talvez seja interessante criar mais de uma tabela (por exemplo, uma para eventos de transferencia de Depto, uma para eventos de desligamento, etc.), para poder estabelecer as relações de chave estrangeira e garantir a consistência caso sejam deletados departamentos/membros do administrativo.

- Bloco de Alunos e Docentes: Nós modelamos o banco de dados de forma que fosse razoavelmente fácil de extendê-lo para outros blocos.
Temos o modelo `Members` (que se refere a um membro do CPE de qualquer bloco) e a `AdminMembers` (que se refere a um membro do administrativo), que é uma especialização de `Member`. Os alunos e professores podem ter suas próprias tabelas de especialização, que seriam criados em `src/database/models`. Além disso, as rotas da api referentes a esses blocos podem estar em `api/members/students/` e `api/members/teachers/`, por exemplo.