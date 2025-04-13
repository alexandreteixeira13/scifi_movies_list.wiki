# Descrição

![image](https://github.com/user-attachments/assets/d5e4ea29-7ef5-41de-b5aa-abd61a7c9ede)

Primeiro é realizado o import dos pacotes que serão utilizados no código e em seguida a criação da função main que irá inicializar o aplicativo e após é iniciada a classe MainApp como statefulWidget que cria um estado dentro da mesma


***
![image](https://github.com/user-attachments/assets/6534750f-adca-46d7-93b3-78e82bd04296)

Logo após é criada a classe MainAPP que herda os estados da classe MainApp, então se procede a criar uma lista com base no modelo da Classe Movie, em seguida é criado uma variavel INT para mostrar o número total de filmes no catalogo do aplicativo.
Após isso é criada uma função ReadJson() assincrona que ira ler e mapear o arquivo JSON e irá "setar" a lista movie com os dados mapeados do arquivo JSON

![image](https://github.com/user-attachments/assets/a2fa7ad2-4e1c-4029-ba7e-f63c73240d91)

logo então é iniciado o estado e logo atualizado o estado da função readJson() que foi criada logo acima

![image](https://github.com/user-attachments/assets/204b54bd-44e3-4146-9a00-225e36c079a7)


aqui temos de fato a construção do aplicativo, temos a função build que retorna o material app, dentro dele temos um scaffold para organizar o layout da tela. no body temos um widget Center para manter o conteúdo centralizado na tela, dentro do center temos um padding com um espaçamento de 40 para todos os lados e co um listView.Builder.

O ListView.Builder é responsavel por construir os cards dos filmes com base na variavel total que foi criada no começo.

Para cada item dessa lista ele constroi um container com um card dentro, dentro desse card temos um padding para dar um espaçamento das informações para a borda do card e uma coluna para organizar as informações uma abaixo da outra. Dentro dessa coluna temos as informações dos filmes, como um Widget Image.network que pega o caminho do poster no atributo de mesmo nome, e o mesmo se segue para as outras informações como title, description, genre e director