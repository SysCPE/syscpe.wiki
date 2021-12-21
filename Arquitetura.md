# Arquitetura
Para o desenvolvimento do projeto, utilizamos a Clean Architecture no front-end e no back-end.

## Elementos do domínio (back-end)
Os principais elementos do domínio são as Entities, UseCases e Repositories. Todo o código relativo ao domnínio está no diretório `src/domain/`.
Para entender como o domínio se relaciona com os outros elementos do sistema, veja a página de [fluxo de dados](https://github.com/SysCPE/syscpe/wiki/Documenta%C3%A7%C3%A3o#fluxo-de-dados-backend).

- Entities: representam os dados dos elementos do domínio. Idealmente serão "leves", usando tipos primitivos para referenciar outros elementos
do domínio (por exemplo, um `AdminMember` possui um `departmentName` que é uma `string` e não um `DepartmentEntity`).
É importante poder implementar todas as regras de negócios em cima das Entities (por exemplo, altera-se o departamento de um membro atualizando
seu `departmentName`; ou remover um membro de um GT removendo seu idCPE o vetor `members` do `WorkGroupEntity`) e utilizar os `Repositories`
apenas para persistir esse novo estado.

- Repositories: são classes abstratas, interfaces ou tipos que definem as funções de persistência das entidades do domínio.
As implementações desses repositories não fazem parte do domínio, já que elas lidam com as tecnologias de persistência.

- UseCases: lidam com as regras de negócios envolvidas na funcionalidade. Ela costuma ter referências a um ou mais Repositories "abstratos" que lidarão com a persistência dos dados, chamando-os quando for necessário. Como os UseCases são elementos do domínio, eles devem ser agnósticos à tecnologia de persistência utilizada, restringindo-se a operar apenas com tipos primitivos ou elementos do domínio (Entities); por exemplo, um UseCase nunca deve manipular, receber ou retornar um Model do Sequelize.