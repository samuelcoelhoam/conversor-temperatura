# Conversor de Temperatura — Jenkins + Docker

Projeto de exemplo: pipeline Jenkins em que **build** e **testes** rodam em containers Docker isolados, cada etapa com seu próprio `docker-compose`.

- `ConversorTemperatura`: conversão Fahrenheit → Celsius e Celsius → Fahrenheit
- `ConversorTemperaturaTest`: 4 casos de teste (JUnit 5) + cobertura JaCoCo
- `docker-compose.build.yml`: container de build (`mvn clean test-compile`)
- `docker-compose.test.yml`: container de teste (`mvn surefire:test`, sem recompilar)
- `Jenkinsfile`: Checkout → Build (container) → Test (container)

## Pipeline

    Jenkins ──► docker compose run build  (compila, gera target/)
           └──► docker compose run test   (testa o target/ gerado)

O diretório do projeto é montado como volume nos dois containers; é por ele que o resultado do build chega ao container de teste.

## Rodar localmente (precisa de Docker)

    docker compose -f docker-compose.build.yml run --rm build
    docker compose -f docker-compose.test.yml run --rm test

## Cenários da atividade

1. **Tudo certo**: build e testes passam.
2. **Deu ruim**: erro de compilação (ex.: remover um `;` em `ConversorTemperatura.java`) derruba a etapa Build; a etapa Test nem executa.
