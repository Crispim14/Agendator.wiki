# Base de dados

A base de dados do sistema deve possuir o nome BDAgendator. Ela deve estar contida no SQLite e deve ser executada  nativamente. A conexão com o banco de dados deve ser feita através do arquivo DataCont.
# Diagrama Relacional de Banco de Dados

Imagem do Diagrama


# Tabelas 

A seguir são descritas as tabelas a serem modeladas no banco de dados.

## Agendamentos

| Nome               | Tipo                | Anulável | Mapeada | Atributos Especiais | Restrições | Descrição |
|--------------------|---------------------|----------|---------|---------------------|------------|-----------|
| Id       | int        | Não      | Sim     | Chave Primária, auto-incremento | Única | Identificador do agendamento|
| nomeCliente| varchar(64)        | Não      | Sim     | -      | Máximo de 64 caracteres     | Relacionado ao Nome do Cliente|
| telefone| varchar(16)        | Não     | Sim     | -     | Máximo de 16 caracteres      | Relacionado ao Telefone do Cliente |
| data       | varchar(64)         | Não      | Sim    |    -  | Máximo de 64 caracteres    | Relacionado a data do atendimento |
| horario | varchar(64)        | Não      | Sim     | -      | Máximo de 64 caracteres | Relacionado ao horário do atendimento |
| servico | varchar(64)         | Não     | Sim     | -    |    Máximo de 64 caracteres       | Relacionado ao serviço que será prestado |
| profissional | varchar(64)| Não      | Sim     |        -             | Máximo de 64 caracteres   | Relacionado ao profissional que prestará o serviço |


