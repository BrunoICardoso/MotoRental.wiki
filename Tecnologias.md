# Home - Documentação do Projeto MotoRental

## Visão Geral
O MotoRental é uma plataforma avançada de aluguel de motos, projetada com uma abordagem de arquitetura limpa e funcionalidades que permitem aos administradores gerir com eficiência e aos entregadores gerenciar suas locações.

## Tecnologias Utilizadas

### Plataforma e Frameworks
- **.NET Core**: Plataforma robusta para construção de aplicações web e APIs.
- **ASP.NET Core**: Framework para o desenvolvimento de aplicações web ricas e APIs.

### Autenticação e Segurança
- **JWT (JSON Web Tokens)**: Padrão para autenticação segura e transmissão de informações em formato JSON.
- **BCrypt.Net-Next**: Biblioteca especializada em hashing de senhas.

### Banco de Dados e Acesso a Dados
- **Npgsql**: Driver de alta performance para o acesso ao banco de dados PostgreSQL.
- **Dapper**: Micro-ORM que facilita o acesso e a gestão de banco de dados.
- **FluentMigrator**: Ferramenta de migração de banco de dados que permite o controle de versão via código C#.

### Mensageria e Registro de Eventos
- **RabbitMQ.Client**: Interface de comunicação com o sistema de mensagens RabbitMQ.
- **Serilog**: Framework de logging extensivo com suporte a vários formatos e destinos.

### Validação e Documentação de API
- **FluentValidation**: Framework para a implementação de validações complexas.
- **Swashbuckle.AspNetCore**: Pacote que integra o Swagger para geração de documentação de APIs ASP.NET Core.

### Computação em Nuvem e Serviços
- **Azure Functions**: Serviço de computação sem servidor da Azure, usado para executar trechos de código em resposta a eventos.

## Arquitetura e Design Patterns

### Arquitetura
- **Clean Architecture**: Estrutura de projeto que separa claramente as preocupações em camadas, promovendo a independência entre a lógica de negócios e a interface do usuário ou o armazenamento de dados.

### Design Patterns
- **Repository Pattern**: Proporciona uma camada de abstração sobre o acesso a dados, separando a lógica de negócios da lógica de acesso a dados.
- **Unit of Work**: Agrupa as operações de acesso a dados em transações atômicas, para garantir a consistência dos dados.
