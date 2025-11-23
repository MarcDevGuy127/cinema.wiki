# MER: Modelo-Entidade-Relacionamento
<img width="1261" height="332" alt="MER_Cinema" src="https://github.com/user-attachments/assets/1b0e4a71-6db5-4019-aefd-97596afed700" />

## MER: Relacionamentos
| Entidade 1 | Relação | Entidade 2 | Cardinalidade|
|----|----|----|----|
| Cliente | Pedir | Pedido | 1:1 |
| Pedido | - | Carrinho de Compras | 1:1 |
| Carrinho de Compras | Forma de Pagamento | Efetuar Pagamento | 1:1 |
| Efetuar Pagamento | - | Ingresso | 1:N |
| Ingresso | Sessão | Filme + Sala | 1:N |
| Filme | Sessão | Ingresso + Sala | 1:N |
| Sala | Sessão | Ingresso + Filme | 1:N |


# DER: Diagrama-Entidade-Relacionamento

<img width="1152" height="560" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/03424e57-3ed5-47be-9da0-99e0a8a86874" />

## DER: Relacionamentos
| Tabela 1 | Tabela 2 | Cardinalidade|
|----|----|----|
| Cliente | Pedir | 1:1 |
| Pedir | Pedido | 1:1 |
| Pedido | Carrinho de Compras | 1:1 |
| Carrinho de Compras | Forma de Pagamento | 1:1 |
| Forma de Pagamento | Efetuar Pagamento | 1:1 |
| Efetuar Pagamento | Ingresso | 1:N |
| Ingresso | Sessão | 1:N |
| Filme | Sessão | 1:N |
| Sala | Sessão | 1:N |

***

# Dicionário de Dados
Este dicionário visa documentar e listar todos os dados, considerando: as entidades, seus atributos, PKs, FKs e relacionamentos.

## Cliente
| Nome | Descrição | Tipo | Tamanho | Nulo | Regra (check) | Chave | Default | Unique |
|------|------------|------|----------|------|----------------|--------|----------|---------|
| ID_Cliente | Armazena o ID do cliente. | int | N/A | Não | N/A | PK | N/A | Não |
| saldo_pontos | Armazena a pontuação do cliente, obtida por cada pagamento efetuado. | int | N/A | Não | N/A | PK | N/A | Não |
| cpf | Armazena o cpf do cliente. | int | 11 | Não | N/A | N/A | N/A | Não |
| nome | Armazena o nome do cliente. | varchar | 80 | Não | N/A | N/A | N/A | Não |
| email | Armazena o email do cliente. | varchar | 35 | Não | N/A | N/A | N/A | Não |
| senha | Armazena a senha de acesso do cliente. | varchar | 12 | Não | N/A | N/A | N/A | Não |
| tipo_usuario | Informação que determina se o usuário é Cliente ou Administrador. | varchar | 10 | Não | CHECK (tipo_usuario IN ('CLIENTE', 'ADMIN')) | N/A | 'CLIENTE' | Não |

## Pedir
| Nome | Descrição | Tipo | Tamanho | Nulo | Regra (check) | Chave | Default | Unique |
|------|------------|------|----------|------|----------------|--------|----------|---------|
| ID_Cliente | Referencia o código do cliente na tabela Cliente. | int | N/A | Não | N/A | FK | N/A | Não |
| ID_Ingresso | Referencia o código do ingresso na tabela Ingresso. | int | N/A | Não | N/A | FK | N/A | Não |
| ID_Carrinho | Referencia o código do carrinho de compras na tabela Carrinho de Compras. | int | N/A | Não | N/A | FK | N/A | Não |
| data_pedido | Armazena a data em que o pedido foi iniciado. | date | N/A | Não | N/A | N/A | N/A | Não |

## Pedido
| Nome | Descrição | Tipo | Tamanho | Nulo | Regra (check) | Chave | Default | Unique |
|------|------------|------|----------|------|----------------|--------|----------|---------|
| ID_Pedido | Armazena o código do pedido. | int | N/A | Não | N/A | PK | N/A | Não |
| quantidade | Armazena a quantidade de ingressos incluídos na compra. | int | N/A | Não | N/A | N/A | N/A | Não |
| valor_ingresso | Armazena o valor unitário do ingresso. | decimal | N/A | Não | N/A | N/A | N/A | Não |
| combo_refeicao | Armazena o valor unitário do combo de refeição opcional. | int | N/A | Sim | CHECK (combo_refeicao IN ('PEQUENO', 'MÉDIO', 'GRANDE', 'FAMILIA')) | N/A | 0 | Não |
| data_pedido | Armazena a data em que o pedido foi realizado. | date | N/A | Não | N/A | N/A | N/A | Não |

