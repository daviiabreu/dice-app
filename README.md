# Lançador de Dados — Ponderada 1

App Android que sorteia o valor de um dado, que pode ser D6, D10, D20 ou D100. O usuário escolhe o tipo de dado e clica num botão para lançar. O resultado aparece na tela, junto com uma imagem do dado correspondente.

Não tive problemas para rodar o repositório inicialmente, apenas precisei baixar o emulador do device, escolhi o pixel 10 e tudo funcionou tranquilo.

## Passo 1 — Achando o bug do D6

Abri o projeto no Android Studio, rodei no emulador e cliquei várias vezes no botão para lançar dado. Duas coisas estranhas começaram a acontecer:

- O resultado às vezes era `0`, que não existe num dado real.
- Em umas 30 jogadas, o `6` nunca apareceu.

Fui no `MainActivity.kt` olhar a função que sorteia o valor. Achei isso:

```kotlin
val valorSorteado = when (dadoSelecionado) {
    "D6" -> Random.nextInt(6)
    else -> 0
}
```

O problema está no `Random.nextInt(6)`. Em Kotlin, essa chamada com um argumento só sorteia números no intervalo `[0, 6)` — ou seja, de 0 até 5. Por isso o `0` aparece e o `6` nunca sai.

## Passo 2 — Corrigindo o D6

Troquei pela versão com dois argumentos, que aceita `from` e `until`:

```kotlin
"D6" -> Random.nextInt(1, 7)
```

Agora o intervalo é `[1, 7)`, que dá exatamente 1, 2, 3, 4, 5 ou 6.

Rodei de novo, nenhum zero apareceu e o seis saiu.

## Passo 3 — Adicionando D10, D20 e D100

Com o D6 funcionando, faltava deixar o usuário escolher outros tipos de dado. A interface já tinha a parte do `RadioButton` montada em cima de uma lista chamada `dados`, então bastou colocar os novos itens:

```kotlin
val dados = listOf("D6", "D10", "D20", "D100")
```

Como o `forEach` em cima dessa lista já gera um `RadioButton` por item, os botões novos apareceram sozinhos na tela.

Depois foi só estender o `when` que decide o intervalo do sorteio, seguindo o mesmo padrão do D6:

```kotlin
val valorSorteado = when (dadoSelecionado) {
    "D6" -> Random.nextInt(1, 7)
    "D10" -> Random.nextInt(1, 11)
    "D20" -> Random.nextInt(1, 21)
    "D100" -> Random.nextInt(1, 101)
    else -> 0
}
```

Lembrando que o segundo argumento de `Random.nextInt` é exclusivo, então pra um D10 o limite tem que ser 11, pra D20 tem que ser 21, e assim por diante.

Testei cada dado clicando várias vezes e olhando se os valores caíam dentro do intervalo esperado.

## Passo 4 — Faces diferentes por tipo de dado

A ideia aqui é que cada dado tenha uma cara visual própria.

Pro D6 usei os símbolos de dado (⚀ ⚁ ⚂ ⚃ ⚄ ⚅), exibidos bem grandes na tela.

<p align="center"><img src="assets/d6.png" alt="D6" width="250"></p>

Pros D10, D20 e D100 não tem símbolo pros lados, então peguei fotos desses dados e coloquei como imagem na pasta `app/src/main/res/drawable/`. Quando o resultado é desses três, o app mostra a foto do dado correspondente e o número sorteado embaixo.

Pra renderizar isso, troquei a variável de texto que guardava o resultado por duas variáveis: `ultimoDado` (qual dado foi lançado) e `ultimoValor` (o número que caiu). Aí no final da tela tem um `when` que escolhe o que desenhar:

```kotlin
when (ultimoDado) {
    null -> Text("Clique no botão para lançar o dado", fontSize = 20.sp)
    "D6" -> {
        val face = listOf("⚀", "⚁", "⚂", "⚃", "⚄", "⚅")[ultimoValor - 1]
        Text(text = face, fontSize = 120.sp)
    }
    else -> {
        val img = when (ultimoDado) {
            "D10" -> R.drawable.dado_d10
            "D20" -> R.drawable.dado_d20
            else -> R.drawable.dado_d100
        }
        Image(painter = painterResource(id = img), ...)
        Text(text = "Resultado: $ultimoValor", fontSize = 24.sp)
    }
}
```

Testei os quatro dados: D6 mostra a face correta bem grande, e D10/D20/D100 mostram a foto do dado certo com o número sorteado.

<p align="center"><img src="assets/d10.png" alt="D10" width="250"></p>
