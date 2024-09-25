# Base de dados

A base de dados do sistema deve possuir o nome BDAgendator. Ela deve estar contida no SQLite e deve ser executada  nativamente. A conexão com o banco de dados deve ser feita através do arquivo DataCont.
# Diagrama Relacional de Banco de Dados

![image](https://github.com/user-attachments/assets/e381d2d2-7a64-43a7-a28c-5d16b82a30df)


# Tabelas 

A seguir são descritas as tabelas a serem modeladas no banco de dados.

## SCHEDULES

| Nome               | Tipo                | Anulável | Mapeada | Atributos Especiais | Restrições | Descrição |
|--------------------|---------------------|----------|---------|---------------------|------------|-----------|
| Id       | int        | Não      | Sim     | Chave Primária, auto-incremento | Única | Identificador do agendamento|
| name| text        | Não      | Sim     | -      | -     | Relacionado ao Nome do Cliente|
| phone| text               | Não     | Sim     | -     | -      | Relacionado ao Telefone do Cliente |
| date       | text                 | Não      | Sim    |    -  | -    | Relacionado a data do atendimento |
| time | text              | Não      | Sim     | -      | - | Relacionado ao horário do atendimento |
| service| text                 | Não     | Sim     | -    |    -       | Relacionado ao serviço que será prestado |
| professional | text        | Não      | Sim     |        -             | -   | Relacionado ao profissional que prestará o serviço |


