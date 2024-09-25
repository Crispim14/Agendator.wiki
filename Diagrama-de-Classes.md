A imagem a seguir apresenta o diagrama de classes do sistema desenvolvido.

![image](https://github.com/user-attachments/assets/aee239ac-d11e-4576-b78b-52fc92553354)


## Agendator

Agrupa os componentes de todo o projeto.

# Classes

## AddScheduleScreen
Classe responsável por permitir que o usuário adicione ou edite um agendamento.

**Atributos Privados:**
- `name`: Nome do cliente.
- `phone`: Telefone do cliente.
- `date`: Data do agendamento.
- `time`: Horário do agendamento.
- `service`: Serviço a ser agendado.
- `professional`: Nome do profissional.
- `erro`: Mensagem de erro, se houver.
- `showDatePicker`: Estado para exibir o seletor de data.
- `showTimePicker`: Estado para exibir o seletor de horário.

**Propriedades (Getters e Setters):**
Nenhuma propriedade declarada explicitamente na classe.

**Métodos:**

* `checkErrors() -> bool`: Verifica se todos os campos necessários foram preenchidos.
  * Retorno: `bool` - `true` se houver erro, `false` caso contrário.

* `saveSchedule() -> void`: Salva o agendamento, verificando conflitos.
  * Retorno: N/A.
  * Lança exceções em caso de erro ao salvar.

* `proceedSave(newSchedule) -> void`: Prossegue com a operação de salvar, atualizando ou adicionando o agendamento.
  * Entrada: `newSchedule` (objeto) - Novo agendamento a ser salvo.
  * Retorno: N/A.

* `confirmDeleteSchedule() -> void`: Confirma se o usuário deseja excluir o agendamento.
  * Retorno: N/A.

* `removeSchedule() -> void`: Remove um agendamento existente.
  * Retorno: N/A.
  * Lança exceções em caso de erro ao excluir.

* `onChangeDate(event, selectedDate) -> void`: Atualiza a data selecionada.
  * Entrada: `event` (objeto), `selectedDate` (Date) - Nova data escolhida.
  * Retorno: N/A.

* `onChangeTime(event, selectedTime) -> void`: Atualiza a hora selecionada.
  * Entrada: `event` (objeto), `selectedTime` (Date) - Nova hora escolhida.
  * Retorno: N/A.

## Exibição

A tela exibe campos para inserir nome, telefone, data, horário, serviço e profissional, além de botões para salvar ou excluir agendamentos. O usuário é alertado em caso de erros ou sucessos nas operações.

## HomeScreen
Classe responsável por exibir a lista de agendamentos e permitir a adição de novos agendamentos.

**Atributos Privados:**
- `schedules`: Lista de agendamentos.
- `selectedDate`: Data selecionada para exibir agendamentos.

**Propriedades (Getters e Setters):**
Nenhuma propriedade declarada explicitamente na classe.

**Métodos:**

* `useEffect() -> void`: Efeito colateral que busca agendamentos ao montar o componente e ao retornar à tela.
  * Retorno: N/A.

* `fetchSchedules() -> void`: Busca agendamentos da data selecionada.
  * Retorno: N/A.
  * Lança exceções em caso de erro ao buscar os agendamentos.

* `renderItem({ item }) -> JSX.Element`: Renderiza cada item da lista de agendamentos.
  * Entrada: `item` (objeto) - Agendamento a ser renderizado.
  * Retorno: JSX Element - Componente que representa um agendamento.

## Exibição

A tela exibe um botão para adicionar um novo agendamento e uma lista de agendamentos existentes. Os agendamentos são destacados em vermelho se a data e horário já passaram, e em verde se estão futuros. Ao tocar em um agendamento, o usuário pode editá-lo.

## CustomTextComponent
Componente responsável por exibir texto estilizado em um aplicativo React Native.

**Atributos Privados:**
- `text`: O conteúdo textual a ser exibido.

**Propriedades (Getters e Setters):**
Nenhuma propriedade declarada explicitamente na classe.

**Métodos:**

* `render() -> JSX.Element`: Renderiza o componente com o texto passado como propriedade.
  * **Entrada:** `text` (string) - O texto que será exibido no componente.
  * **Retorno:** JSX Element - Um componente `<Text>` estilizado que contém o texto.

## Exibição

O componente exibe um texto estilizado com a cor `#E3E3E3`. O estilo é definido no objeto `styles`, que aplica a cor ao texto. Esse componente pode ser reutilizado em diferentes partes do aplicativo sempre que for necessário exibir texto com essa formatação específica.
