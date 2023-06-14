# Caderno java

### 1- java - Olá Mundo
` public class Ola {`
   `public static void main(String[] args) {`
     `System.out.println("Olá Mundo");`
   `}`
 `}`

### 2- Variaveis java:https://github.com/amanda2363/yea/blob/main/Main.java

### 3 - Ola Mundo Kotlin e variaveis:https://github.com/amanda2363/yea/blob/main/main.kt

### 4 - Operadores matemáticos Kotlin:https://github.com/amanda2363/yea/blob/main/Somar.kt

### 5 - Condição if else kotlin:https://github.com/amanda2363/yea/blob/main/qual%20e%20a%20sua%20idade.kt

### 6 - Classes em kotlin:https://github.com/amanda2363/yea/blob/main/Carro.kt

### 7 - Classes em java:https://github.com/amanda2363/yea/blob/main/Class.java

### 8 - Metodos Java:https://github.com/amanda2363/yea/blob/main/Main.java

### 9 - Variaveis booleana kotlin:https://github.com/amanda2363/yea/blob/main/funco.kt

### 10 - Funções Kotlin:https://github.com/amanda2363/yea/blob/main/main%20(1).kt

### 11 - Funções kotlin (passando parâmetros e retornando):https://github.com/amanda2363/yea/blob/main/main.kt

### 12 - Classe e metodo kotlin:https://github.com/amanda2363/yea/blob/main/classek2

# 29/05/2023
`fun main() {`
  `print("Qual é seu nome: ")`
  `val nome = readLine()!!`
  `println("Olá " + nome)`
`}`

### 13 - Tutorial Calculadora Kotlin

     fun main(args: Array<String>) {
       println("Qual seu nome?")
       var texto = readLine()!!
       println("Seja bem vindo " + texto)

       println("Digite um numero: ")
       var num1 = readLine()!!
       var numero1 = num1.toInt()
       println("Ok, digite outro numero: ")
       var num2 = readLine()!!
       var numero2 = num2.toInt()
       var soma = numero1 + numero2
       println("A soma é: " + soma)
     }
  
* A função `println()` exibe uma mensagem na tela
Em seguida a função readLine()!! solicita digitação do usuário e grava em uma variável
a calculadora também solicita do usuário para digitar no teclado, mas todo dado digitado pelo usuário é intendido pelo interpretador kotlin como um dado String, ou seja como texto.
É necessário então transformar o dado String para Int (inteiro) usando a função .toInt() como no exemplo num1.toInt()