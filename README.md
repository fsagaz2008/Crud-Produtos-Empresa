# CRUD de Produtos — Empresa A

Cadastro de produtos com **Java**, **Swing** e **MySQL**, desenvolvido no curso Técnico em Desenvolvimento de Sistemas do SENAI.

O sistema cadastra, lista, altera e exclui produtos (código, descrição, preço e estoque), pelo Terminal (`MenuProdutos`) ou por uma janela (`TelaProdutos`).

## Tecnologias

- Java (JDK 25) e Visual Studio Code
- MySQL 8 e MySQL Workbench
- MySQL Connector/J 26.10.0 (pasta `lib`)

## Como executar

1. No MySQL Workbench, execute o script `banco_empresa_a.sql`.
2. Copie o arquivo `db.properties.exemplo`, renomeie a cópia para `db.properties` e coloque a senha do seu MySQL.
3. Abra a pasta do projeto no VS Code.
4. Execute `TesteConexao.java` para conferir a conexão e depois `TelaProdutos.java` ou `MenuProdutos.java`.

## Autor

Fernando Sagaz Melo — [github.com/fsagaz2008](https://github.com/fsagaz2008/Crud-Produtos-Empresa)
Data: 02/12/2026
