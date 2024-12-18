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
