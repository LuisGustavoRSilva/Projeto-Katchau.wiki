* **4. Diagrama de Componentes**

* +-------------------+
* |     Services      |
* +-------------------+
* +------+------------+
* |   Repositories    |
* +------+------------+
* |    Classes.ts   |
* +------+------------+
* |    Database   |
* +-------------------+

*** Serviços : Camada de lógica de negócios, responsável por orquestrar as operações.**
*** Repositórios : Camada de persistência, responsável por interagir com o banco de dados.**
*** Aulas : Definição das entidades do domínio do negócio.**
*** Database : Configuração e conexão com o banco de dados.**