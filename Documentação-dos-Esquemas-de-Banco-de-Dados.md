Vou descrever um exemplo de documentação em português para os esquemas de banco de dados que você mencionou, com foco em `auth` e `core`. Lembre-se, esta é uma representação genérica, e você deverá ajustar os detalhes de acordo com a lógica e as regras específicas do seu projeto.

---

# Wiki do Banco de Dados

## Esquema `auth`

### Tabelas e Relacionamentos

- **User**
  - Descrição: Armazena as informações dos usuários do sistema.
  - Campos: `IdUser`, `Username`, `PasswordHash`, `Active`.
  - Relacionamentos:
    - `UserRole` - Relaciona-se com a tabela `UserRole` para definir os papéis dos usuários.

- **Role**
  - Descrição: Define os papéis disponíveis no sistema, como 'Admin' e 'Entregador'.
  - Campos: `IdRole`, `Name`.

- **UserRole**
  - Descrição: Associa usuários aos seus respectivos papéis.
  - Campos: `IdUser`, `IdRole`.
  - Relacionamentos:
    - `User` - Cada registro vincula-se a um usuário específico na tabela `User`.
    - `Role` - Cada registro vincula-se a um papel específico na tabela `Role`.

## Esquema `core`

### Tabelas e Relacionamentos

- **Moto**
  - Descrição: Contém informações sobre as motos disponíveis para aluguel.
  - Campos: `IdMoto`, `Year`, `Model`, `LicensePlate`, `Active`.

- **DeliveryPerson**
  - Descrição: Armazena informações sobre os entregadores, incluindo dados de CNH e CNPJ.
  - Campos: `IdDeliveryPerson`, `IdUser`, `Name`, `CNPJ`, `BirthDate`, `CNHNumber`, `IdCNHType`, `CNHImagePath`, `Active`.
  - Relacionamentos:
    - `CNHType` - Relaciona-se com a tabela `CNHType` para definir o tipo da CNH.
    - `User` - Vincula-se a um usuário na tabela `User` do esquema `auth`.

- **CNHType**
  - Descrição: Define os tipos de CNH permitidos para os entregadores.
  - Campos: `IdCNHType`, `Name`.

- **Order**
  - Descrição: Registra os pedidos criados na plataforma.
  - Campos: `IdOrder`, `CreationDate`, `RaceValue`, `IdOrderStatus`, `IdDeliveryPerson`.
  - Relacionamentos:
    - `OrderStatus` - Relaciona-se com a tabela `OrderStatus` para indicar o status do pedido.
    - `DeliveryPerson` - Pode estar vinculado a um entregador na tabela `DeliveryPerson`.

- **OrderStatus**
  - Descrição: Enumera os possíveis estados de um pedido.
  - Campos: `IdOrderStatus`, `Status`.

- **Rental**
  - Descrição: Detalha os aluguéis realizados pelos entregadores.
  - Campos: `IdRental`, `IdDeliveryPerson`, `IdMoto`, `StartDate`, `EndDate`, `ExpectedEndDate`, `DailyCost`, `TotalCost`, `IdRentalPlan`.
  - Relacionamentos:
    - `DeliveryPerson` - Vincula-se a um entregador na tabela `DeliveryPerson`.
    - `Moto` - Associa-se a uma moto específica na tabela `Moto`.
    - `RentalPlan` - Relaciona-se com a tabela `RentalPlan` para detalhar o plano de aluguel utilizado.

- **RentalPlan**
  - Descrição: Apresenta os planos de aluguel disponíveis e suas tarifas.
  - Campos: `IdRentalPlan`, `DurationDays`, `DailyCost`, `PenaltyRate`, `AdditionalDailyCost`.

### Comentários Adicionais

- **Notificação**: Considera-se implementar uma tabela de notificações para rastrear quais entregadores foram notificados sobre novos pedidos.
- **Segurança**: Os hashes das senhas dos usuários são armazenados com segurança na tabela `User`.
- **Relacionamentos Únicos**: CNPJ e números de CNH devem ser únicos entre os entregadores, o que é garantido pela tabela `DeliveryPerson`.

---
