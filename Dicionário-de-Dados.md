# Base de dados

A base de dados do sistema deve possuir o nome DBAgendator. Ela deve estar contida no SQLite e deve ser executada  nativamente. A conexão com o banco de dados deve ser feita através do arquivo `scheduleDB`.
# Diagrama Relacional de Banco de Dados

![image](https://github.com/user-attachments/assets/76d01128-0e55-41f1-abdf-cebd2825d3f5)


# Tabelas 

A seguir são descritas as tabelas a serem modeladas no banco de dados.

## schedules

| Nome               | Tipo                | Anulável | Mapeada | Atributos Especiais | Restrições | Descrição |
|--------------------|---------------------|----------|---------|---------------------|------------|-----------|
| Id       | int        | Não      | Não     | Chave Primária, auto-incremento | Única | Identificador do agendamento|
| name| text        | Não      | Não     | -      | -     | Relacionado ao Nome do Cliente|
| phone| text               | Não     | Não | -     | -      | Relacionado ao Telefone do Cliente |
| date       | text                 | Não      | Não|    -  | -    | Relacionado a data do atendimento |
| time | text              | Não      | Não     | -      | - | Relacionado ao horário do atendimento |
| service| text                 | Não     | Não | -    |    -       | Relacionado ao serviço que será prestado |
| professional | text        | Não      | Não |        -             | -   | Relacionado ao profissional que prestará o serviço |

## services

| Nome                | Tipo                | Anulável | Mapeada | Atributos Especiais        | Restrições | Descrição                             |
|---------------------|---------------------|----------|---------|-----------------------------|------------|---------------------------------------|
| id                  | int                 | Não      | Não     | Chave Primária, auto-incremento | Única      | Identificador do serviço              |
| name                | text                | Não      | Não     | -                           | -          | Nome do serviço                       |
| description         | text                | Não      | Não     | -                           | -          | Descrição do serviço                  |
| favorite            | blob                | Não      | Não     | -                           | -          | Indica se é um serviço favorito       |

## servicesProvider

| Nome                | Tipo                | Anulável | Mapeada | Atributos Especiais        | Restrições | Descrição                             |
|---------------------|---------------------|----------|---------|-----------------------------|------------|---------------------------------------|
| id                  | int                 | Não      | Não     | Chave Primária, auto-incremento | Única      | Identificador do prestador de serviços |
| name                | text                | Não      | Não     | -                           | -          | Nome do prestador de serviços         |

## relatesServicesProvider

| Nome                | Tipo                | Anulável | Mapeada | Atributos Especiais        | Restrições | Descrição                             |
|---------------------|---------------------|----------|---------|-----------------------------|------------|---------------------------------------|
| id                  | int                 | Não      | Não     | Chave Primária, auto-incremento | Única      | Identificador da relação              |
| idService           | int                 | Não      | Não     | -                           | -          | Identificador do serviço              |
| idProvider          | int                 | Não      | Não     | -                           | -          | Identificador do prestador            |
| affinity            | int                 | Não      | Não     | -                           | -          | Nível de afinidade                    |

## relatesServiceSchedule

| Nome                | Tipo                | Anulável | Mapeada | Atributos Especiais        | Restrições | Descrição                             |
|---------------------|---------------------|----------|---------|-----------------------------|------------|---------------------------------------|
| id                  | int                 | Não      | Não     | Chave Primária, auto-incremento | Única      | Identificador da relação              |
| idService           | int                 | Não      | Não     | -                           | -          | Identificador do serviço              |
| idSchedules         | int                 | Não      | Não     | -                           | -          | Identificador do atendimento |
| idProvider          | int                 | Não      | Não     | -                           | -          | Identificador do prestador            |

