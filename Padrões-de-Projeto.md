<h1>1. Introdução</h1>
<p align="justify">Neste documento se encontra a apresentação do padrão de arquitetura e dos padrões de projeto que serão utilizadas na implementação do sistema.</p>

<h1>2. Padrão de Arquitetura</h1>
<h2>2.1 Introdução</h2> 
<p align="justify">Um padrão de arquitetura é uma solução geral e reutilizável para um problema que ocorre com frequência em arquitetura de software dentro de um determinado contexto. Padrões de arquitetura são similares aos padrões de projeto de software, mas possuem um escopo mais amplo.</p> 

<h2>2.2 Padrão de Arquitetura usado no projeto</h2>
<h3>MVP (Model-View-Presenter)</h3>
<p align="justify">O padrão de arquitetura escolhido para o projeto foi o MVP (Model-View-Presenter). Esse padrão divide o código entre as camadas Model, View e Presenter.</p>

<p align="justify"> View é a camada responsável por manipular os eventos da interface do usuário e gerenciar os elementos que serão mostrados para o mesmo.</p>

<p align="justify"> O Model é responsável por manipular os dados que são persistidos pela aplicação, o que inclui fazer as validações necessárias antes que esses dados possam ser armazenados no banco de dados do aplicativo.

<p align="justify"> Finalmente, o Presenter exerce o papel de mediador entre a Model e a View. Ele recebe da View as informações passadas pelo usuário e as envia para a Model a fim de manipular os dados antes que possam ser atualizados no banco de dados, ou ainda requisitar os dados do banco e os enviar para a View, para que esses dados possam ser visualizados pelo usuário.

Apesar de seguirmos o padrão MVP em todo projeto, em alguns casos pontuais pode ser tolerada uma pequena variação que não afete drasticamente o projeto de acordo com as regras de negócio de modo a adaptar o modelo puro do MVP.</p>

<h3>Visão geral</h3>

***

