# 🏥 Prova Prática de Java – Orientação a Objetos

## 📚 Objetivo

Este repositório contém a **prova prática de Java** voltada para **orientação a objetos (POO)**.  
O objetivo é aplicar os conceitos aprendidos em sala, incluindo:

- 🏛️ **Herança**  
- 🔒 **Encapsulamento**  
- 🔄 **Polimorfismo**  
- 🧩 **Estruturas básicas de decisão e repetição**  

Implementar classes seguindo o enunciado abaixo.

---

## 📝 Enunciado da Questão

Você deve criar um sistema simples para **gerenciar pacientes em um hospital**. O exercício deve colocar em prática todos os **pilares da orientação a objetos**, além de estruturas básicas de **condicional** e **repetição**.

### 1️⃣ Classe Mãe: `Paciente`

- **Atributos privados:**
  - `nome` (String)  
  - `idade` (int)  
  - `historicoMedico` (ArrayList<String>)  

- **Métodos públicos:**
  - `adicionarHistorico(String registro)` → adiciona um registro ao histórico  
  - `mostrarHistorico()` → exibe todo o histórico do paciente  

- **Construtor:** Inicializa `nome` e `idade`.

---

### 2️⃣ Classe Filha: `PacienteInternado`

- **Herda de `Paciente`**
- **Atributos privados adicionais:**
  - `numeroLeito` (int)  
  - `diasInternacao` (int)  

- **Métodos:**
  - `aumentarDias(int dias)` → aumenta os dias de internação, **não podendo ultrapassar 30 dias** (usar condicional)  
  - `mostrarInfo()` → exibe todas as informações do paciente, incluindo histórico e dias de internação  

- **Construtor:** Inicializa todos os atributos da classe pai e os adicionais.

---

### 3️⃣ Classe Principal: `Hospital`

- Criar **um objeto da classe `PacienteInternado`**  
- Adicionar **vários registros de histórico** usando `adicionarHistorico`  
- Aumentar dias de internação usando `aumentarDias`  
- Usar **um laço de repetição** para simular registros de observação diários (ex.: adicionar “Paciente está estável” ou com alguma condição, ex: "Paciente teve febre")  
- Exibir todas as informações completas do paciente com `mostrarInfo`

---

## ✅ Requisitos obrigatórios de POO

- 🔒 **Encapsulamento:** todos os atributos privados e acessados via métodos públicos.  
- 🏛️ **Herança:** `PacienteInternado` herda de `Paciente`.  
- 🔄 **Polimorfismo:** sobrescrever métodos quando necessário (`mostrarInfo`).  
- 🧩 **Estruturas básicas:** condicional para limitar dias de internação e laço de repetição para adicionar observações.

---

## 📌 Exemplo de saída esperada

Nome: Harry
Idade: 45
Leito: 12
Dias de internação: 5
Histórico:
- Paciente está estável
- Paciente está estável
- Paciente está estável
- Paciente teve febre
- Paciente está estável
- Paciente está estável
