# Sistema de Validação de Acesso

Projeto simples em Java para praticar lógica de programação.

## 📌 Sobre o projeto

O programa solicita um código de acesso e um nível de permissão, verificando se o usuário pode acessar o sistema.

Regras:
- Código deve ser igual a 2023
- Nível de permissão deve estar entre 1 e 3

Caso alguma condição não seja atendida, o sistema informa o motivo do acesso negado.

## 🛠 Tecnologias utilizadas

- Java
- Scanner (entrada de dados)

## ▶️ Como funciona

1. O usuário digita o código de acesso
2. O usuário informa o nível de permissão
3. O sistema valida os dados
4. Exibe se o acesso foi permitido ou negado, com os motivos

## 💻 Exemplo de execução

Digite o código de acesso: 2023  
Digite o nível de permissão: 2  
Acesso permitido. Bem-vindo ao sistema!

Digite o código de acesso: 1234  
Digite o nível de permissão: 5  
Acesso negado. Motivo(s):  
- Código de acesso incorreto.  
- Nível de permissão inválido.

## 📚 Objetivo

Praticar:

- Estrutura condicional `if/else`
- Operadores lógicos `&&` e `!`
- Comparação com `==`
- Uso de variáveis booleanas
- Entrada de dados com `Scanner`
