# 🐔 ChickenDB

![Logo](docs/screenshots/logo.png)

**Desenvolvedores:**

- Matheus Cruz
- Rudinei Kuznier

O **ChickenDB** é um **Sistema de Gerenciamento de Banco de Dados (SGBD) simplificado**, desenvolvido em **Java**, como parte da disciplina _Introdução a Banco de Dados_.  
Seu objetivo é oferecer uma interface intuitiva para **visualização, consulta e exportação de dados**, integrando-se diretamente aos principais SGBDs relacionais: **MySQL** e **PostgreSQL**.

---

## ✨ Funcionalidades

- 📂 **Navegação em árvore** para explorar bancos de dados, tabelas e colunas.
- 🔎 **Execução de queries SQL** diretamente pela interface.
- 📊 **Visualização tabular** dos resultados de consultas.
- 📤 **Exportação de consultas** realizadas para análise externa.
- 🔌 **Integração via JDBC** com suporte a:
  - MySQL
  - PostgreSQL

---

## 🖥️ Interface

### 🔑 Tela de Conexão

Permite criar novas conexões informando usuário, senha e tipo de servidor.  
![Nova Conexão](docs/screenshots/novaconexao.png)

---

### 🏠 Tela Principal

Exibe o logotipo e a lista de conexões já cadastradas.  
![Tela Principal](docs/screenshots/principal.png)

---

### 📋 Consulta de Dados

É possível executar queries SQL e visualizar resultados em forma de tabela.  
![Consulta Employees](docs/screenshots/consulta_employees.png)

---

### 📑 Exibição de Registros

Controle sobre o número de linhas exibidas (10, 100, etc.).  
![100 Registros](docs/screenshots/100registros.png)

---

## ⚙️ Tecnologias Utilizadas

- ☕ **Java**
- 🗄️ **JDBC (Java Database Connectivity)**
- 🐬 **MySQL**
- 🐘 **PostgreSQL**

---

## 🚀 Como Executar

1. Clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/ChickenDB.git
   cd ChickenDB
   ```

javac -cp ".:mysql-connector-java.jar:postgresql.jar" -d bin src/\*_/_.java

java -cp "bin:mysql-connector-java.jar:postgresql.jar" Main

📜 Licença

Este projeto foi desenvolvido como parte da disciplina de Introdução a Banco de Dados e é de uso educacional.

© 2024 ChickenDB
