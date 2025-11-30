# Explicação do Código

## Estrutura geral do projeto:

### Áreas:
<p>As áreas nesse projeto vão ser utilizadas para determinar determinadas áreas com um nível de acesso especifico para um usuário, ou seja no caso do projeto estamos utilizando a área para o funcionário com o objetivo de usuários comuns não poderem acessar a área de administrador do sistema</p>

#### Exemplo Visual: 
<img width="453" height="333" alt="image" src="https://github.com/user-attachments/assets/331acb2b-eb90-491a-8f61-67fb6535e344" />

### Filtros de Acesso:
<p>Os filtros vão basicamente trabalhar junto com as áreas para determinar quem pode ou não entrar ao sistema</p>

#### Exemplo Visual: 

<img width="613" height="261" alt="image" src="https://github.com/user-attachments/assets/9347d6a1-2a5d-4a83-8a44-bc3bd156cba3" />
<p>Esses são atributos de filtro de acesso que ao adicionados contem um filtro de login que determinadas sessões podem acessar as classes filhas e seus atributos</p>

<img width="1215" height="722" alt="image" src="https://github.com/user-attachments/assets/6ebb831d-2250-4015-8e9e-d07d43a9ce2b" />
<p>Basicamente é a estrutura de código do atributo adicionado para o filtro de login, basicamente consiste na busca dos dados de login funcionaria por meio do primeiro método GetService e logo após é instanciado os dados do funcionário e se os dados do funcionário for nulo o acesso é negado caso contrario ele é aprovado.</p>

<img width="1014" height="421" alt="image" src="https://github.com/user-attachments/assets/4f68552f-2b90-4e7b-9671-a6cb345c4db0" />
<p> Este funciona para o caso do cliente, para que se o usuário comum deseja acessar determinadas paginas como o formulário de endereço ou de pagamento após o carrinho ele seja obrigado a estar logado caso contrario ele esta com acesso negado.</p>

<img width="895" height="708" alt="image" src="https://github.com/user-attachments/assets/8593bbdb-54b4-44c6-a173-a15b82efdb22" />
<img width="840" height="665" alt="image" src="https://github.com/user-attachments/assets/8329ce84-7a9c-4954-a97e-93f4c8757e38" />
<p>Aqui estão as classes dos filtros que vão ser responsáveis por guardar no navegador as sessões em cookies no navegador do usuário.</p>


<img width="524" height="706" alt="image" src="https://github.com/user-attachments/assets/96959c1b-9b06-403c-a4a3-bd2c984f727f" />
<p>Aqui temos os métodos de sessão que manipulam as sessões http para futuramente utilizarmos em outras partes do código.</p>

------

### Controllers:

<img width="455" height="317" alt="image" src="https://github.com/user-attachments/assets/461feaf3-2f1b-425c-ab6a-cb604789e713" />
<p> Basicamente os controllers vão executar a lógica do programa sendo ele que vai manipular os dados das models e depois para exibir nas views </p>

#### Exemplo Visual:
<img width="905" height="631" alt="image" src="https://github.com/user-attachments/assets/03fc05f4-1eb0-4496-8b49-d48e4c10cc0f" />
<p> aqui temos a aplicação pratica de um controller com as views de login que tem um form que faz o login do cliente por meio do método da interface _loginrepository que foi instanciada no construtor no inicio do controller e com isso temos a verificação de que se o cliente foi encontrado no banco de dados do sistema, caso positivo o usuário entra caso contrario retorna um erro de senha ou email inválidos. caso o usuário seja logado terá um filtro de acesso que vai verificar se ele foi realmente logado para que ele possa acessar o painel cliente aonde terá algumas funcionalidades como o gerenciamento da própria conta e dos próprios pedidos, no qual os dados são redirecionados por meio de viewbags que carregam informações sobre o cliente logado.</p>

------

### Models: 
<img width="450" height="241" alt="image" src="https://github.com/user-attachments/assets/91c4fe4b-daa0-40a6-b70b-cdf3478f4c31" />
<p>As models são basicamente as classes do sistema aonde que ao serem declaradas podem ter restrições de entrada de dados como string lenght ou como tipo de dados requeridos para a entrada de dados, além da definição se são requeridas para a criação da classe caso se a condição de haver algum dado não seja atendida tem um errorMensage que vai subir a tela. </p>

#### Exemplo Visual:
<img width="767" height="517" alt="image" src="https://github.com/user-attachments/assets/9bf3102e-d068-4e92-9e1b-4e0f95797ab6" />

------

### Interfaces

