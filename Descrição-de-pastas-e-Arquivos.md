![](https://github.com/LuisGustavoRSilva/Projeto-Katchau/blob/main/Katchau%20vr%204/img/logo.png?raw=true)
* ** 3 Descrição das Pastas e Arquivos**
* 3.1 Massasrc
* 3.1.1 Massaclasses
* Esta pasta contém as classes principais que representam os objetos do domínio do negócio.

* Cliente.ts: Representa um cliente do sistema, possivelmente com informações como nome, endereço e histórico de compras.
* Endereco.ts: Defina uma classe de endereço, utilizada para armazenar informações de localização.
* Estoque.ts: Gerenciamento do estoque de produtos, incluindo detalhes disponíveis e status.
* Funcionario.ts: Representa um funcionário, com informações como nome, carga e horários de trabalho.
* ItensVendidos.ts: Armazena itens individuais de uma venda, com detalhes como quantidade e preço unitário.
* Pagamento.ts: Defina as formas de pagamento suportadas pelo sistema.
* Pessoa.ts: Classe base para representar entidades humanas (clientes e funcionários).
* Produto.ts: Defina um produto disponível para venda, com informações como nome, descrição, preço e categoria.
* Usuario.ts: Representa um usuário do sistema, com credenciais de login e permissões.
* Venda.ts: Gerencia as vendas realizadas, incluindo dados, valor total e itens vendidos.

* ** 3.1.2 Massasdatabase**
Essa pasta contém configurações e informações relacionadas ao banco de dados.

Config.ts: Defina as configurações do banco de dados, como URL, usuário e senha.
3.1.3 Massasinterfaces
Definir interfaces para padronizar a comunicação entre componentes.

Commands.ts: Interface genérica para comandos enviados ao sistema.
CommandsFuncionario.ts: Define comandos específicos relacionados aos funcionários.
CommandsPessoa.ts: Define comandos relacionados a pessoas (clientes ou funcionários).
CommandsUsuario.ts: Define comandos específicos para usuários do sistema.
commandsVendas.ts: Define comandos relacionados às vendas.
3.1.4 Massarepositories
Implementa os repositórios responsáveis pela persistência de dados.

* ClienteRepository.ts: Gerenciar operações de CRUD para clientes.
* EstoqueRepository.ts: Gerência de operações de CRUD para estoque.
* FuncionarioRepository.ts: Gerenciar operações de CRUD para funcionários.
* ItensVendaRepository.ts: Gerenciar operações de CRUD para itens de vendas.
* PagamentoRepository.ts: Gerenciar operações de CRUD para formas de pagamento.
* ProdutoRepository.ts: Gerência de operações de CRUD para produtos.
* UsuarioRepository.ts: Gerenciar operações de CRUD para usuários.
* VendaRepository.ts: Gerência de operações de CRUD para vendas.

**3.2 Massasservices**
* Esta pasta contém os serviços que encapsulam a lógica de negócios do sistema.

* ClienteService.ts: fornece funcionalidades relacionadas à gestão de clientes, como cadastro, atualização e exclusão.
* EstoqueService.ts: Gerenciar transações de estoque, como adicionar, remover e verificar disponibilidade de produtos.
* FuncionarioService.ts: Fornece funcionalidades para gerenciamento de funcionários, como registro de entrada/saída e alteração de cargas.
* ItemsVendaService.ts: Gerencia os itens vendidos, incluindo cálculo de preços e atualização de estoque.
* PagamentoService.ts: Implementa lógica para pagamentos, validando formas de pagamento e valores.
* ProdutoService.ts: Fornece funcionalidades para gerenciamento de produtos, como cadastro, atualização de preços e categorias.
* UsuarioService.ts: Gerência de autenticação e autorização de usuários, incluindo login e controle de permissões.
* VendaService.ts: Implemente uma lógica para registrar vendas, calcular totais e emitir recibos.
* app.ts: Ponto de entrada da aplicação, onde são configurados os serviços e iniciados as operações principais.