# Clean architecture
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