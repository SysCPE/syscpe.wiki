# Introdução

Esse documento explicita o modelo de negócios do Cursinho Popular EACH USP (CPE), que tem como objetivo a preparação de pessoas em situação de vulnerabilidade econômica para exames vestibulares.

Links Importantes:

- [Tabela de permissões de acesso aos dados](https://docs.google.com/spreadsheets/d/1C8wPzsIXiat-98EVXdzeY3GvNiiZg3T_/edit?usp=sharing&ouid=114146282824262600717&rtpof=true&sd=true)

# Organização

Essa seção comenta brevemente a organização geral do cursinho do syscpe e apresenta os dados que cada membro deve possuir. 

``É importante que cada membro possua um nrCPE para que mesmo que mude de bloco por alguma razão, possa ser lembrado por esse identificador.``

# Escopo principal

## 1. **Bloco Administrativo**
<details>
<summary></summary>

  Formado por departamentos, compostos por voluntários, 
  sendo que cada voluntário pode estar somente em um departamento. Porém, podem estar em vários GTs (grupos de trabalhos),
  que são grupos auto-regulados para realizar uma tarefa específica.

  ### Dados dos membros

* Email
* Nome
* Nome social
* Pronome
* RG
* CPF
* Gênero
* Data de nascimento
* Número de telefone
* Curso da EACH
* Qual semestre
* Período

</details>

## Gerenciamento de administrativo e departamentos
<details>
<summary></summary>


### Registro de Pessoa do Administrativo

- Dados
  - Mesmos dados do processo seletivo
  - Posição e departamento atual (e anteriores)
  - Login
- Funções
  - Cadastrar/Alterar/Realizar desligamento(exclusão soft) dos dados de algum membro do administrativo
  - Cadastrar um novo usuário do SysCPE vinculado a um membro que tem seus dados cadastrados
  - Atribuir licença administrativa (afastamento temporário) (somente GP pode executar)
  - ~~Gerar certificado (um arquivo detalhando todo o histórico/fluxo do membro pelo CPE desde sua entrada até sua saída) (somente JF pode executar)~~

### Registro de Departamento

- Dados
  - Nome do Departamento
  - Diretoria atual (1 ou 2 pessoas) e histórico de Diretoria Anterior
  - Membros atuais e histórico de membros anteriores
  - Data de Criação
- Funções
  - Criar/Alterar/Excluir(exclusão soft)
  - Alocar/Desalocar membros (somente GP pode executar)
- Informações importantes
  - Um departamento pode ter inúmeros membros
  - Um membro administrativo só pode estar em um departamento por vez
  - Um departamento por ter uma diretoria individual ou então uma diretoria conjunta (co-diretoria)

### Registro de GT (Grupo de Trabalho)

- Dados
  - Nome do GT
  - Descrição do GT
  - Membros atuais e histórico de membros anteriores
  - Data de criação e encerramento
- Funções
  - Criar/Alterar/Encerrar GT (Quando encerrar, manter histórico)
  - Alocar/Desalocar membros
- Informações importantes
  - Um GT pode ter inúmeros membros
  - Um membro pode estar em diversos GTs simultaneamente
  - Um GT não possui estrutura de diretoria

</details>

## Dúvidas


- Um membro do administrativo tem mais de uma especialização?
  - R = Sim
- Só membros administrativo da EACH podem estar no CPE? 
  - R = Sim 
- O que acontece com as pessoas quando deleta um departamento? 
  - R = Exclusão normal quando não tem ninguém no grupo
- Quando um membro é desalocada de um departamento, a pessoa vai para outro departamento ou ela sai do CPE?
  - R = Ou ela sai do CPE (vai para histórico) ou ela sai e já entra em outro. Ou seja, vamos ter uma operação de tranferência e outra de desligamento.
- Quem pode realizar as operações que não estão especificadas?
  - R = A definir
- Tem uma operação explicita para criar conta no syscpe, depois de ter os dados cadastrados na base de dados
  - R = Ter duas operações, uma para colocar no banco e outra para criar conta depois
- Quais campos usar para buscar pessoas?
  - R = A definir
- Quando cria departamento, é necessário colocar diretoria e membros na mesma operação? 
  - R = Cria departamento sem membro, mas pode já colocar as pessoas nele (transferir de outro)
- Quando aloca em um departamento, a pessoa automaticamente é desalocada do anterior o vai ter um departamento "sem departamento"?
  - R = NÃO tem um departamento "sem departamento " 
- Quando uma pessoa sai de um grupo de trabalho antes, ela vai para o histórico quando finalizar? 
  - R = Sim, vai manter
- Como funcionar o histórico?
  - R = Vai guardar quando sai de um GT e vai para outro GT; guarda saída, entrada e transferência do departamento
- Consulta por pessoas mostra membros desligados?
  - R = Sim
- Reentrada de membros do sistema
  - R = Criar tela de reentrada de usuários desligados em um departamento
 
### Confirmar

- Tabela de permissões OK
- Questão dos alunos e professores no banco OK

### Features Implícitas

- Visualização de quais históricos
  - Tela de consulta de históricos e opção de baixar os dados e ter histórico na tela de perfil do usuário 
- Cadastro de pessoas com interface que seria um formulário ou em massa, entrando com um csv
  - Ter só opção de cadastro em massa


----

# Escopo secundário

## 2. **Bloco Docente**
<details>
<summary></summary>

  Professores e plantonistas voluntários, que devem participar em pelo menos uma aula ou plantão, respectivamente.
  
  As disciplinas oferecidas podem ser específicas de uma turma, ou de todas.

  ### Dados dos membros

* Email
* Nome
* Nome social
* RG
* CPF
* Gênero
* Data de nascimento

</details>

## 3. **Bloco Discente**
<details>
<summary></summary>
  
  Alunos selecionados por uma prova e análise socioeconômica. O aluno deve ter uma certa presença mensal para contiuar matriculado.
  Alunos são matriculados em somente uma turma, mas podem pedir transferência.

  ### Dados dos membros

* Email
* Nome
* Nome social
* RG
* CPF
* Gênero
* Data de nascimento
* Modalidade de cota de inscrição (Ampla concorrência, PPI, TRANS)
* Autodeclaração (cor/etnia)
* Número de telefone
* Endereço
* Grau de escolaridade
* Onde concluiu o ensino médio (escola particular/escola pública/ETEC)
* Renda total familiar

</details>

# Requisitos funcionais

## Gerenciamento de turmas e discentes
<details>
<summary></summary>

### Registro de Aluno

- Dados
  - Mesmos dados do processo seletivo
  - Turma que ele está (ou esteve anteriormente) matriculado
  - Data de entrada no CPE
  - Data de entrada na turma atual
  - Data de saída da turma anterior (caso houver)
  - Motivo de saída da turma anterior
  - Aprovações em vestibulares se houver (curso/modalidade/instituição)

- Funções
  - Cadastrar/Alterar/Excluir(exclusão soft)
  - Transferir aluno de turma
  - Um método/funcionalidade de marcar presença no dia letivo da turma e apurar a evasão/faltas do alunos no fim do mês

- Informações importantes
  - Um aluno só deve estar em uma turma simultaneamente
  - Um aluno pode ser “aluno” quantas vezes quiser/for matriculado, desde que em anos diferentes

### Registro de Turma
- Dados
  - Período
  - Horário
  - Modalidade (Extensiva/Intensiva/Revisão)
  - Semestre/Ano

- Funções
  - Cadastrar/Alterar/Desabilitar
  - Relatório da frequência da turma

- Informações importantes
  - Uma turma deve ter máximo 65 alunos

</details>

## Gerenciamento de docentes e disciplinas

``O Gerenciamento abaixo deve ser realizado apenas pelos departamentos de Gestão de Pessoas e Pedagógico``

<details>
<summary></summary>


### Registro de Disciplina

- Dados
  - Nome da Disciplina
  - Área do Conhecimento
  - Modalidade (Aula/Plantão)
  - Turmas para qual a disciplina é lecionada

- Funções
  - Cadastrar/Alterar/Desabilitar
  - Alocar disciplina em uma turma

### Registro de Docente/Plantonista

- Dados
  - Mesmos dados do processo seletivo
  - Disciplina(s) que ele está lecionando
  - Curso e nível de formação
  - Data de entrada no CPE
  - Data de saída do CPE
- Funções
  - Cadastrar/Alterar/Excluir(exclusão soft)
  - Alocar/Desalocar docente em disciplina (data de início e data de fim)
- Informações importantes
  - Um professor pode lecionar diversas disciplinas
</details>
