# Consulta a um banco de dados
Nesta leitura, você revisará essas consultas SQL básicas e aprenderá uma nova palavra-chave que o ajudará a organizar seus resultados. Você também aprenderá sobre o banco de dados Chinook, que este curso usa para consultas em leituras e testes.

## Consulta SQL básica
Há duas palavras-chave essenciais em qualquer consulta SQL: SELECT e FROM. Você usará essas palavras-chave sempre que quiser consultar um banco de dados SQL. O uso delas em conjunto ajuda o SQL a identificar quais dados você precisa de um banco de dados e a tabela da qual você os está retornando.

SELECT employee_id, device_id

FROM employees;

Nas leituras e nos testes, este curso usa um banco de dados de amostra chamado banco de dados Chinook para executar consultas. O banco de dados Chinook inclui dados que podem ser criados em uma empresa de mídia digital. Um analista de segurança empregado por essa empresa pode precisar consultar esses dados. Por exemplo, o banco de dados contém onze tabelas, incluindo uma tabela employees, uma tabela customers e uma tabela invoices. Essas tabelas incluem dados como nomes e endereços.

AS, por exemplo, você pode executar esta consulta para retornar dados da tabela customers do banco de dados Chinook:

12
SELECT customerid, city, country
FROM customers;
Redefinir
SELECT INTO
A palavra-chave SELECT indica quais colunas devem ser retornadas. Por exemplo, você pode retornar a coluna customerid do banco de dados Chinook com

SELECT customerid

Você também pode selecionar várias colunas separando-as com uma vírgula. Por exemplo, se quiser retornar as colunas customerid e city, você deve escrever SELECT customerid, city.

Se quiser retornar todas as colunas em uma tabela, poderá seguir a palavra-chave SELECT com um asterisco (*). A primeira linha da consulta será SELECT *.

Observação: embora as tabelas que você está consultando neste curso sejam relativamente pequenas, o uso do SELECT * pode não ser aconselhável ao trabalhar com bancos de dados e tabelas grandes; nesses casos, a saída final pode ser difícil de entender e pode ser lenta na execução.

FROM
A palavra-chave SELECT sempre vem acompanhada da palavra-chave FROM. FROM indica qual tabela deve ser consultada. Para usar a palavra-chave FROM, você deve escrevê-la após a palavra-chave SELECT, geralmente em uma nova linha, e segui-la com o nome da tabela que está consultando. Se quiser retornar todas as colunas da tabela customers, você pode escrever:

SELECT *

FROM customers;

Quando quiser encerrar a consulta aqui, coloque um ponto e vírgula (;) no final para informar ao SQL que essa é a consulta completa.

Observação: As quebras de linha não são necessárias nas consultas SQL, mas são frequentemente usadas para facilitar a compreensão da consulta. Se preferir, você também pode escrever a consulta anterior em uma linha como

SELECT * FROM customers;

ORDER BY
As tabelas de banco de dados geralmente são muito complicadas, e é aí que outras palavras-chave SQL são úteis. ORDER BY é uma palavra-chave importante para organizar os dados extraídos de uma tabela.

ORDER BY ordena os registros retornados por uma consulta com base em uma coluna ou colunas especificadas. Isso pode ser feito em ordem ascendente ou descendente.

Classificação em ordem crescente
Para usar a palavra-chave ORDER BY, escreva-a no final da consulta e especifique uma coluna para basear a classificação. Neste exemplo, o SQL retornará as colunas customerid, city e country da tabela customers, e os registros serão sequenciados pela coluna city:

123
SELECT customerid, city, country
FROM customers
ORDER BY city;
Redefinir
A palavra-chave ORDER BY classifica os registros com base na coluna especificada após essa palavra-chave. Por padrão, como mostrado neste exemplo, a sequência será em ordem crescente. Isso significa que

se você escolher uma coluna que contenha dados numéricos, ela classificará o resultado do menor para o maior. Por exemplo, se a classificação for feita em customerid, os números de IDS serão classificados do menor para o maior.

se a coluna contiver caracteres alfabéticos, como no exemplo com a colunacity, ela ordenará os registros do início ao fim do alfabeto.

Classificação em ordem decrescente
Você também pode usar o ORDER BY com a palavra-chave DESC para classificar em ordem decrescente. A palavra-chave DESC é a abreviação de "descending" (descendente) e diz ao SQL para classificar os números do maior para o menor ou em ordem alfabética de Z para A. Isso pode ser feito seguindo ORDER BY com a palavra-chave DESC. Por exemplo, você pode executar esta consulta para examinar como os resultados diferem quando DESC é aplicado:

123
SELECT customerid, city, country
FROM customers
ORDER BY city DESC;
Redefinir
Agora, as cidades no final do alfabeto são listadas primeiro.

Classificação com base em várias colunas
Você também pode escolher várias colunas para ordenar. Por exemplo, você pode escolher primeiro a coluna country e depois a city. Em seguida, o SQL classifica a saída por country e, para as linhas com o mesmo country, ele as classifica com base em city. Você pode executar isso para explorar como o SQL exibe isso:

123
SELECT customerid, city, country
FROM customers
ORDER BY country, city;
Redefinir
Principais conclusões
SELECT e FROM são palavras-chave importantes nas consultas SQL. Você usa SELECT para indicar quais colunas devem ser retornadas e FROM para indicar qual tabela deve ser consultada. Você também pode incluir ORDER BY em sua consulta para organizar a saída. Essas habilidades básicas de SQL lhe darão suporte ao passar para consultas mais avançadas. 

