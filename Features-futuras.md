# Feature Futuras
- Autenticação no back-end/criação de contas: temos um middleware de autenticação com JWT configurado para ser usado com o Auth0 (no diretório `src/api/middlewares.ts`), porém não criamos o fluxo necessário para criação de novas contas, verificação de e-mails, etc. Seria necessário estudar a [SDK do Auth0](https://github.com/auth0/node-auth0) para ver como permitir que novas contas sejam criadas. Caso não queiram usar o Auth0 (por ser um serviço pago e ter uma documentação obtusa), a autenticação pode ser feita "manualmente" salvando as credenciais no banco de dados.
Sugerimos que, em ambas as formas, seja criado um Middleware que autentica a requisição e preenche o corpo com dados para identificar o usuário. Feito isso, basta colocar esse middleware em todas as rotas que devem ser protegidas por autenticação (em `src/api/**/index.ts`).

- Autorização: uma vez autenticado o usuário, é necessário verificar se ele tem permissões para realizar a operação requisitada. Uma forma de fazer isso seria ter uma tabela no BD com todos os tipos de permissões que se deseja dar (por exemplo, "Listar membros do administrativo", "editar departamentos", etc.); e ter uma tabela N..N associando MembrosAdministrativo/Departamentos/GTs a essas permissões. Com isso, poderia ser criado um middleware que recebe o nome de uma permissão e rejeita a requisição caso o usuário autenticado não a possua. Mais concretamente, seria algo como:
```ts
// Permissions seria um Enum cujo valor seria a string ou ID da permissão no BD
DepartmentRouter.post('/update-department', bodyParser(), authenticate(), checkPermission(Permissions.UpdateDepartment), updateDepartment);
```

- Histórico dos membros do Administrativo: