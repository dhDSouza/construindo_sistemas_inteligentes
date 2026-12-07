# **Atividade de Revisão – Listas e Dicionários em Python**

## **🎮 GameStore – Análise de Dados de Vendas**

### **1. Contextualização**

A GameStore é uma loja especializada na comercialização de jogos eletrônicos. A empresa deseja analisar seus registros de vendas para compreender melhor o desempenho de seus produtos.

Como desenvolvedores, vocês deverão criar um programa em Python capaz de consultar, filtrar e analisar essas informações.

### **2. Objetivos**

- Revisar a utilização de listas e dicionários;
- Manipular chaves e valores;
- Utilizar estruturas de repetição e condicionais;
- Filtrar conjuntos de dados;
- Calcular indicadores a partir dos registros.

## **3. Revisando dicionários**

### **3.1. O que é um dicionário?**

Um dicionário (`dict`) é uma estrutura de dados do Python que permite armazenar informações utilizando pares de **chave e valor**.

Diferentemente das listas, nas quais acessamos os elementos através de índices numéricos, nos dicionários acessamos os valores através de suas respectivas chaves.

```python
jogo = {    
    "nome": "Elden Ring",    
    "categoria": "RPG",    
    "preco": 249.90
}
```

Nesse exemplo, `nome`, `categoria` e `preco` são as chaves do dicionário.

### **3.2. Acessando informações**

Para acessar um valor, basta informar sua chave entre colchetes.

```python
print(jogo["nome"])
print(jogo["preco"])
```

**Saída:**

```python
Elden Ring
249.9
```

### **3.3. Adicionando, alterando e removendo informações**

```python
# Adicionando uma nova informação
jogo["quantidade"] = 5

# Alterando uma informação existente
jogo["preco"] = 199.90

# Removendo uma informação
del jogo["categoria"]
print(jogo)
```

Caso a chave informada já exista, seu valor será atualizado. Caso contrário, uma nova chave será adicionada.

### **3.4. Principais métodos dos dicionários**

| Método       | Descrição                            |
| ------------ | ------------------------------------ |
| `keys()`     | Retorna todas as chaves              |
| `values()`   | Retorna todos os valores             |
| `items()`    | Retorna os pares de chave e valor    |
| `get(chave)` | Consulta um valor através da chave   |
| `pop(chave)` | Remove uma chave e retorna seu valor |
| `clear()`    | Remove todas as informações          |

Também podemos utilizar uma estrutura de repetição para percorrer um dicionário:

```python
for chave, valor in jogo.items():    
    print(chave, valor)
```

### **3.5. Listas de dicionários**

Podemos armazenar diversos dicionários dentro de uma lista. Essa estrutura é bastante utilizada no desenvolvimento de sistemas, APIs e análise de dados.

```python
alunos = [    
    {"nome": "Arthur", "nota": 8.5},    
    {"nome": "Maria", "nota": 9.0},    
    {"nome": "Pedro", "nota": 6.5}
]
```

Podemos representar essa estrutura como uma tabela:

| Índice | nome   | nota |
| ------ | ------ | ---- |
| 0      | Arthur | 8.5  |
| 1      | Maria  | 9.0  |
| 2      | Pedro  | 6.5  |

Cada dicionário representa uma linha, enquanto suas chaves representam as colunas.

Para acessar uma informação específica, utilizamos o índice da lista seguido da chave do dicionário.

```python
print(alunos[0]["nome"])
print(alunos[1]["nota"])
```

Para percorrer todos os registros:

```python
for aluno in alunos:    
    print(aluno["nome"], aluno["nota"])
```

Essa organização é semelhante à estrutura de um **DataFrame do Pandas**, conteúdo que estamos estudando nas últimas aulas.

## **4. Atividade prática**

### **Base de dados**

Crie um arquivo chamado `gamestore.py` e utilize a seguinte lista de dicionários para resolver os exercícios:

```python
vendas = [    
    {"jogo": "Elden Ring", "categoria": "RPG", "quantidade": 5, "preco": 249.90},
    {"jogo": "Minecraft", "categoria": "Sandbox", "quantidade": 12, "preco": 99.90},
    {"jogo": "Resident Evil 4", "categoria": "Terror", "quantidade": 4, "preco": 199.90},
    {"jogo": "Baldur's Gate 3", "categoria": "RPG", "quantidade": 7, "preco": 199.90},
    {"jogo": "EA Sports FC", "categoria": "Esporte", "quantidade": 8, "preco": 299.90},
    {"jogo": "Terraria", "categoria": "Sandbox", "quantidade": 15, "preco": 29.90},
    {"jogo": "Dark Souls III", "categoria": "RPG", "quantidade": 3, "preco": 159.90},
    {"jogo": "Silent Hill 2", "categoria": "Terror", "quantidade": 6, "preco": 249.90},
    {"jogo": "Stardew Valley", "categoria": "Simulacao", "quantidade": 10, "preco": 24.90},
    {"jogo": "Cyberpunk 2077", "categoria": "RPG", "quantidade": 9, "preco": 199.90},
    {"jogo": "Forza Horizon 5", "categoria": "Corrida", "quantidade": 4, "preco": 249.90},
    {"jogo": "Hades", "categoria": "Roguelike", "quantidade": 11, "preco": 73.90}
]
```