## Carrinho de Compras
| Nome | Descrição | Tipo | Tamanho | Nulo | Regra (check) | Chave | Default | Unique |
|------|------------|------|----------|------|----------------|--------|----------|---------|
| ID_Carrinho | Armazena o código do carrinho de compras. | int | N/A | Não | N/A | PK | N/A | Não |
| ID_Pedido | Refencia o código do pedido na tabela Pedido. | int | N/A | Não | N/A | FK | N/A | Não |
| ID_Cliente | Referencia o código do cliente na tabela Cliente. | int | N/A | Não | N/A | FK | N/A | Não |
| status_carrinho | Armazena a situação do carrinho de compras. | varchar | 10 | Não | CHECK (status_carrinho IN ('Pendente', 'Concluido')) | N/A | "Pendente" | Não |
| data_criacao | Armazena a data em que o carrinho foi criado. | date | N/A | Não | N/A | N/A | N/A | Não |

## Forma de Pagamento
| Nome | Descrição | Tipo | Tamanho | Nulo | Regra (check) | Chave | Default | Unique |
|------|------------|------|----------|------|----------------|--------|----------|---------|
| ID_Forma_Pagamento | Armazena o código da forma de pagamento. | int | N/A | Não | N/A | FK | N/A | Não |
| ID_Pedido | Refencia o código do pedido na tabela Pedido. | int | N/A | Não | N/A | FK | N/A | Não |
| valor | Armazena o valor total da compra. | decimal | N/A | Não | N/A | N/A | N/A | Não |
| status_pagamento | Armazena a situação do pagamento. | varchar | 10 | Não | CHECK (status_pagamento IN ('Pendente', 'Concluido')) | N/A | "Pendente" | Não |
| opcao | Armazena a opção de pagamento selecionada. | varchar | 10 | Não | CHECK (opcao IN ('Pix', 'Débito', 'Crédito')) | PK | "PIX" | Não |
| data_pagamento | Armazena a data em que o pagamento foi realizado. | date | N/A | Não | N/A | N/A | N/A | Não |
| salvar_forma | Armazena e salva a opção de pagamento. | varchar | 10 | Não | CHECK (salvar_forma IN ('Pix', 'Débito', 'Crédito')) | PK | "PIX" | Não |

## Efetuar Pagamento
| Nome | Descrição | Tipo | Tamanho | Nulo | Regra (check) | Chave | Default | Unique |
|------|------------|------|----------|------|----------------|--------|----------|---------|
| ID_Pedido | Refencia o código do pedido. | int | N/A | Não | N/A | FK | N/A | Não |
| pontos | Armazena a quantidade de pontos obtidos em compras. | int | N/A | Não | N/A | PK | N/A | Não |
| valor_total | Armazena o valor total da compra. | decimal | N/A | Não | N/A | N/A | N/A | Não |
| opcao_pagamento | Referencia a opção de pagamento selecionada. | varchar | 10 | Não | CHECK (opcao_pagamento IN ('Pix', 'Débito', 'Crédito')) | FK | "PIX" | Não |
| salvar_forma_pagamento | Armazena e salva a opção de pagamento para futuras compras. | varchar | 10 | Não | CHECK (salvar_forma_pagamento IN ('Pix', 'Débito', 'Crédito')) | FK | "PIX" | Não |
| status_pagamento | Referencia a situação do pagamento. | varchar | 10 | Não | CHECK (status_pagamento IN ('Pendente', 'Concluido')) | FK | "Pendente" | Não |
| data_pagamento | Referencia a data em que o pagamento foi realizado. | date | N/A | Não | N/A | FK | N/A | Não |

## Ingresso
| Nome | Descrição | Tipo | Tamanho | Nulo | Regra (check) | Chave | Default | Unique |
|------|------------|------|----------|------|----------------|--------|----------|---------|
| ID_Ingresso | Armazena o código do ingresso. | int | N/A | Não | N/A | PK | N/A | Não |
| ID_Filme | Referencia o código do filme. | int | N/A | Não | N/A | FK | N/A | Não |
| ID_Sessao | Referencia o código da sessão. | int | N/A | Não | N/A | FK | N/A | Não |
| ID_Poltrona | Armazena o código da poltrona. | int | N/A | Não | N/A | FK | N/A | Não |
| ID_Cliente | Referencia o código do cliente. | int | N/A | Não | N/A | FK | N/A | Não |
| status_ingresso | Armazena a situação do ingresso. | varchar | N/A | Não | CHECK(status_ingresso IN ('Emitido', 'Utilizado')) | N/A | "Emitido" | Não |
| situacao_poltrona | Armazena a situação da poltrona. | varchar | N/A | Não | CHECK(situacao_poltrona IN ('Livre', 'Ocupada')) | N/A | "Ocupada" | Não |

