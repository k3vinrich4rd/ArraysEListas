# Kotlin: arrays, listas e coleções
> 📘 Repositório de estudo · curso Alura: Kotlin: desenvolva com coleções, arrays e listas · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

Projeto desenvolvido com base num curso da instituição Alura


                Curso Citado:
                * Kotlin: desenvolva com coleções, arrays e listas

## O que pratiquei aqui
- Arrays (`arrayOf`, `forEach`, índices) e listas (`listaDeLivros.kt`, `Prateleira.kt`, listas com nulos)
- Operações agregadoras (`operacoesAgregadoras.kt`: soma, média, máximo e mínimo) e `ranges`
- Pastas `templates/`, `test/` e `treino/` separando o modelo do curso e a minha prática

## Stack
- Kotlin · projeto IntelliJ (sem Maven/Gradle)

## Como rodar
Sem build: abra a pasta no IntelliJ e rode a função `main` de um arquivo, por exemplo `templates/listas/main.kt`.

## Por onde começar a ler
- [`src/main/kotlin/br/com/estudos/alura/colecoeselistas/templates/listas/listaDeLivros.kt`](src/main/kotlin/br/com/estudos/alura/colecoeselistas/templates/listas/listaDeLivros.kt) — lista de objetos
- [`src/main/kotlin/br/com/estudos/alura/colecoeselistas/templates/operacoesagregadores/operacoesAgregadoras.kt`](src/main/kotlin/br/com/estudos/alura/colecoeselistas/templates/operacoesagregadores/operacoesAgregadoras.kt) — agregações
- [`src/main/kotlin/br/com/estudos/alura/colecoeselistas/templates/ranges/ranges.kt`](src/main/kotlin/br/com/estudos/alura/colecoeselistas/templates/ranges/ranges.kt) — ranges

## O que eu faria diferente hoje
- Usar Gradle e testes com JUnit 5 e kotlin-test, em vez de um `main` por arquivo.
- Preferir `data class` imutável e funções de coleção (`groupBy`, `sumOf`) no lugar de laços manuais.