<p>Aqui basicamente vão estar armazenadas os métodos que vão ser utilizados futuramente nos repositórios para a comunicação do banco de dados e o sistema em si.</p>
<img width="327" height="201" alt="image" src="https://github.com/user-attachments/assets/442c8a84-a044-4374-9833-048033d7355f" />

<img width="532" height="328" alt="image" src="https://github.com/user-attachments/assets/133daa90-85a7-4caf-a6b7-f907ac52f7f9" />
<p>Aqui temos uma interface do repositório Cliente repositório aonde ele define o escopo de métodos crud do cliente e seus retornos e parâmetros.</p>


-------

### Repositórios

<img width="432" height="210" alt="image" src="https://github.com/user-attachments/assets/8a2a4897-69bb-4f57-b7b3-fb61ddb4a0f7" />
<p>Os repositórios basicamente vão funcionar como uma integração entre o banco de dados e o sistema, já que eles são responsáveis por todas as instruções crud do sistema como Create (Criar Registros no banco de dados) Read (Ler os Registros) Update (Atualizar os Registros) e Delete (Excluir os registros) </p>

#### Exemplo Visual:
<img width="997" height="734" alt="image" src="https://github.com/user-attachments/assets/8ebe38a3-add3-44fe-81ff-eb1b14e211a5" />
<p> Aqui temos um método que vai pegar todos os registros de Clientes no banco e vai retornar em uma lista já Seguindo o escopo da classe cliente.</p>


------

### Views:
<img width="450" height="324" alt="image" src="https://github.com/user-attachments/assets/18a36203-2866-4a32-a99b-3bbdb1283428" />
<p>Aqui basicamente estarão as paginas do nosso sistema aonde estarão armazenadas códigos html para o esqueleto do sistema e o css para a estilização do sistema, além do js para algumas funcionalidades envolvendo as paginas do sistema, cada pasta pertence a um controller e cada controller tem suas próprias IactionResults aonde são adicionas as views de paginas do nosso sistema. Além disso também temos a pasta shared que basicamente funciona como um escopo básico que contem informações como a implementação de css ou de fontes além de definições básicas de container e de padding iniciais.</p>

#### Exemplo Visual:
<img width="1251" height="612" alt="image" src="https://github.com/user-attachments/assets/c02f9806-1a1d-4d51-8d52-c134cd06f3a6" />

<p>Aqui temos um exemplo da pagina de pedidos do cliente aonde basicamente mostra os dados de uma list com o escopo da model Pedido e com isso verifica se a confirmação o pedido está Concluído ou pendente, além da utilização da view bag da comunicação de dados entre a controller e a view para buscar o nome do cliente registrado em cada pedido.</p>

-------

### Gerenciador de Arquivos

<img width="1013" height="371" alt="image" src="https://github.com/user-attachments/assets/45a02c95-c1d3-4b6d-9003-10f373a2ed7c" />
<p>Este é basicamente um mini sistema de upload de imagens para o cadastro de produtos que utiliza dos dados do form e copia o arquivo para a pasta de imagens local do projeto.</p>

#### Exemplo Visual:

<img width="782" height="379" alt="image" src="https://github.com/user-attachments/assets/10e86f9e-8ba1-4d4c-8cf1-fbd4be086332" />
<p>Aqui temos o controller da pagina de produtos que vai basicamente chamar o método de cadastro da imagem e posteriormente vai cadastrar o produto</p>
<img width="1044" height="106" alt="image" src="https://github.com/user-attachments/assets/68b7d839-5622-47ed-a6ad-149b3c6929ca" />
<p>Aqui temos o input do file que vai abrir uma janela para a seleção da imagem, porem para isso é necessário colocar no form do input o method="post" e o enctype="multipart/form-data" para poder funcionar corretamente o nosso mini sistema de upload de imagens.</p>

------

### wwwroot

<img width="451" height="134" alt="image" src="https://github.com/user-attachments/assets/7ce6d235-0d30-4786-ade9-69f88a420018" />
<p>Aqui vão estar armazenados todos os arquivos de mídia e os arquivos js do sistema aonde vão estar os ícones as imagens dos produtos e algumas funcionalidades visuais nos arquivos .js</p>


#### Exemplo Visual:

<img width="653" height="791" alt="image" src="https://github.com/user-attachments/assets/d57a0d6b-022e-4a3b-be29-221e085e7de4" />
<p> Aqui temos a implementação da nossa api online que pega os dados do formulário de cep somente o numero do cep e retorna os dados do numero como logradouro bairro cidade estado e etc, basicamente pegamos um json do viacep que disponibiliza esses dados gratuitamente no servidor deles e retornamos com os dados do cep passado como parâmetro .</p>