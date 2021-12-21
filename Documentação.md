# Fluxo de dados (backend):
<img src="https://cdn.discordapp.com/attachments/887109424601251860/922829932541915136/Fluxo_backend.png">

### Reponsabilidades:
- Middlewares: qualquer pré-processamento ou validação que será feita com a request HTTP,
por exemplo parsear o body da requisição, lidar com upload de arquivos ou autenticar o usuário.

- Função da rota: a função que será executada ao final da cadeia de middlewares que de fato atenderá à rota.
Suas responsabilidades são de tratar o corpo da requisição (extração dos argumentos, verificação se os argumentos obrigatórios
estão presentes, etc.); instanciar e chamar o UseCase com os parâmetros corretos; tratar quaisquer Exceptions que possam ter
ocorrido no UseCase (retornando um código HTTP adequado); e retornar o corpo da Response HTTP. Essas funções estão no diretório `src/api/`.

- UseCase: função do domínio que deve lidar com as regras de negócios envolvidas na funcionalidade. Ela costuma ter referências a
um ou mais Repositories "abstratos" que lidarão com a persistência dos dados, chamando-os quando for necessário. Como os UseCases são
elementos do domínio, eles devem ser agnósticos à tecnologia de persistência utilizada, restringindo-se a operar apenas com tipos
primitivos ou elementos do domínio (Entities); por exemplo, um UseCase nunca deve manipular, receber ou retornar um Model do Sequelize.
Essas funções estão no diretório `src/domain/usecases/`.
  - **OBS:** no projeto, erroneamente implementamos muitas regras de negócios na camada dos Repositories "concretos", fazendo com que
os usecases ficassem extremamente enxutos (muitas vezes só chamando a função do Repository). Seria interessante refatorar os Repositories
"concretos" para que ficassem mais enxutos e os UseCases mais complexos.

- Repositories "concretos": classes (ou types) que devem lidar unicamente com a persistência dos dados. Em geral, isso se resume às operações
CRUD. Esses Repositories podem lidar tanto com elementos do domínio (Entities) como com elementos específicos da tencologia de persistência
(no nosso caso, os Models do Sequelize), mas sua API pública só deve receber e retornar tipos primitivos ou elementos do domínio.
Essas implementações estão no diretório `src/services/`.
  - **OBS:** no projeto, erroneamente implementamos muitas regras de negócios nessa camada (por exemplo, as funções `assignToWorkgroup` e 
`leaveWorkGroup` do `ServiceMembersRepository`), fazendo com que os repositories "concretos" ficassem muito inchados.
Idealmente, eles serão mais enxutos e com o mínimo de regras de negócios possível para facilitar a troca de tecnologia de persistência, caso ocorra.


# Modelo relacional
<img src="https://cdn.discordapp.com/attachments/887109424601251860/910276510101958676/ER.drawio.png">