# Singular — Mini-Loja de Cuidados Pessoais

Projeto final desenvolvido para a disciplina de **Programação Web** do curso de **Análise e Desenvolvimento de Sistemas** (Claretiano — Centro Universitário), utilizando **HTML5**, **CSS3** (com paleta `#083c51`, `#a28f6a`, `#3f7d8c` e `#e5e200`), **Bootstrap 5**, **JavaScript**, **PHP (PDO + MySQL)** em ambiente **XAMPP** e documentação de arquitetura em **`SAD.md`**.

## Como executar localmente (XAMPP)

1. Copie a pasta do projeto para `C:\xampp\htdocs\singular-mini-loja`.
2. Inicie o **Apache** e o **MySQL** no painel do **XAMPP**.
3. Abra o `phpMyAdmin` (`http://localhost/phpmyadmin`), execute o script **`db/schema.sql`** para criar a base de dados `singular_loja` e as tabelas iniciais.
4. Aceda a `http://localhost/singular-mini-loja/` no navegador.

## Documentação de arquitetura

A especificação completa da arquitetura do sistema encontra-se em **[SAD.md](./SAD.md)**.

## Estrutura do projeto

```text
singular-mini-loja/
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── img/
│   │   ├── images (1).jpg
│   │   ├── images (2).jpg
│   │   ├── images (3).jpg
│   │   ├── images.jpg
│   │   └── logo.jpg
│   └── js/
│       └── script.js
├── config/
│   └── database.php
├── db/
│   └── schema.sql
├── includes/
│   ├── footer.php
│   └── header.php
├── contato.php
├── index.php
├── login.php
├── logout.php
├── produtos.php
├── README.md
├── SAD.md
└── usuarios.php
