# Estrutura-WHILE# 🔐 Sistema de Segurança com Bloqueio - Cyber-SENAI

Projeto desenvolvido como atividade prática (Aula 10.2) com foco em lógica de programação utilizando **JavaScript**, **HTML** e **CSS**.

## 📌 Descrição

Este sistema simula um terminal de alta segurança da empresa **Cyber-SENAI**, onde o usuário possui apenas **3 tentativas** para acertar login e senha.

Caso exceda o número de tentativas, o sistema é automaticamente bloqueado.

---

## 🎯 Objetivo

Aplicar conceitos de:
- Estruturas de repetição (`do...while`)
- Condicionais
- Manipulação do DOM
- Validação de login

---

## ⚙️ Funcionalidades

- ✅ Sistema de login com usuário e senha
- 🔢 Contador de tentativas (3 chances)
- ❌ Mensagem de erro ao falhar
- 🔒 Bloqueio automático após 3 erros
- ✅ Mensagem de sucesso ao autenticar
- 📊 Atualização de status em tempo real

---

## 👥 Base de Dados

O sistema possui um array com **10 usuários cadastrados**:

```js
const usuarios = [
  {login: "admin", senha: "cyber123"},
  {login: "seguranca1", senha: "senai2024"},
  ...
];
