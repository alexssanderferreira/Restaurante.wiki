# Levantamento de Requisitos e Critérios de Aceite 

## Requisitos Funcionais: 

### Gerenciamento de Cartões: 

#### Associação de Cartão a Cliente: 

##### - O sistema deve permitir que os funcionários associem um cartão existente a um cliente quando este chegar ao restaurante. 

##### - O cliente deverá registrar uma senha numérica de 4 dígitos para o uso do cartão. 

##### - Cada cliente só pode ter um único cartão associado a ele. 

##### - Os cartões devem ter um número único. 

#### Estados de Cartão: 

##### - Os cartões podem ter três estados: Ativo, Inativo e Bloqueado. 

##### - Os estados dos cartões devem ser refletidos corretamente no sistema. 

#### Bloqueio de Cartão: 

##### - O sistema deve permitir que os funcionários do restaurante bloqueiem um cartão caso o cliente o perca. 

##### - Um cartão bloqueado não pode ser usado para fazer pedidos até que seja desbloqueado. 

### Gestão de Pedidos: 

#### Realização de Pedidos: 

##### - Os clientes devem poder fazer pedidos usando o cartão associado ao seu perfil. 

##### - Cada pedido deve conter uma lista de itens do menu. 

##### - Os pedidos devem ser associados a um cartão específico. 

#### Estados de Pedido: 

##### - Os pedidos podem passar pelos seguintes estados: Aguardando, Em Preparação, Pronto, Entregue e Cancelado. 

##### - Os estados dos pedidos devem ser atualizados conforme avançam pelo ciclo de vida. 

 

### Catálogo de Itens do Menu: 

#### Gestão do Catálogo: 

##### - Os funcionários devem poder adicionar, remover e atualizar itens do menu e suas categorias. 

##### - Cada item do menu deve ter um nome, descrição, preço e imagem associada. 

##### - Os itens do menu devem ser agrupados por categorias. 

## Requisitos Não Funcionais: 

#### Usabilidade: 

##### - A interface do sistema deve ser intuitiva e fácil de usar para clientes e funcionários do restaurante. 

##### - Os menus e opções devem ser apresentados de forma clara e organizada. 

#### Segurança: 

##### - Os dados dos clientes, cartões e pedidos devem ser armazenados de forma segura. 

##### - O acesso às funcionalidades administrativas do sistema deve ser restrito aos funcionários autorizados. 

#### Desempenho: 

##### - O sistema deve ser capaz de lidar com um grande volume de pedidos simultâneos durante o horário de funcionamento. 

 

## Critérios de Aceite: 

#### Associação de Cartão: 

##### - Os funcionários devem poder associar um cartão a um cliente sem erros. 

##### - Um cartão não pode ser associado a mais de um cliente. 


#### Realização de Pedidos: 

##### - Os clientes devem conseguir fazer pedidos usando o cartão associado ao seu perfil sem erros. 

##### - Os pedidos devem ser registrados corretamente no sistema com os itens selecionados. 

##### - Os clientes devem receber feedback claro sobre o status de seu pedido. 

##### - Um cartão bloqueado não pode receber pedidos. 

 

#### Gestão do Catálogo de Itens do Menu: 

##### - Os funcionários devem poder adicionar, remover e atualizar itens do menu e suas categorias sem erros. 

##### - As alterações nos itens do menu, como alteração de preço, devem ser refletidas corretamente no sistema. 