# README - Troca de Telas

## 📱 Sobre o Projeto

O projeto **Troca de Telas** é uma aplicação Android desenvolvida em Java com o objetivo de demonstrar a navegação entre múltiplas telas utilizando `Activity` e `Intent`.

A aplicação possui duas telas:

* Tela Principal
* Segunda Tela

O usuário pode navegar entre elas através de botões.

---

## 🎯 Objetivos do Projeto

* Trabalhar com múltiplas telas no Android
* Utilizar `ConstraintLayout`
* Navegar entre Activities usando `Intent`
* Trabalhar com eventos de clique em botões

---

## 🛠️ Tecnologias Utilizadas

* Java
* Android Studio
* XML
* ConstraintLayout

---

## 📂 Estrutura do Projeto

```plaintext id="3b49su"
app
 ├── java
 │    └── br.ulbra.trocadetelas
 │           ├── MainActivity.java
 │           └── Tela2Activity.java
 │
 └── res
      └── layout
             ├── activity_main.xml
             └── activity_tela2.xml
```

---

## 📄 Funcionalidades

### ✅ Tela Principal

* Exibe um título
* Possui botão para abrir a segunda tela

### ✅ Segunda Tela

* Exibe uma mensagem
* Possui botão para voltar à tela principal

---

## 💻 Conceitos Utilizados

### Intent

Utilizada para abrir uma nova tela no Android.

Exemplo:

```java id="wkndsv"
Intent intent = new Intent(
        MainActivity.this,
        Tela2Activity.class
);
```

---

### startActivity()

Responsável por iniciar uma nova Activity.

```java id="ceok2s"
startActivity(intent);
```

---

### finish()

Encerra a tela atual e retorna para a anterior.

```java id="iwfkhn"
finish();
```

---

## 🚀 Resultado da Aplicação

O usuário consegue:

* Abrir a segunda tela
* Retornar para a tela principal
* Entender como funciona navegação entre telas no Android

---

## 👨‍💻 Autor

Projeto desenvolvido para fins de aprendizado em Desenvolvimento Mobile Android.
