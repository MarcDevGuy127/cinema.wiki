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
| Usuário | Carrinho | 1:1 |
| Usuário | Ingresso | 1:N |
| Ingresso | Sessão | 1:N |
| Sessão | Filme | 1:1 |
| Sessão | Assento | 1:N |

***

# Dicionário de Dados
Este dicionário visa documentar e listar todos os dados, considerando: as entidades, seus atributos, PKs, FKs e relacionamentos.

## Usuário
| Nome | Descrição | Tipo | Tamanho | Nulo | Regra (check) | Chave | Default | Unique |
|------|------------|------|----------|------|----------------|--------|----------|---------|
| ID | Armazena o ID do cliente. | int | N/A | Não | N/A | PK | N/A | Não |
| cpf | Armazena o cpf do cliente. | int | 11 | Não | N/A | N/A | N/A | Não |
| nome | Armazena o nome do cliente. | varchar | 80 | Não | N/A | N/A | N/A | Não |
| email | Armazena o email do cliente. | varchar | 35 | Não | N/A | N/A | N/A | Não |
| role | Informação que determina se o usuário é Cliente ou Administrador. | varchar | 10 | Não | CHECK (role IN ('CLIENTE', 'ADMIN')) | N/A | 'CLIENTE' | Não |

## Carrinho
| Nome | Descrição | Tipo | Tamanho | Nulo | Regra (check) | Chave | Default | Unique |
|------|------------|------|----------|------|----------------|--------|----------|---------|
| ID | Armazena o código do carrinho de compras. | int | N/A | Não | N/A | PK | N/A | Não |
| usuario | Refencia o usuário na tabela Usuário. | int | N/A | Não | N/A | FK | N/A | Não |
| ingresso | Referencia o código do ingresso na tabela Ingresso. | int | N/A | Não | N/A | FK | N/A | Não |

## Ingresso
| Nome | Descrição | Tipo | Tamanho | Nulo | Regra (check) | Chave | Default | Unique |
|------|------------|------|----------|------|----------------|--------|----------|---------|
| ID | Armazena o código do ingresso. | int | N/A | Não | N/A | PK | N/A | Não |
| sessao | Armazena o número da sessao. | int | N/A | Não | N/A | FK | N/A | Não |
| assento | Armazena o número do assento. | int | N/A | Não | N/A | FK | N/A | Não |

## Sessao
| Nome | Descrição | Tipo | Tamanho | Nulo | Regra (check) | Chave | Default | Unique |
|------|------------|------|----------|------|----------------|--------|----------|---------|
| ID | Armazena o número da sessão. | int | N/A | Não | N/A | PK | N/A | Não |
| data | Armazena a data da sessão. | int | N/A | Não | N/A | N/A | N/A | Não |
| horario | Armazena o horário da sessão. | int | N/A | Não | N/A | N/A | N/A | Não |
| filme | Referencia o filme que será exibido na sessão. | int | N/A | Não | N/A | FK | N/A | Não |

## Filme
| Nome | Descrição | Tipo | Tamanho | Nulo | Regra (check) | Chave | Default | Unique |
|------|------------|------|----------|------|----------------|--------|----------|---------|
| ID | Armazena o código do filme. | int | N/A | Não | N/A | PK | N/A | Não |
| nome | Armazena o título do filme. | varchar | 25 | Não | N/A | N/A | N/A | Não |
| duracao | Armazena a duração do filme. | time | N/A | Não | N/A | N/A | N/A | Não |
| banner | Armazena a imagem do cartaz. | file | N/A | Não | N/A | N/A | N/A | Não |
| sinopse | Armazena a sinopse do filme. | varchar | 150 | Não | N/A | N/A | N/A | Não |
| genero | Armazena o gênero do filme. | varchar | 10 | Não | N/A | N/A | N/A | Não |
| faixa_etaria | Armazena a classificação indicativa. | int | 2 | Não | N/A | N/A | N/A | Não |

## Assento
| Nome | Descrição | Tipo | Tamanho | Nulo | Regra (check) | Chave | Default | Unique |
|------|------------|------|----------|------|----------------|--------|----------|---------|
| ID | Armazena o código do assento. | int | N/A | Não | N/A | PK | N/A | Não |
| numero | Armazena o numero do assento. | int | N/A | Não | N/A | N/A | N/A | Não |
| status | Armazena a situação do assento. | varchar | 10 | Não | CHECK(situacao IN ('Livre', 'Lotada')) | N/A | "Livre" | Não |
| sessao | Armazena o numero da sessão. | int | N/A | Não | N/A | FK | N/A | Não |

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