![](https://github.com/DanilloMLS/Belapp/blob/master/visao.png)

<h1>3. Padrões de Projeto</h1>
<h2>3.1 Introdução</h2>
<p align="justify">Padrões de Projeto são soluções gerais sobre como lidar problemas que acontecem recorrentemente em um determinado contexto no projeto de software. Um padrão de projeto é um template (descrição ou modelo) de como resolver um problema recorrente e que pode ser usado em muitas situações diferentes, ou seja, os padrões de projeto nada mais são as melhores práticas (formalizadas, testadas e validadas) para resolver problemas comuns no desenvolvimento de aplicações e sistemas. Os Padrões de Projeto (Design Patterns), não são somente aplicados em desenvolvimento de software; design patterns podem ser encontrados em diversas áreas, da engenharia até da arquitetura. Em 1970, o arquiteto Christopher Alexander introduziu pela primeira vez a ideia de desenvolver um conjunto de modelos para discussões sobre design. Ele escreveu:

> Cada pattern descreve um problema que ocorre várias vezes ao nosso redor e com isso, descrevem a solução para o problema de uma maneira que você pode usar essa solução diversas vezes sem ter que fazer a mesma coisa duas ou mais vezes.</p>

## ⚠️ATENÇÃO!!!
<p align="justify">Design patterns não são a bala de prata (solução de todos os problemas). Você deve ter o entendimento geral do seu problema, generalizá-lo e então aplicar o pattern apropriado para a solução desse problema. Porém, nem todos os problemas requerem um design pattern. É verdade que o design pattern pode ajudar a tornar problemas complexos em problemas simples, porém eles também podem tornar problemas simples em problemas complexos.</p>

<h2>3.1 Tipos de Padrões de Projeto Usados no BelApp</h2>

<h3>Singleton</h3>
<p align="justify">É um padrão que tem como objetivo garantir que uma classe só tenha uma única instância, e prover um ponto de acesso global a ela.</p>

```java
public class FirebaseUtils {

    private static FirebaseDatabase mFirebaseDatabase;
    private static DatabaseReference mDatabaseReference;
    private static FirebaseAuth mFirebaseAuth;

    private FirebaseUtils(){}

    public static FirebaseDatabase getmFirebaseDatabase() {
        if (mFirebaseDatabase == null) {
            mFirebaseDatabase = FirebaseDatabase.getInstance();
            mFirebaseDatabase.setPersistenceEnabled(true);
        }
        return mFirebaseDatabase;
    }
```
<h3>Facade</h3>
<p align="justify">O Padrão Facade é um padrão de design de software usado comumente com programação orientada a objetos. Este nome é uma analogia para uma fachada arquitetural. Um Facade é um objeto que provê uma interface simplificada para um corpo de código maior, como por exemplo, uma API. O Padrão Facade é do tipo estrutural, sendo usado quando um sistema é muito complexo ou difícil de entender, já que possui um grande número de classes independentes ou mesmo trechos de código fonte indisponíveis.
Este padrão esconde as complexidades de um sistema maior e provê uma interface simplificada ao cliente. Além disso, a Facade promove um desacoplamento do sistema, favorecendo a separação de responsabilidades: um sistema bem projetado tem que ser um sistema desacoplado, com suas partes independentes uma das outras. Um sistema com fraco acoplamento possui uma série de benefícios que são bons para todo mundo (o programador, o analista, o arquiteto, o testador, o cliente, o empresário etc.). O Princípio da Responsabilidade Única deve ser mantra de todo analista. Por exemplo, se cada módulo do sistema possui uma fachada para acesso ao seu mundo interno, cada módulo pode ser mantido/distribuído/testado sem a necessidade de carregar-se consigo um mundo de dependências. Portanto, é aconselhável uma única classe facade para cada subsistema do projeto. Um exemplo do padrão Facade é o padrão DAO (Data Access Object) para persistência de dados, o qual foi utilizado no BelApp.</p>

<h3>DAO (Data Access Object)</h3>
<p align="justify">Padrão para persistência de dados que permite separar regras de negócio  das regras de acesso a banco de dados. O objeto DAO tem como responsabilidade única (princípio da responsabilidade única) prover uma interface para acessar os dados (ler e gravar) no banco de dados, dessa forma abstraindo o processo de manipulação do banco de dados da camada de negócios, pois o DAO evita que o código de persistência se espalhe pela aplicação inteira, tornando a manutenção e evolução menos onerosa.</p>

##> ⚠️Observação
<p align="justify"> Entretanto, no desenvolvimento do BelApp ao invés de termos uma unica classe DAO responsável por fazer a separação da Persistência da Regra de Negócios, temos uma classe DAO para cada Objeto. Logo, levantamos uma observação para melhoramentos futuros desse aplicativo de que seria conveniente a criação de uma Facade (Facade DAO) única para controlar o acesso as demais classes DAOs.

```java
public class AgendamentoDAO {

    public static DatabaseReference getDatabaseReference(){
        return FirebaseDatabase.getInstance().getReference("agendamentos");
    }

    public void save(Agendamento agendamento){
        if(agendamento == null){
            return;
        }

        DatabaseReference mDatabase = getDatabaseReference();
        agendamento.setmId(mDatabase.push().getKey());
        mDatabase.child(agendamento.getmId()).setValue(agendamento);
    }

    public void remove(Agendamento agendamento, DatabaseReference.CompletionListener completionListener) {
        DatabaseReference mDatabase = getDatabaseReference();
        mDatabase.child(agendamento.getmId()).removeValue(completionListener);
    }

    public void update(Agendamento agendamento){
        DatabaseReference databaseReference = getDatabaseReference();
        databaseReference.child(agendamento.getmId()).setValue(agendamento);
    }
}
```


<h3>Adapter</h3>
<p align="justify">Padrão de design que tem o objetivo de converter a interface de uma classe em outra interface esperada pelos clientes. Adapter permite a comunicação entre classes que não poderiam trabalhar juntas devido a incompatibilidade de suas interfaces.</p>

```java
public class EstabelecimentoAdapter extends BaseAdapter {

    private final ArrayList<Estabelecimento> estabelecimentos;
    private Activity act;

    public  EstabelecimentoAdapter(ArrayList<Estabelecimento> estabelecimentos, Activity act) {
        this.estabelecimentos = estabelecimentos;
        this.act = act;
    }

    @Override
    public int getCount() {
        return this.estabelecimentos.size() ;
    }

    @Override
    public Object getItem(int position) {
        return this.estabelecimentos.get(position);
    }

    @Override
    public long getItemId(int position) {
        return position;
    }

    @Override
    public View getView(int position, View convertView, ViewGroup parent) {
        View view = act.getLayoutInflater().inflate(R.layout.item_salao, parent, false);


        Estabelecimento novo = estabelecimentos.get(position);

        TextView nome = (TextView)view.findViewById(R.id.tvNomeSalao);
        TextView descricao = (TextView)view.findViewById(R.id.tvEnderecoSalao);

        ImageView imagem = (ImageView)view.findViewById(R.id.ivFotoSalao);

        nome.setText(novo.getmNome());
        descricao.setText(novo.getmDescricao());
        //imagem.setImageResource(R.drawable.java);

        if(novo.getImg() != null){
            new ImageDownloaderTask(imagem).execute(novo.getImg());
        }

        return view;
    }
}
```