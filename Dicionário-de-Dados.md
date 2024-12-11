# Base de dados

A base de dados do sistema deve possuir o nome DBAgendator. Ela deve estar contida no SQLite e deve ser executada  nativamente. A conexão com o banco de dados deve ser feita através do arquivo `scheduleDB`.
# Diagrama Relacional de Banco de Dados

![image](https://github.com/user-attachments/assets/11c37e29-009b-4318-8baa-190146af6c77)

# Tabelas 

A seguir são descritas as tabelas a serem modeladas no banco de dados.

## schedules

| Nome               | Tipo                | Anulável | Mapeada | Atributos Especiais | Restrições | Descrição |
|--------------------|---------------------|----------|---------|---------------------|------------|-----------|
| Id                 | int                 | Não      | Não     | Chave Primária, auto-incremento | Única | Identificador do agendamento |
| name               | text                | Não      | Não     | -                   | -          | Nome do cliente associado ao agendamento |
| phone              | text                | Não      | Não     | -                   | -          | Número de telefone do cliente |
| date               | text                | Não      | Não     | -                   | -          | Data do agendamento |
| time               | text                | Não      | Não     | -                   | -          | Hora do agendamento |
| service            | text                | Não      | Não     | -                   | -          | Serviço que será prestado |
| professional       | text                | Não      | Não     | -                   | -          | Profissional que prestará o serviço |

**Descrição**: A tabela `schedules` armazena os agendamentos realizados pelos clientes, incluindo o nome, telefone, data e hora do agendamento, além do serviço solicitado e o profissional responsável.

## services

| Nome               | Tipo                | Anulável | Mapeada | Atributos Especiais | Restrições | Descrição |
|--------------------|---------------------|----------|---------|---------------------|------------|-----------|
| id                 | int                 | Não      | Não     | Chave Primária, auto-incremento | Única | Identificador do serviço |
| name               | text                | Não      | Não     | -                   | -          | Nome do serviço |
| description        | text                | Não      | Não     | -                   | -          | Descrição detalhada do serviço |
| favorite           | blob                | Não      | Não     | -                   | -          | Indica se o serviço é favorito para algum cliente |

**Descrição**: A tabela `services` contém os serviços oferecidos, com informações sobre nome, descrição e se é um serviço favorito para algum cliente.

## servicesProvider

| Nome               | Tipo                | Anulável | Mapeada | Atributos Especiais | Restrições | Descrição |
|--------------------|---------------------|----------|---------|---------------------|------------|-----------|
| id                 | int                 | Não      | Não     | Chave Primária, auto-incremento | Única | Identificador do prestador de serviços |
| name               | text                | Não      | Não     | -                   | -          | Nome do prestador de serviços |

**Descrição**: A tabela `servicesProvider` armazena os prestadores de serviços, com o nome do profissional ou empresa responsável.

## relatesServicesProvider

| Nome               | Tipo                | Anulável | Mapeada | Atributos Especiais | Restrições | Descrição |
|--------------------|---------------------|----------|---------|---------------------|------------|-----------|
| id                 | int                 | Não      | Não     | Chave Primária, auto-incremento | Única | Identificador da relação entre o serviço e o prestador |
| idService          | int                 | Não      | Não     | -                   | -          | Identificador do serviço relacionado |
| idProvider         | int                 | Não      | Não     | -                   | -          | Identificador do prestador de serviços relacionado |
| affinity           | int                 | Não      | Não     | -                   | -          | Nível de afinidade entre o serviço e o prestador |

**Descrição**: A tabela `relatesServicesProvider` faz a associação entre os serviços e os prestadores de serviços, com a possibilidade de definir a afinidade entre eles.

## relatesServiceSchedule

| Nome               | Tipo                | Anulável | Mapeada | Atributos Especiais | Restrições | Descrição |
|--------------------|---------------------|----------|---------|---------------------|------------|-----------|
| id                 | int                 | Não      | Não     | Chave Primária, auto-incremento | Única | Identificador da relação entre o serviço, agendamento e prestador |
| idService          | int                 | Não      | Não     | -                   | -          | Identificador do serviço |
| idSchedules        | int                 | Não      | Não     | -                   | -          | Identificador do agendamento |
| idProvider         | int                 | Não      | Não     | -                   | -          | Identificador do prestador de serviços |

**Descrição**: A tabela `relatesServiceSchedule` faz a associação entre o agendamento, o serviço prestado e o prestador responsável.

## settings

| Nome               | Tipo                | Anulável | Mapeada | Atributos Especiais | Restrições | Descrição |
|--------------------|---------------------|----------|---------|---------------------|------------|-----------|
| first_access       | BIT                 | Não      | Não     | -                   | -          | Indica se é o primeiro acesso do usuário |
| theme              | TEXT                | Não      | Não     | -                   | -          | Armazena o tema da aplicação (ex: claro ou escuro) |
| standard_message   | TEXT                | Não      | Não     | -                   | -          | Mensagem padrão para compartilhamento ou outras interações |

**Descrição**: A tabela `settings` armazena as configurações do usuário, como se é o primeiro acesso, o tema da interface e uma mensagem padrão para interações ou compartilhamentos.


