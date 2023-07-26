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


### 14 Atv 16 -raizes equação

import kotlin.math.*

import kotlin.math.*

     import kotlin.math.*

fun main() {
  println("Calculo das raizes de uma equação do segundo grau")
  println("ax²+ bx + c = 0")
  println("Digite o coeficiente de a: ")
  var num1 = readLine()!!
  println("Digite o coeficiente de b: ")
  var num2 = readLine()!!
  println("Digite o coeficiente de c: ")
  var num3 = readLine()!!
  println("Voce digitou a: " + num1 + ",b: " + num2 + ",c: " + num3)
  var a = num1.toDouble()
  var b = num2.toDouble()
  var c = num3.toDouble()

  println("numeros do tipo Double->a: " + a + ",b: " + b + ",c: " + c)
  var delta = b * b - (4 * a * c)
  println("O delta é: " + delta)
  var raizdelta = sqrt(delta)
  println("A raiz de delta é: " + raizdelta)
  var x1 = (-b + raizdelta) / (2 * a)
  println("x1: " + x1)
  var x2 = (-b - raizdelta) / (2 * a)
  println("x2: " + x2)
}
import kotlin.math.*

     fun main() {
       println("Calculo das raizes de uma equação do segundo grau")
       println("ax²+ bx + c = 0")
       println("Digite o coeficiente de a: ")
       var num1 = readLine()!!
       println("Digite o coeficiente de b: ")
       var num2 = readLine()!!
       println("Digite o coeficiente de c: ")
       var num3 = readLine()!!
       println("Voce digitou a: " + num1 + ",b: " + num2 + ",c: " + num3)
       var a = num1.toDouble()
       var b = num2.toDouble()
       var c = num3.toDouble()

       println("numeros do tipo Double->a: " + a + ",b: " + b + ",c: " + c)
       var delta = b * b - (4 * a * c)
       println("O delta é: " + delta)
       var raizdelta = sqrt(delta)
       println("A raiz de delta é: " + raizdelta)
       var x1 = (-b + raizdelta) / (2 * a)
       println("x1: " + x1)
       var x2 = (-b - raizdelta) / (2 * a)
       println("x2: " + x2)

### Atv 18 = https://github.com/amanda2363/yea/blob/main/main%20(3).kt




