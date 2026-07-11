# 🔁 Python — Laço While, Break e Continue

Repositório com exercícios de **lógica de programação em Python**, desenvolvidos para praticar o laço de repetição `while`, as instruções `break` e `continue`, contadores, acumuladores e validações.

O projeto reúne exemplos progressivos que demonstram como repetir instruções enquanto uma condição for verdadeira.

## 📖 Sobre o Projeto

Este repositório foi criado para estudar estruturas de repetição em Python.

As atividades trabalham situações como:

* Contagem de números;
* Interrupção de repetições;
* Salto de determinadas execuções;
* Exibição de números ímpares;
* Cadastro de produtos;
* Soma de valores;
* Controle de limites;
* Validação de senha.

A atividade executada atualmente solicita uma senha até que o valor correto seja informado.

## 🎯 Objetivos

Este projeto foi desenvolvido com os seguintes objetivos:

* Compreender o funcionamento do laço `while`;
* Criar repetições condicionais;
* Utilizar contadores;
* Atualizar variáveis dentro de laços;
* Interromper uma repetição com `break`;
* Ignorar uma execução com `continue`;
* Criar laços infinitos controlados;
* Trabalhar com entrada de dados;
* Validar informações digitadas;
* Utilizar acumuladores;
* Aplicar estruturas condicionais;
* Fortalecer os fundamentos da lógica de programação.

## 📚 Exercícios Desenvolvidos

### 1. Contagem com Interrupção

O programa realiza uma contagem e utiliza `break` para encerrar o laço antes do limite final.

Exemplo:

```python
contador = 1

while contador <= 10:
    print(contador)

    if contador == 5:
        break

    contador += 1
```

### 2. Validação de Senha

O programa solicita uma senha repetidamente até que o usuário informe o valor correto.

```python
while True:
    senha = input("Digite a senha: ")

    if senha == "1234":
        print("Acesso liberado.")
        break

    print("Senha incorreta.")
```

### 3. Uso do Continue

O `continue` é utilizado para ignorar uma determinada execução do laço.

```python
numero = 1

while numero <= 5:
    if numero == 2:
        numero += 1
        continue

    print(numero)
    numero += 1
```

Nesse exemplo, o número 2 não é exibido.

### 4. Contagem até Determinado Número

O exercício apresenta números em sequência e interrompe a repetição ao alcançar um valor definido.

### 5. Exclusão de um Número da Contagem

O programa utiliza `continue` para não exibir um número específico durante a contagem.

### 6. Números Ímpares

O programa percorre números até determinado limite, ignora os números pares e encerra a repetição antes de chegar ao final.

A identificação dos números pares utiliza:

```python
numero % 2 == 0
```

### 7. Cadastro de Produtos

O usuário pode cadastrar produtos continuamente.

O programa é encerrado quando a palavra `fim` é informada.

```python
while True:
    produto = input("Digite o nome do produto: ")

    if produto == "fim":
        print("Cadastro finalizado.")
        break

    print("Produto cadastrado:", produto)
```

### 8. Soma até um Limite

O programa recebe números e soma os valores até que o total alcance um limite definido.

Esse exercício utiliza uma variável acumuladora:

```python
soma += numero
```

### 9. Sistema de Acesso

A atividade principal solicita uma senha até que o usuário informe:

```text
teste
```

Quando a senha está correta, o sistema exibe:

```text
Acesso liberado
```

Caso contrário, informa que a senha está incorreta.

## 🛠️ Tecnologias Utilizadas

* Python;
* Visual Studio Code;
* Git;
* GitHub.

## 📂 Estrutura do Projeto

```text
python-laco-while-break-continue/
├── while/
│   └── index.py
└── README.md
```

## 🚀 Como Executar

### 1. Clone o repositório

```bash
git clone https://github.com/ewertonmartinslopes/python-laco-while-break-continue.git
```

### 2. Acesse a pasta

```bash
cd python-laco-while-break-continue
```

### 3. Entre na pasta do exercício

```bash
cd while
```

### 4. Execute o programa

```bash
python index.py
```

Em alguns sistemas:

```bash
python3 index.py
```

## 📚 Conceitos Praticados

Durante o desenvolvimento foram utilizados:

* Variáveis;
* Contadores;
* Acumuladores;
* Laço `while`;
* Laço infinito com `while True`;
* Estruturas condicionais;
* `break`;
* `continue`;
* Entrada de dados;
* Conversão para números inteiros;
* Operadores de comparação;
* Operadores aritméticos;
* Operador de módulo;
* Validação de senha;
* Controle do fluxo de execução.

## 💡 Aprendizados

Este projeto ajudou a compreender como utilizar o laço `while` quando a quantidade de repetições não é conhecida antecipadamente.

Também foi possível praticar a diferença entre:

* `break`, que encerra completamente o laço;
* `continue`, que ignora apenas a execução atual e retorna ao início da repetição.

Esses conceitos são importantes para o desenvolvimento de menus, sistemas de login, cadastros contínuos e validações de entrada.

## ⚠️ Observação

Vários exercícios permanecem comentados no arquivo para que apenas uma atividade seja executada por vez.

Para testar outro exercício, é necessário remover os comentários daquele trecho ou organizar cada atividade em um arquivo separado.

## 🔮 Melhorias Futuras

O projeto poderá receber:

* Separação de cada exercício em um arquivo;
* Menu para escolher a atividade;
* Uso de funções;
* Tratamento de erros;
* Limite de tentativas de senha;
* Ocultação da senha digitada;
* Comparação sem diferenciar maiúsculas;
* Validação de números;
* Histórico de produtos cadastrados;
* Sistema interativo com várias opções;
* Testes automatizados;
* Melhor organização das pastas.

## 📌 Finalidade

Este projeto foi desenvolvido como parte das atividades do curso **Técnico em Desenvolvimento de Sistemas**.

O repositório integra meu portfólio e registra minha evolução em Python, estruturas de repetição e lógica de programação.

## 👨‍💻 Autor

**Ewerton Martins Lopes**

Estudante do curso Técnico em Desenvolvimento de Sistemas e desenvolvedor Full Stack em formação.
