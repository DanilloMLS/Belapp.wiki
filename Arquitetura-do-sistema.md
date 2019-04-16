# 1. Introdução
Neste documento se encontra a apresentação da arquitetura e práticas recomendadas que serão utilizadas na implementação do sistema bem como restrições seguidas no projeto.

# 2. Arquitetura
O padrão de arquitetura escolhido para o projeto foi o MVP (Model-View-Presenter). Esse padrão divide o código entre as camadas Model, View e Presenter. 

View é a camada responsável por manipular os eventos da interface do usuário e gerenciar os elementos que serão mostrados para o mesmo.

O Model é responsável por manipular os dados que são persistidos pela aplicação, o que inclui fazer as validações necessárias antes que esses dados possam ser armazenados no banco de dados do aplicativo. 

Finalmente, o Presenter exerce o papel de mediador entre a Model e a View. Ele recebe da View as informações passadas pelo usuário e as envia para a Model a fim de manipular os dados antes que possam ser atualizados no banco de dados, ou ainda requisitar os dados do banco e os envia para a View, para que esses dados possam ser visualizados pelo usuário. 

Apesar de seguirmos o padrão MVP em todo projeto em alguns casos pontuais pode ser tolerada uma pequena variação que não afete drasticamente o projeto de acordo com as regras de negócio de modo a adaptar o modelo puro do MVP. 
***
# 2.1 Visão geral
![](https://github.com/DanilloMLS/Belapp/blob/master/visao.png)

# 3. Restrições
Será adotado o padrão MVP que por definição fornece uma divisão de tarefas fundamental para uma melhor organização do código e testes do projeto.
Ainda será adotado o Java como linguagem de programação, o XML como linguagem de marcação, a tecnologia NoSQL do Firebase para a persistência dos dados, o ambiente de desenvolvimento integrado Android Studio e para o repositório de código e versionamento o Github.

# 4 Implementação
Na implementação, cada uma das camadas do padrão escolhido será representada através de pacotes com ajuda da estrutura definida pelo Android Studio. A View(Visualização) deve conter as Activities (classes gerenciadoras de interface com o usuário), Fragments, Dialogs, Widgets e Adapters. De acordo com os padrões de desenvolvimento Android, os arquivos XML devem ficar em uma pasta separada das classes Java e por isso, apesar dos arquivos XML também integrarem a camada View, eles deverão ficar em um pasta separada, fora do pacote View. O pacote Presenter deve conter as classes da camada Presenter, que será responsável por capturar as ações do usuário com a View, além de capturar os dados da Model e devolver para a View através do conceito de interfaces. Já o pacote referente ao Model conterá as classes da camada Model que fará a interação com a base de dados, no caso o NoSQL Firebase, que tem as vantagens de ser flexível e escalonável para armazenar e sincronizar dados.