Cada dicionário representa um registro de vendas.

| Chave        | Descrição                       | Tipo    |
| ------------ | ------------------------------- | ------- |
| `jogo`       | Nome do jogo                    | `str`   |
| `categoria`  | Categoria do jogo               | `str`   |
| `quantidade` | Quantidade de unidades vendidas | `int`   |
| `preco`      | Preço unitário do jogo          | `float` |

Os dados apresentados são fictícios.

### **Exercício 01 – Explorando e manipulando os dados**

Utilizando a lista de dicionários fornecida, realize as seguintes operações:

- Exiba a quantidade de registros existentes;
- Exiba o nome e o preço do primeiro jogo;
- Adicione um novo jogo de sua escolha à lista;
- Altere o preço do Minecraft para R$ 89,90;
- Crie uma nova lista contendo somente os nomes dos jogos cadastrados.

Todas as alterações deverão ser realizadas através do código, sem modificar manualmente a lista fornecida.

Utilize os dados atualizados nos próximos exercícios.

### **Exercício 02 – Filtrando informações**

A GameStore deseja realizar algumas consultas em seus registros.

Crie uma nova lista para cada uma das seguintes consultas:

- Jogos pertencentes à categoria RPG;
- Jogos com preço inferior a R$ 100,00;
- Jogos que venderam pelo menos 10 unidades;
- Jogos da categoria RPG com preço superior a R$ 180,00.

Cada lista deverá armazenar os dicionários completos que atendam às respectivas condições.

Apresente os resultados de maneira organizada.

**Atenção:** a lista original não deverá ser modificada durante a filtragem.

### **Exercício 03 – Calculando o faturamento**

Para descobrir quanto cada jogo gerou em vendas, utilize a seguinte fórmula:

_`Faturamento = Quantidade * Preço`_


Percorra a lista de dicionários e adicione uma nova chave chamada `faturamento` em cada registro.

**Exemplo de um registro atualizado:**

```python
{    
    "jogo": "Elden Ring",    
    "categoria": "RPG",    
    "quantidade": 5,    
    "preco": 249.90,    
    "faturamento": 1249.50
}
```

Após realizar essa operação, apresente todos os jogos e seus respectivos faturamentos.

### **Exercício 04 – Relatório de vendas**

Utilizando os dados dos exercícios anteriores, desenvolva um relatório contendo os seguintes indicadores:

- Total de unidades vendidas;
- Média de unidades vendidas por jogo;
- Faturamento total da loja;
- Faturamento médio por registro;
- Nome do jogo mais vendido;
- Nome do jogo que gerou maior faturamento.

Armazene os resultados em um novo dicionário chamado `relatorio`.

**Estrutura esperada:**

```python
relatorio = {    
    "total_unidades": 0,    
    "media_unidades": 0,    
    "faturamento_total": 0,    
    "faturamento_medio": 0,    
    "jogo_mais_vendido": "",    
    "jogo_maior_faturamento": ""
}
```

Os valores deverão ser calculados automaticamente pelo programa.

Após gerar o relatório, responda em um comentário no código:

**O jogo mais vendido também foi o jogo que gerou maior faturamento? Por que esses resultados podem ser diferentes?**

## **5. Desafio extra – Consulta por categoria**

*Exercício opcional.*

Desenvolva uma consulta que permita ao usuário informar uma categoria através do `input()`.

O programa deverá apresentar:

- Todos os jogos pertencentes à categoria informada;
- Total de unidades vendidas nessa categoria;
- Faturamento total dessa categoria.

Caso nenhum jogo seja encontrado, apresente uma mensagem informando o usuário.

## **6. Requisitos e entrega**

- A atividade poderá ser realizada individualmente ou em duplas;
- Utilize exclusivamente Python;
- Não utilize Pandas, NumPy ou outras bibliotecas externas;
- É permitido utilizar funções e métodos nativos do Python;
- Os resultados deverão ser calculados automaticamente;
- Identifique cada exercício através de comentários;
- Entregue o arquivo `gamestore.py` ao final da aula.
