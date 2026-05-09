# 📘 Roteiro de Estudos: Ruby e Programação Orientada a Objetos

Este roteiro transforma a lista de exercícios em um plano de estudos prático para aprender Ruby de forma gradual.

## Como usar este roteiro
- Estude os tópicos na ordem sugerida.
- Faça cada exercício em Ruby puro antes de seguir para o próximo.
- Revise o código e refatore após concluir cada etapa.
- Use o terminal (`ruby`, `irb`) para testar pequenos trechos e reforçar o aprendizado.

---

## Objetivos do curso
- Construir lógica básica em Ruby
- Praticar entrada, saída e estruturas de controle
- Trabalhar com arrays e hashes
- Entender classes, atributos e métodos
- Aplicar conceitos de encapsulamento e responsabilidade única

---

## Plano de estudo recomendado
- Dia 1: Módulo 1 — exercícios 1 a 3
- Dia 2: Módulo 2 — exercícios 4 a 7
- Dia 3: Módulo 2 — exercícios 8 a 12
- Dia 4: Módulo 2 — exercícios 13 a 17
- Dia 5: Módulos 3 e 4 — exercícios 18 a 22
- Dia 6: Módulo 4 — exercícios 23 a 25
- Dia 7: Módulo 5 — exercícios 26 a 28
- Dia 8: Projeto final e revisão

### Estimativa de tempo por exercício
- Exercícios básicos: 20 a 40 minutos
- Exercícios com estruturas de controle e coleções: 30 a 50 minutos
- Exercícios de classes e OOP: 40 a 70 minutos
- Projeto final: 1 a 2 horas

---

# 🟢 Módulo 1 — Fundamentos do Ruby

Foco: sintaxe básica, entrada/saída, operações simples e uso do `irb`.

### Tempo sugerido: 2 a 3 horas

#### Exercício 1 — Hello Ruby
- Crie um programa que exiba uma mensagem de boas-vindas personalizada.
- Primeiro, use uma mensagem fixa.
- Depois, peça o nome do usuário e exiba a saudação com interpolação.

#### Exercício 2 — Calculadora de Idade
- Leia o nome e o ano de nascimento do usuário.
- Calcule a idade aproximada e mostre o resultado.
- Aprenda a converter entrada de texto para números.

#### Exercício 3 — Testes no IRB
- Abra `irb` e pratique:
  - operações matemáticas
  - comparações lógicas
  - interpolação de strings
- Anote quais expressões funcionam como esperado.

---

# 🔵 Módulo 2 — Lógica e Estruturas de Dados

Foco: condicionais, loops, arrays, hashes e menus interativos.

### Tempo sugerido: 4 a 5 horas

#### Exercício 4 — Conversor de Temperatura
- Construa conversões entre Celsius e Fahrenheit.
- Permita que o usuário escolha o tipo de conversão.

#### Exercício 5 — Simulador de Salário
- Receba salário base e percentual de bônus.
- Calcule e exiba o salário final.
- Pratique formatação de números e mensagens.

#### Exercício 6 — Gerador de Crachá
- Solicite nome e cargo.
- Exiba o crachá em formato organizado.
- Trabalhe com strings e alinhamento simples no terminal.

#### Exercício 7 — Calculadora Simples
- Implemente soma, subtração, multiplicação e divisão.
- Crie um menu de opções no terminal.
- Use condicionais para escolher a operação.

#### Exercício 8 — Sistema de Aprovação
- Receba três notas e calcule a média.
- Exiba se o aluno está:
  - Aprovado
  - Em recuperação
  - Reprovado
- Defina as regras de aprovação claramente.

#### Exercício 9 — Validador de Senha
- Defina uma senha fixa.
- Permita até três tentativas.
- Mostre sucesso ou bloqueio ao finalizar.

#### Exercício 10 — Tabuada
- Receba um número do usuário.
- Exiba a tabuada de 1 a 10.
- Pratique loops e repetição.

#### Exercício 11 — Adivinhe o Número
- Gere um número aleatório.
- Permita que o usuário tente adivinhar.
- Informe se o palpite é maior ou menor.
- Trabalhe com `rand` e lógica de repetição.

#### Exercício 12 — Lista de Compras
- Crie um gerenciador simples de lista.
- Permita adicionar, remover e listar itens.
- Construa um menu interativo com repetição.

#### Exercício 13 — Média da Turma
- Armazene cinco notas em um array.
- Calcule a média, maior e menor nota.
- Use iteração para percorrer elementos.

#### Exercício 14 — Cadastro com Hash
- Crie um cadastro com nome, idade e cidade.
- Armazene os valores em um hash.
- Exiba os dados formatados de forma legível.

