# Home - Documentação do Projeto MotoRental

## Visão Geral
O projeto MotoRental é uma plataforma robusta de aluguel de motos, com um sistema de gestão para administradores e um portal para entregadores se cadastrarem e gerirem suas locações. Utiliza tecnologias modernas e padrões de projeto para garantir a escalabilidade, manutenibilidade e segurança dos dados.

## Tecnologias Utilizadas

### Back-End
- **.NET Core**: Plataforma de desenvolvimento versátil para a construção de aplicações web e APIs.
- **ASP.NET Core**: Framework para construção de aplicações web baseadas em .NET.

### Autenticação e Segurança
- **JWT (JSON Web Tokens)**: Utilizado para autenticação e transmissão segura de informações entre partes como um objeto JSON.
- **BCrypt.Net-Next**: Biblioteca para hash de senhas de forma segura.

### Banco de Dados
- **Npgsql**: Driver do PostgreSQL para .NET, possibilitando a interação com o banco de dados PostgreSQL.
- **Dapper**: ORM leve e de alto desempenho que simplifica o acesso a dados em .NET.
- **FluentMigrator**: Ferramenta para versionamento de banco de dados que permite a definição de migrações em C#.

### Mensageria e Logs
- **RabbitMQ.Client**: Cliente .NET para interação com o servidor de mensagens RabbitMQ.
- **Serilog**: Sistema de logging configurável com suporte a estruturas de dados complexas e várias saídas.

### Validações e Documentação
- **FluentValidation**: Biblioteca para criação de validações complexas de forma fluente e intuitiva.
- **Swashbuckle.AspNetCore**: Implementação do Swagger para APIs ASP.NET Core, gerando documentação interativa da API.

## Arquitetura e Design Patterns

### Arquitetura
- **DDD (Domain-Driven Design)**: Padrão de design que orienta a estrutura e o design do código em torno do modelo de negócios do domínio.
- **Microservices**: A arquitetura suporta a construção de um conjunto de microserviços menores e independentes, permitindo a distribuição e escalabilidade do sistema.

### Design Patterns
- **Repository Pattern**: Abstrai a camada de acesso a dados, proporcionando uma separação mais clara entre a lógica de negócios e o acesso ao banco de dados.
- **Unit of Work**: Mantém uma lista de alterações a serem aplicadas no banco de dados numa única transação, promovendo a consistência.

## Conclusão
Este projeto foi construído com um conjunto de tecnologias atuais e padrões de projeto que garantem a criação de um sistema eficaz e seguro para a gestão de aluguel de motos, priorizando boas práticas e uma arquitetura sólida e escalável.