## Sessao
| Nome | Descrição | Tipo | Tamanho | Nulo | Regra (check) | Chave | Default | Unique |
|------|------------|------|----------|------|----------------|--------|----------|---------|
| ID_Sessao | Armazena o código da sessão. | int | N/A | Não | N/A | PK | N/A | Não |
| ID_Filme | Referencia o código do filme. | int | N/A | Não | N/A | FK | N/A | Não |
| ID_Sala | Referencia o código da sala. | int | N/A | Não | N/A | FK | N/A | Não |
| ID_Poltrona | Referencia o código da poltrona. | int | N/A | Não | N/A | PK | N/A | Não |

## Filme
| Nome | Descrição | Tipo | Tamanho | Nulo | Regra (check) | Chave | Default | Unique |
|------|------------|------|----------|------|----------------|--------|----------|---------|
| ID_Filme | Armazena o código do filme. | int | N/A | Não | N/A | PK | N/A | Não |
| titulo | Armazena o título do filme. | varchar | 25 | Não | N/A | N/A | N/A | Não |
| duracao | Armazena a duração do filme. | time | N/A | Não | N/A | N/A | N/A | Não |
| cartaz | Armazena a imagem do cartaz. | file | N/A | Não | N/A | N/A | N/A | Não |
| sinopse | Armazena a sinopse do filme. | varchar | 150 | Não | N/A | N/A | N/A | Não |
| genero | Armazena o gênero do filme. | varchar | 10 | Não | N/A | N/A | N/A | Não |
| classificacao | Armazena a classificação indicativa. | int | 2 | Não | N/A | N/A | N/A | Não |
| sessoes | Armazena todas as sessões que exibirão o filme. | int | N/A | Não | CHECK(sessoes IN (Sessao)) | N/A | N/A | Não |

## Sala
| Nome | Descrição | Tipo | Tamanho | Nulo | Regra (check) | Chave | Default | Unique |
|------|------------|------|----------|------|----------------|--------|----------|---------|
| ID_Sala | Armazena o código da sala. | int | N/A | Não | N/A | PK | N/A | Não |
| total_filas | Armazena a quantidade total de filas. | int | N/A | Não | N/A | N/A | N/A | Não |
| total_poltronas | Armazena a quantidade total de poltronas. | int | N/A | Não | N/A | N/A | N/A | Não |
| situacao | Armazena a situação da sala. | varchar | 10 | Não | CHECK(situacao IN ('Livre', 'Lotada')) | N/A | "Livre" | Não |

***
# Normalização

A conceituação do banco de dados foi documentada e normalizada nas seguintes fases abaixo:

## 1FN - 1° Fase de Normalização

A primeira versão do DER foi constituída por várias entidades e relações.

<img width="1503" height="903" alt="DER_Cinema1" src="https://github.com/user-attachments/assets/51610ee8-f389-4623-ae0a-699da140b8d9" />

## 2FN - 2° Fase de Normalização

Em seguida, desconsideramos algumas entidades e chegamos no seguinte resultado. Porém, ainda havia brechas para efetuar mais uma Normalização.

<img width="1361" height="1015" alt="DER_Cinema4 drawio" src="https://github.com/user-attachments/assets/a3f5082f-12d1-40c3-af94-9d5b4535088b" />

## 3FN - 3° Fase de Normalização

Após debates em conjunto com a equipe, conseguimos chegar ao seguinte DER normalizado.

<img width="1361" height="925" alt="DER_Cinema" src="https://github.com/user-attachments/assets/fa15c3d0-8ed9-4d7f-a8db-c8c0e57928b9" />

## DER Provisório

Após debates em conjunto com a equipe, eliminamos a entidade Pagamento e alocamos o pagamento para o Front-end.

<img width="1610" height="702" alt="Banco de Dados" src="https://github.com/user-attachments/assets/54088752-b41c-4d56-8e27-2b1a8a4bc062" />

## Modelo Final do DER

Após revisões finais, este DER foi considerado como modelo final.

<img width="1152" height="560" alt="DER Final" src="https://github.com/user-attachments/assets/03424e57-3ed5-47be-9da0-99e0a8a86874" />