#### Exercício 15 — Agenda Telefônica
- Armazene contatos usando um hash (`nome => telefone`).
- Permita adicionar e listar contatos.
- Pense na melhor forma de organizar os dados.

#### Exercício 16 — Contagem Regressiva
- Crie um contador que vai de 10 a 0.
- Exiba uma mensagem ao final.
- Use loops simples e tempo de espera opcional.

#### Exercício 17 — Multiplicando Arrays
- Receba um array de números.
- Retorne um novo array com os valores dobrados.
- Pratique `map` ou loops tradicionais.

---

# 🟣 Módulo 3 — Programação Orientada a Objetos

Foco: classes, objetos, encapsulamento e métodos.

### Tempo sugerido: 3 a 4 horas

#### Exercício 18 — Classe Pessoa
- Crie a classe `Pessoa` com atributos `nome` e `idade`.
- Adicione um método que apresente a pessoa.
- Teste a classe criando instâncias diferentes.

#### Exercício 19 — Conta Bancária
- Crie a classe `ContaBancaria` com saldo privado.
- Implemente métodos para:
  - depositar
  - sacar
  - consultar saldo
- Garanta que o saldo não fique negativo.
- Reflita sobre responsabilidade de cada método.

---

# 🔴 Módulo 4 — Ruby Avançado e POO Aplicada

Foco: herança, mixins, polimorfismo, módulos e contagem de objetos.

### Tempo sugerido: 3 a 4 horas

#### Exercício 20 — Classe Produto
- Crie a classe `Produto` com `nome` e `preco`.
- Use o construtor `initialize`.
- Adicione um método para exibir os detalhes do produto.

#### Exercício 21 — Herança de Funcionários
- Crie a classe base `Funcionario`.
- Crie classes filhas `Gerente` e `Estagiario`.
- Aplique regras diferentes de cálculo de bônus para cada tipo.
- Pratique especialização de comportamento.

#### Exercício 22 — Veículos com Override
- Crie a classe `Veiculo`.
- Crie a classe `Carro` que herda de `Veiculo`.
- Sobrescreva um método e use `super` quando necessário.
- Veja como adaptar comportamento em subclasses.

#### Exercício 23 — Contador de Objetos
- Crie uma classe que conta quantas instâncias foram criadas.
- Use variável de classe para armazenar o total.
- Exiba o total de objetos no final.

#### Exercício 24 — Módulos e Mixins
- Crie um módulo com um método reutilizável.
- Inclua o módulo em uma classe.
- Entenda como compartilhar comportamento sem herança direta.

#### Exercício 25 — Polimorfismo
- Crie várias classes de animais.
- Todas devem responder ao método `falar`.
- Crie um método que recebe qualquer animal e chama `falar`.
- Pratique interface comum entre classes diferentes.

---

# 🟠 Módulo 5 — Ruby no Mundo Real

Foco: persistência simples, scripts de terminal e bibliotecas externas.

### Tempo sugerido: 3 horas

#### Exercício 26 — Manipulação de Arquivos
- Salve texto em um arquivo.
- Leia o conteúdo de um arquivo.
- Pratique `File.open`, `read` e `write`.
- Use persistência simples para armazenar dados.

#### Exercício 27 — Argumentos via Terminal
- Use `ARGV` para receber parâmetros pelo terminal.
- Receba o nome do usuário e exiba uma saudação personalizada.
- Aprenda a tornar scripts usáveis fora do `irb`.

#### Exercício 28 — Uso de Gems
- Instale e utilize a gem `faker`.
- Gere dados fictícios como nome, email e cidade.
- Aprenda a importar bibliotecas externas em Ruby.

#### Exercício 29 — Projeto Final: Sistema Bancário CLI
- Crie um sistema completo de banco via terminal.
- Combine classes, menus interativos e entrada de usuário.
- Implemente depósitos, saques, consulta de saldo e histórico básico.
- Use este projeto para consolidar tudo o que aprendeu.

---

## Recomendações extras
- Revise cada exercício depois de concluído.
- Refatore o código para deixar mais legível.
- Comente o fluxo do programa onde for necessário.
- Se quiser avançar, transforme alguns exercícios em classes.

## Checklist de estudo
- [ ] Módulo 1 concluído
- [ ] Módulo 2 concluído
- [ ] Módulo 3 concluído
- [ ] Módulo 4 concluído
- [ ] Módulo 5 concluído
- [ ] Revisão e refatoração
- [ ] Experimentar soluções alternativas

> Dica: use este roteiro como base e adapte as estimativas de tempo conforme seu ritmo. O importante é entender os conceitos antes de seguir para o próximo módulo.

---

# 📌 Observação

Estes exercícios são progressivos. Resolva na ordem para melhor aproveitamento do aprendizado.