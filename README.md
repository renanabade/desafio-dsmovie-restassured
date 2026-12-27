# Desafio: DSMovie RestAssured

Desafio do curso Java Spring Expert, da [DevSuperior](https://devsuperior.com.br), feito a partir do projeto base [devsuperior/desafio-dsmovie-restassured](https://github.com/devsuperior/desafio-dsmovie-restassured).

Testes de API do DSMovie com RestAssured. O repositório tem dois projetos:

- `projeto-base`: a API do DSMovie
- `dsmovie-restassured`: os testes, em `MovieControllerRA` (7) e `ScoreControllerRA` (3)

## Como executar

Requisito: Java 21 ou superior.

Os testes fazem requisições para `http://localhost:8080`, então a API precisa estar no ar:

```bash
cd projeto-base
./mvnw spring-boot:run
```

Em outro terminal:

```bash
cd dsmovie-restassured
./mvnw test -Dtest="*RA"
```
