# Processo de desenvolvimento (backend)
Abaixo será descrito o processo completo de desenvolvimento que utilizamos para criar novas features. Para a maioria das features, não foi necessário pasar por esse processo completo, já que se pode reaproveitar arquivos e diretórios criados em features anteriores (por exemplo, se as Entities e Models envolvidas já existiarem).
1. Desenvolver o domínio `(src/domain/)`:
   1. Criar ou atualizar as entidades `(entities/)` envolvidas na feature
   2. Criar ou atualizar os repositórios `(repositories/)` envolvidos, definindo as assinaturas dos métodos envolvidos na feature
   3. Criar o caso de uso `(usecases/)` que utilizará os repositórios "abstratos"
      - Como as nossas features estão muito relacionadas à persistência dos dados, os usecases costumam ser muito simlpes; a lógica mais relevante costuma ficar nas "implementações" dos repositórios.
      - Provavelmente seria mais interessante colocar as regras de negócios nessa camada, delegando para os repositórios somente as tarefas relacionadas à persistência de dados. Infelizmente a equipe de desenvolvimento percebeu isso tarde demais, resultando em muitas regras de negócios estarem na camada abaixo (por exemplo alocação do departamento, atribuição/remoção a um GT, etc.)
2. Desenvolver a camada de persistência `(src/database/)`:
   1. Criar ou atualizar os modelos `(models/)` envolvidos na feature.
   2. Criar as migrations `(migrations/)` que refletem as alterações feitas em 2.i.
   3. Inicializar os novos Models e estabelecer as associações (relações de chave estrangeira) entre eles `(index.ts)`.
      - Temos um exemplo para cada tipo de associação:
        - 1..1: Relação entre `AdminMember` e `Member`;
        - 1..N: Relação entre `Department` e `AdminMember`;
        - N..N: Relação entre `AdminMember` e `WorkGroup`;
   4. Rodar os testes de integração para verificar que não houve regressão.
   5. Implementar ou alterar os services `(src/services/)` que "implementam" os repositories para fazer o usecase funcionar.
   6. Escrever os testes automatizados para a implementação do service `(src/tests/integration/services/)`
3. Desenvolver a rota da API `(src/api/)`
   1. Criar os diretórios que representarão a rota (por exemplo, se a rota for `members/admin/assign-workgroup`, serão criadas os diretórios `api/members/admin/`).
   2. Criar um arquivo que exporta a função que tratará a rota e implementá-la
   3. Adicionar essa função no Router do `index.ts` da pasta correspondente (convencionou-se de criar um `index.ts` para cada subdiretório, cada um exportando seu Router).
   4. Documentar a rota no README
   5. Escrever testes automatizados para a rota
 
# Clean architecture (deprecated)
Exemplo de desenvolvimento de feature: Inserção de membros por arquivo CSV
1. Desenvolvimento do domínio:
   1. Definir as Entities:
      - MemberEntity: `type` contendo os dados de um membro do CPE
      - AdminMemberEntity: `type` contendo os dados de um membro do administrativo (usamos composição de tipos p/ simular herança: `& MemberEntity`)
   2. Definir assinatura do UseCase:
      - `CreateAdminMembersFromCSVFile(blob)`
   3. Definir os Repositories com as assinaturas necessárias para executar o UseCase:
      - MemberRepository:
        - `readAdminMembersFromCSVFile(blob) -> AdminMemberEntity[]`
        - `saveAdminMember(AdminMemberEntity) -> void`
   4. Programar o UseCase em função dos Repositories
      - O UseCase recebe o(s) Repository (interface) no construtor, e chama suas funções na implementação
   5. Criar testes automatizados para o UseCase, mockando a implementação dos Repositories.
2. Implementação
   1. Criar a rota que recebe o arquivo
      - Instanciar o UseCase e atrelar à rota, passando os parâmetros corretamente
   2. Implementar os Repositories