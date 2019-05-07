## O que é Kotlin?
O Kotlin é uma linguagem estaticamente tipada, desenvolvida pela JetBrains, cuja sintaxe é mais expressiva e concisa do que a do Java. Com recursos como expressões lambda, sobrecarga de operadores, templates de strings e muito mais.

Um dos principais focos do Kotlin é a interoperabilidade e o suporte perfeito para projetos mistos de Java + Kotlin, facilitando a adoção, levando a um menor código clichê e mais segurança de tipos. Além disso, o Kotlin possui uma extensa biblioteca padrão que torna as tarefas diárias mais fáceis e suaves, ao mesmo tempo em que mantém o bytecode pequeno. Qualquer biblioteca Java pode ser usada no Kotlin e vice versa.

Sendo uma linguagem de propósito geral, o Kotlin funciona em todos os lugares onde o Java funciona: aplicativos do lado do servidor, aplicativos móveis (Android), aplicativos de desktop.

![](https://d3nmt5vlzunoa1.cloudfront.net/kotlin/files/2016/02/KotlinAdoption.gif)

Kotlin é orientada a objetos e também funcional. Você pode usá-lo em estilos OO e FP, ou misturar elementos dos dois. Com suporte de primeira classe para recursos como funções de ordem superior, tipos de função e lambdas, o Kotlin é uma ótima opção se você está fazendo ou explorando a programação funcional.



## Quais vantagens da linguagem Kotlin em relação a Java?
Kotlin é mais conciso. Estimativas aproximadas indicam um corte de aproximadamente 40% no número de linhas de código. É mais segura, por exemplo, O suporte para tipos não nuláveis torna os aplicativos menos propensos aos NPEs. Outros recursos, incluindo o smart casting, funções de ordem superior, funções de extensão e lambdas com receptores, fornecem a capacidade de escrever códigos expressivos, além de facilitar a criação de DSL.

## Riscos
Kotlin é 100% interoperável com a linguagem de programação Java e a ênfase principal foi colocada em garantir que sua base de código existente possa interagir adequadamente com o Kotlin. Você pode facilmente chamar o código Kotlin a partir do código Java e Java do Kotlin. Isso torna a adoção muito mais fácil e de menor risco. Há também um conversor automatizado de Java para Kotlin embutido nas principais IDEs que simplifica a migração do código existente.


## POC - Prova de conceito
Um estudo inicial mostrou que a conversão de 50% da base código para kotlin reduziu em 25% o número de linhas de código de todo o projeto (6150 em Java contra 4900 em Kotlin).

Além da redução da base de código, várias áreas se tornaram de mais fácil manutenção e compreenção, com destaque as entidades armazenadas em banco de dados. cuja a redução na quantidade de linhas de código se mostrou superior à 50%.