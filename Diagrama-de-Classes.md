A imagem a seguir apresenta o diagrama de classes do sistema desenvolvido.

![image](https://github.com/user-attachments/assets/1d553b86-ca0a-4aa4-8810-4fd94454d944)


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
- `services`: Lista de serviços a serem agendados.
- `professional`: Nome do profissional.
- `pickers`: Estado para selecionar serviços e suas afinidades.
- `msgError`: Mensagens de erro para validação.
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

 **Exibição**

A tela exibe campos para inserir nome, telefone, data, horário, serviços e profissional, além de botões para salvar ou excluir agendamentos. O usuário é alertado em caso de erros ou sucessos nas operações.

## HomeScreen
Classe responsável por exibir a lista de agendamentos e permitir a adição de novos agendamentos.

**Atributos Privados:**
- `schedules`: Lista de agendamentos.
- `selectedDate`: Data selecionada para exibir agendamentos.
- `date`: Data para seleção no calendário.
- `showDatePicker`: Estado para exibir o seletor de data.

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

 **Exibição**

A tela exibe um botão para adicionar um novo agendamento e uma lista de agendamentos existentes. Os agendamentos são destacados em vermelho se a data e horário já passaram, e em verde se estão futuros. Ao tocar em um agendamento, o usuário pode editá-lo.

## ServiceEditScreen
Classe responsável por permitir a edição de serviços.

**Atributos Privados:**
- `name`: Nome do serviço.
- `description`: Descrição do serviço.
- `isFavorite`: Estado para indicar se o serviço é favorito.
- `msgError`: Mensagens de erro para validação.

**Propriedades (Getters e Setters):**
Nenhuma propriedade declarada explicitamente na classe.

**Métodos:**

* `checkErrors() -> bool`: Verifica se todos os campos necessários foram preenchidos.
  * Retorno: `bool` - `true` se houver erro, `false` caso contrário.

* `saveService() -> void`: Salva o serviço, verificando erros.
  * Retorno: N/A.
  * Lança exceções em caso de erro ao salvar.

* `proceedSave(newService) -> void`: Prossegue com a operação de salvar, atualizando ou adicionando o serviço.
  * Entrada: `newService` (objeto) - Novo serviço a ser salvo.
  * Retorno: N/A.

* `confirmDeleteService() -> void`: Confirma se o usuário deseja excluir o serviço.
  * Retorno: N/A.

* `removeService() -> void`: Remove um serviço existente.
  * Retorno: N/A.
  * Lança exceções em caso de erro ao excluir.

 **Exibição**

A tela exibe campos para inserir o nome e a descrição do serviço, além de um botão para salvar ou excluir o serviço. O usuário é alertado em caso de erros ou sucessos nas operações.

## ServiceListScreen
Classe responsável por exibir a lista de serviços disponíveis e permitir a navegação para a edição ou adição de novos serviços.

**Atributos Privados:**
- `services`: Lista de serviços carregados do banco de dados.

**Propriedades (Getters e Setters):**
Nenhuma propriedade declarada explicitamente na classe.

**Métodos:**

* `useEffect()`: Carrega a lista de serviços quando o componente é montado e ao ganhar foco.
  * **Retorno**: N/A.

* `fetchServices() -> void`: Função assíncrona que busca serviços no banco de dados.
  * **Retorno**: N/A.

* `renderServiceItem({ item }) -> JSX.Element`: Renderiza cada item da lista de serviços.
  * **Entrada**: `item` (objeto) - Serviço a ser exibido.
  * **Retorno**: Componente JSX representando o serviço.

 **Exibição**

A tela exibe um botão para adicionar um novo serviço, seguido de uma lista de serviços disponíveis, onde cada serviço pode ser editado ao ser pressionado. Um alerta é exibido em caso de erro na busca.


## ServicePicker
Classe responsável por permitir ao usuário selecionar um serviço e um colaborador, além de gerenciar a afinidade entre eles.

**Atributos Privados:**
- `selectedService`: Serviço selecionado pelo usuário.
- `selectedAffinity`: Afinidade selecionada para o serviço.
- `listProviders`: Lista de colaboradores disponíveis para o serviço selecionado.

**Propriedades (Getters e Setters):**
Nenhuma propriedade declarada explicitamente na classe.

**Métodos:**

* `handleServiceChange(itemValue) -> void`: Atualiza o serviço selecionado e busca os colaboradores relacionados.
  * **Entrada**: `itemValue` (string) - ID do serviço selecionado.
  * **Retorno**: N/A.

* `handleAffinityChange(itemValue) -> void`: Atualiza a afinidade selecionada e notifica o componente pai.
  * **Entrada**: `itemValue` (number) - Valor da afinidade selecionada.
  * **Retorno**: N/A.

 **Exibição**

O componente exibe dois seletores (pickers): um para serviços e outro para colaboradores, além de um botão para remover o seletor. Informações sobre o serviço e a afinidade selecionados são exibidas abaixo dos pickers.

## ServiceProviderEditScreen
Classe responsável por permitir a edição e a adição de prestadores de serviços, gerenciando a seleção de serviços e afinidades.

**Atributos Privados:**
- `serviceProvider`: Dados do prestador de serviço a ser editado (ou objeto vazio se novo).
- `name`: Nome do prestador de serviço.
- `pickers`: Lista de seletores de serviços e afinidades.
- `services`: Lista de serviços disponíveis.
- `lastProvider`: ID do último prestador de serviço adicionado.
- `msgError`: Mensagens de erro relacionadas à validação.

**Propriedades (Getters e Setters):**
Nenhuma propriedade declarada explicitamente na classe.

**Métodos:**

* `useEffect()`: Carrega os dados do prestador de serviço e serviços disponíveis quando o componente é montado.
  * **Retorno**: N/A.

* `clearFormData() -> void`: Limpa os campos do formulário.
  * **Retorno**: N/A.

* `clearErrors() -> void`: Limpa as mensagens de erro.
  * **Retorno**: N/A.

* `checkErrors() -> bool`: Verifica se o nome do prestador foi preenchido.
  * **Retorno**: `bool` - `true` se houver erro, `false` caso contrário.

* `saveService() -> void`: Salva ou atualiza o prestador de serviço e seus serviços relacionados.
  * **Retorno**: N/A.

* `proceedSave(newService) -> void`: Realiza a operação de salvar, atualizando ou adicionando um prestador de serviço.
  * **Entrada**: `newService` (objeto) - Novo prestador de serviço a ser salvo.
  * **Retorno**: N/A.

* `confirmDeleteService() -> void`: Confirma se o usuário deseja excluir o prestador de serviço.
  * **Retorno**: N/A.

* `removeService() -> void`: Remove um prestador de serviço existente.
  * **Retorno**: N/A.

* `handleValuesChange(index, serviceId, affinity) -> void`: Atualiza os valores dos serviços e afinidades selecionados.
  * **Entrada**: `index` (number), `serviceId` (string), `affinity` (number).
  * **Retorno**: N/A.

* `addPicker() -> void`: Adiciona um novo seletor de serviço e afinidade.
  * **Retorno**: N/A.

* `removePicker(index) -> void`: Remove um seletor de serviço e afinidade pelo índice.
  * **Entrada**: `index` (number) - Índice do seletor a ser removido.
  * **Retorno**: N/A.

* `showSelectedValues() -> void`: Exibe os valores selecionados dos serviços e afinidades no console.
  * **Retorno**: N/A.

 **Exibição**

A tela exibe um campo para inserir o nome do prestador de serviço, um botão para adicionar serviços, botões para salvar, limpar campos e mostrar valores selecionados. Se um prestador de serviço for editado, um botão para excluir é apresentado. Mensagens de erro são exibidas em caso de campos não preenchidos.

## ServiceProviderListScreen
Classe responsável por exibir a lista de prestadores de serviço e permitir a navegação para editar um prestador específico.

**Atributos Privados:**
- `serviceProviders`: Lista de prestadores de serviço carregada do banco de dados.

**Propriedades (Getters e Setters):**
Nenhuma propriedade declarada explicitamente na classe.

**Métodos:**

* `useEffect()`: Carrega os prestadores de serviço quando o componente é montado e atualiza a lista ao focar na tela.
  * **Retorno**: N/A.

* `fetchServiceProviders() -> void`: Função assíncrona que busca prestadores de serviço do banco de dados.
  * **Retorno**: N/A.

* `renderServiceProviderItem({ item }) -> JSX.Element`: Renderiza cada item da lista de prestadores de serviço.
  * **Entrada**: `item` (objeto) - Prestador de serviço a ser renderizado.
  * **Retorno**: JSX - Componente que representa um prestador de serviço.

 **Exibição**

A tela apresenta um botão para adicionar um novo prestador de serviço e uma lista (FlatList) que exibe os prestadores já cadastrados. Cada item da lista é um botão que, ao ser pressionado, navega para a tela de edição do prestador de serviço correspondente. Mensagens de erro são registradas no console caso a busca falhe.

## ServiceProviderPicker
Componente responsável por exibir pickers para selecionar um serviço e uma afinidade, além de permitir a remoção do picker.

**Atributos Privados:**
- `selectedService`: Armazena o serviço selecionado pelo usuário.
- `selectedAffinity`: Armazena a afinidade selecionada pelo usuário.

**Propriedades (Getters e Setters):**
Nenhuma propriedade declarada explicitamente na classe.

**Métodos:**

* `handleServiceChange(itemValue) -> void`: Atualiza o serviço selecionado e notifica a mudança.
  * **Entrada**: `itemValue` (string) - ID do serviço selecionado.
  * **Retorno**: N/A.

* `handleAffinityChange(itemValue) -> void`: Atualiza a afinidade selecionada e notifica a mudança.
  * **Entrada**: `itemValue` (number) - Valor da afinidade selecionada.
  * **Retorno**: N/A.

 **Exibição**

O componente exibe:
- Um picker para selecionar um serviço, que é preenchido com a lista de serviços passada como propriedade.
- Um picker para selecionar a afinidade, com valores de 1 a 5.
- Um botão para remover o picker.
- Informações sobre o serviço e afinidade selecionados.

Quando um serviço ou afinidade é selecionado, o estado é atualizado e as alterações são comunicadas ao componente pai por meio da função `onValuesChange`.

# ServiceProviderScreen

Componente responsável por gerenciar a criação e edição de prestadores de serviços, permitindo a adição de serviços e afinidades associadas.

## Propriedades

- `route`: Objeto de navegação contendo informações sobre a rota atual.
- `navigation`: Objeto de navegação usado para navegar entre as telas.

## Estado Interno

- `name`: Nome do prestador de serviço.
- `pickers`: Array de objetos que armazenam os serviços e afinidades selecionados.
- `services`: Lista de serviços disponíveis.
- `lastProvider`: ID do último prestador de serviço adicionado.
- `msgError`: Objeto contendo mensagens de erro.

## Métodos

### `useEffect`
- **Descrição**: Executa efeitos colaterais, como definir o nome do prestador de serviço se estiver sendo editado e buscar a lista de serviços disponíveis.

### `clearFormData()`
- **Descrição**: Limpa os dados do formulário, reiniciando o estado.

### `clearErrors()`
- **Descrição**: Limpa mensagens de erro no estado.

### `checkErrors()`
- **Descrição**: Verifica se há erros no formulário. Se o nome estiver vazio, define uma mensagem de erro.
- **Retorno**: `boolean` - Retorna `true` se houver erros, caso contrário `false`.

### `saveService()`
- **Descrição**: Salva as informações do prestador de serviço. Se houver erros, não prossegue com o salvamento.

### `proceedSave(newService)`
- **Descrição**: Salva ou atualiza o prestador de serviço no banco de dados.
- **Entrada**: `newService` (objeto) - Contém os dados do prestador de serviço.
  
### `confirmDeleteService()`
- **Descrição**: Confirma a exclusão do prestador de serviço por meio de um alerta.

### `removeService()`
- **Descrição**: Remove o prestador de serviço do banco de dados.

### `handleValuesChange(index, serviceId, affinity)`
- **Descrição**: Atualiza os valores dos serviços e afinidades selecionados.
- **Entrada**: 
  - `index` (number) - Índice do picker.
  - `serviceId` (string) - ID do serviço selecionado.
  - `affinity` (number) - Valor da afinidade selecionada.

### `addPicker()`
- **Descrição**: Adiciona um novo picker ao estado.

### `removePicker(index)`
- **Descrição**: Remove um picker específico do estado.
- **Entrada**: `index` (number) - Índice do picker a ser removido.

### `showSelectedValues()`
- **Descrição**: Exibe os valores selecionados no console.

## Renderização

- Exibe um campo de texto para o nome do prestador de serviço, pickers para serviços e afinidades, e botões para adicionar, limpar, salvar e excluir serviços.
- Mostra mensagens de erro, se houver.

# ServiceScreen

Componente para gerenciar a criação, edição e exclusão de serviços. Permite ao usuário inserir detalhes do serviço, incluindo nome, descrição e marcação como favorito.

## Propriedades

- `route`: Objeto de navegação que contém informações sobre a rota atual.
- `navigation`: Objeto de navegação usado para navegar entre as telas.

## Estado Interno

- `name`: Nome do serviço.
- `description`: Descrição do serviço.
- `isFavorite`: Booleano que indica se o serviço é favorito.
- `msgError`: Objeto que contém mensagens de erro para validação.

## Métodos

### `useEffect`
- **Descrição**: Executa efeitos colaterais, como definir os campos do serviço se estiver sendo editado.

### `clearFormData()`
- **Descrição**: Limpa os dados do formulário, reiniciando o estado.

### `handleFavorite()`
- **Descrição**: Alterna o estado do serviço favorito.

### `clearErrors()`
- **Descrição**: Limpa mensagens de erro no estado.

### `checkErrors()`
- **Descrição**: Verifica se há erros nos campos. Se algum campo estiver vazio, define uma mensagem de erro.
- **Retorno**: `boolean` - Retorna `true` se houver erros, caso contrário `false`.

### `saveService()`
- **Descrição**: Salva as informações do serviço. Se houver erros, não prossegue com o salvamento.

### `proceedSave(newService)`
- **Descrição**: Salva ou atualiza o serviço no banco de dados.
- **Entrada**: `newService` (objeto) - Contém os dados do serviço.

### `confirmDeleteService()`
- **Descrição**: Confirma a exclusão do serviço por meio de um alerta.

### `removeService()`
- **Descrição**: Remove o serviço do banco de dados.

## Renderização

- Exibe campos de texto para nome e descrição do serviço, um checkbox para marcar como favorito e botões para limpar, salvar e excluir o serviço.
- Mostra mensagens de erro, se houver.

## Reports
Classe responsável por permitir que o usuário filtre e visualize relatórios de agendamentos baseados em diferentes parâmetros como data, dias, mês, ano ou um intervalo específico.

**Atributos Privados:**
- `date`: Data atual selecionada para filtro.
- `year`: Ano atual selecionado para filtro.
- `dados`: Lista dos dados recuperados após filtro.
- `name`: Nome utilizado para filtragem dos dados.
- `dias`: Número de dias usados para filtragem dos dados.
- `dataRange1`: Data de início do intervalo para filtragem.
- `dataRange2`: Data de fim do intervalo para filtragem.
- `showDatePicker`: Estado para controle do seletor de data.
- `showDatePickerYear`: Estado para controle do seletor de ano.
- `showDataRangePicker1`: Estado para controle do seletor de data de início do intervalo.
- `showDataRangePicker2`: Estado para controle do seletor de data de fim do intervalo.

**Métodos:**
- `onChangeDate(event, selectedDate) -> void`: Atualiza a data selecionada.
  - **Entrada**: `event` (objeto), `selectedDate` (Date) - Data selecionada pelo usuário.
  - **Retorno**: N/A.
  
- `onChangeYear(event, selectedYear) -> void`: Atualiza o ano selecionado.
  - **Entrada**: `event` (objeto), `selectedYear` (Date) - Ano selecionado pelo usuário.
  - **Retorno**: N/A.
  
- `onChangeDataRange1(event, selectedDate) -> void`: Atualiza a data de início para o intervalo de filtragem.
  - **Entrada**: `event` (objeto), `selectedDate` (Date) - Data de início selecionada.
  - **Retorno**: N/A.
  
- `onChangeDataRange2(event, selectedDate) -> void`: Atualiza a data de fim para o intervalo de filtragem.
  - **Entrada**: `event` (objeto), `selectedDate` (Date) - Data de fim selecionada.
  - **Retorno**: N/A.
  
- `MesEAno() -> void`: Filtra os dados pelo mês e ano selecionados.
  - **Retorno**: N/A.

- `FiltarPorDias() -> void`: Filtra os dados pelo número de dias especificado.
  - **Retorno**: N/A.

- `FiltarPorAno() -> void`: Filtra os dados pelo ano especificado.
  - **Retorno**: N/A.

- `FiltarRange() -> void`: Filtra os dados pelo intervalo de datas especificado.
  - **Retorno**: N/A.

**Exibição**
A interface do componente exibe campos para inserir nome, selecionar data, ano, um número de dias, ou definir um intervalo de datas. Inclui botões para aplicar filtros especificados, e os resultados dos filtros são exibidos após sua aplicação.

## ReportsScreen
Classe responsável por permitir que o usuário filtre e visualize relatórios de agendamentos baseados em diferentes parâmetros como data, dias, mês, ano ou um intervalo específico.

**Atributos Privados:**
- `date`: Data atual selecionada para o filtro.
- `year`: Ano atual selecionado para o filtro.
- `dados`: Lista de dados filtrados que serão exibidos.
- `name`: Nome utilizado para filtrar os dados.
- `dias`: Número de dias usados para filtrar os dados.
- `dataRange1`: Início do intervalo de datas para o filtro.
- `dataRange2`: Fim do intervalo de datas para o filtro.
- `showDatePicker`: Estado que controla a exibição do seletor de data.
- `showDatePickerYear`: Estado que controla a exibição do seletor de ano.
- `showDataRangePicker1`: Estado que controla a exibição do seletor para a data inicial do intervalo.
- `showDataRangePicker2`: Estado que controla a exibição do seletor para a data final do intervalo.

**Métodos:**

* `onChangeDate(event, selectedDate) -> void`: Atualiza a data selecionada.
  * **Entrada**: `event` (objeto), `selectedDate` (Date) - Data escolhida pelo usuário.
  * **Retorno**: N/A.

* `onChangeYear(event, selectedDate) -> void`: Atualiza o ano selecionado.
  * **Entrada**: `event` (objeto), `selectedDate` (Date) - Ano escolhido pelo usuário.
  * **Retorno**: N/A.

* `onChangeDataRange1(event, selectedDate) -> void`: Atualiza o início do intervalo de datas selecionado.
  * **Entrada**: `event` (objeto), `selectedDate` (Date) - Data inicial escolhida.
  * **Retorno**: N/A.

* `onChangeDataRange2(event, selectedDate) -> void`: Atualiza o final do intervalo de datas selecionado.
  * **Entrada**: `event` (objeto), `selectedDate` (Date) - Data final escolhida.
  * **Retorno**: N/A.

* `MesEAno() -> void`: Filtra os dados pelo mês e ano especificados.
  * **Retorno**: N/A.

* `FiltarPorDias() -> void`: Filtra os dados pelo número de dias especificado.
  * **Retorno**: N/A.

* `FiltarPorAno() -> void`: Filtra os dados pelo ano especificado.
  * **Retorno**: N/A.

* `FiltarRange() -> void`: Filtra os dados pelo intervalo de datas especificado.
  * **Retorno**: N/A.

**Exibição**

A interface da tela inclui campos para entrada de nome, seleção de data, ano, número de dias, ou definição de intervalo de datas, incluindo botões para aplicar os filtros especificados. Os resultados são exibidos na tela após a aplicação dos filtros.

## SettingsScreen
Classe responsável por gerenciar as configurações relacionadas ao aplicativo, permitindo a autenticação e reinicialização do sistema, e oferecendo a capacidade de personalizar a mensagem padrão de notificação.

**Atributos Privados:**
- `isAuthenticated`: Indica se a autenticação foi bem-sucedida.
- `userConfig`: Configurações do usuário relacionadas à mensagem padrão.
- `msg`: Mensagem padrão atual.
- `defaultMessage`: Modelo da mensagem padrão que pode ser personalizada.

**Métodos:**
- `showToast(text) -> void`: Exibe uma mensagem breve de notificação.
  - **Entrada**: `text` (string) - Texto para notificação.
  - **Retorno**: N/A.

- `handleAuthentication() -> void`: Lida com a autenticação do usuário utilizando biometria ou PIN.
  - **Retorno**: N/A.

- `verifyAccess() -> void`: Verifica o acesso nos registros do banco de dados.
  - **Retorno**: N/A.

- `handleResetar() -> void`: Executa a reinicialização dos dados do sistema, limpa tabelas e cria novas.
  - **Retorno**: N/A.

- `updateUserConfig(newConfig) -> void`: Atualiza as configurações de usuário.
  - **Entrada**: `newConfig` (objeto) - Novas configurações a serem aplicadas.
  - **Retorno**: N/A.

- `updateUserSettigns() -> void`: Atualiza as definições de usuário no banco de dados.
  - **Retorno**: N/A.

- `handleMessageChange(newMessage) -> void`: Manipula mudanças na mensagem padrão para notificações.
  - **Entrada**: `newMessage` (string) - Nova mensagem definida pelo usuário.
  - **Retorno**: N/A.

**Exibição**
A interface da tela de configurações inclui botões para reinicializar o sistema e atualizar as configurações, um campo de entrada para personalizar a mensagem padrão, e instruções detalhadas para a personalização correta da mensagem. O design da interface segue o tema escolhido pelo usuário, proporcionando uma experiência de usuário coesa e tematicamente integrada.


