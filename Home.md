
***
# Como fazer um "olá mundo" em Java:

* No seu navegador pesquise por "**Replit**";
* Entre no site, e caso não tiver uma conta, crie uma usando a sua do Github;
* Ao criar a conta, você deverá criar um template, pesquisando por "replit/Java";
* Após criar a página, pesquise por "**W3Schools**" e cole esse código na sua página:  
`public class Main { public static void main(String[] args) { System.out.println("olá mundo"); } }`
* Depois clique no botão "**Run**" e a frase "olá mundo" aparecerá no seu console.

# Como fazer um "olá mundo" em Kotlin:

* Faça os dois primeiros passos do tutorial acima;
* Agora você deverá criar um template, para isso pesquise por "**replit/Kotlin**";
* Após criar a página, pesquise por "**W3Schools**" e cole esse código na sua página:  
`fun main() {`  
  `println("Olá mundo")`   
`}`

* Se preferir, pode colocar um comentário no seu código, é só usar `//` e escrever o que quiser. Caso queria escrever multicomentários use: `/* */`. É importante ressaltar que esses comentários não aparecerão no seu console.

## Operação Matemática

* Para criar uma operação de adição no seu código, é só colocar + entre os números, como no exemplo abaixo:
`print(5+6)`

* Para criar uma operação de multiplicação no seu código, é só colocar * entre os números, dessa maneira:
`print(3*4)`

## Variável
* Para criar uma variável do tipo string, é só seguir esse exemplo:  
`var frase="Uma frase do tipo string"`  
`println(frase)`  

* Lembre-se de sempre clicar em "**Run**" em cada etapa para testar se seu código está funcionando.

# Como criar variáveis no Koplin

* Em seu navegador, pesquise por "replit.com"; Entre em sua conta e se preferir, crie um template ou use o seu template anterior; Agora pesquise por "W3school Koplin;
* Entre em sua conta e se preferir, crie um template ou use o seu template anterior;
* Se estiver usando um template anterior, substitua o código existente por esse abaixo. Caso tenha criado um template novo, cole esse código:

`fun main() {`  
`println("Olá, qual é seu nome?")`  
`var nome: String = readLine()!!`  
`println(nome)`  
`println("Qual a sua idade?")`  
`var idade: String = readLine()!!`  
`var idadeint: Int = 0`  
`idadeint = idade.toInt()`  
`println("Sua idade é:")`  
`println(idade)`     
`}`

* Clique no botão "Run" para executar o código. Agora você poderá interagir com o programa.

## Calculadora Kotlin

`fun main() {`    
  `println("Digite Um Número Intero")`    
`var num1:Int=readLine()?.toIntOrNull()?:0`    
  `println("Digite Outro Número Inteiro:")`    
`var num2:Int=readLine()?.toIntOrNull()?:0`    
`var result= num1+num2`    
  `println("A soma é: $result")`    
`var sub:Int= num1-num2`    
  `println("A subtração é: $sub")`    
`var mult:Int= num1*num2`    
  `println("A multiplicação é: $mult")`    
`var div:Int= num1/num2`    
  `println("A divisão é: $div")`    
`}` 