# Padrões de Projeto com Spring Boot (GoF + ViaCEP + Vendas)

![Java](https://img.shields.io/badge/Java-11+-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.5-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![OpenFeign](https://img.shields.io/badge/Spring%20Cloud-OpenFeign-6DB33F?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

API REST em **Spring Boot** criada para aplicar padrões de projeto do *Gang of Four (GoF)* dentro do ecossistema Spring. O projeto começou com o cadastro de `Cliente` integrado à API pública do **ViaCEP** via OpenFeign; depois expandi o domínio com **Produto**, **Venda** e **ItemVenda** para exercitar os mesmos padrões em um fluxo completo de compras.

## Padrões aplicados

- **Singleton:** gerenciado pelo container IoC do Spring nos beans de serviço e repositórios.
- **Strategy:** interfaces `ClienteService`, `ProdutoService` e `VendaService` desacopladas de suas implementações (`service/impl/*`).
- **Facade:** os serviços encapsulam a complexidade de persistência em JPA + consulta externa de endereço no ViaCEP (`ViaCepService`) em uma interface simples para os controllers REST.

## Endpoints

| Recurso | Base URL | Operações |
| :--- | :--- | :--- |
| **Clientes** | `/clientes` | `GET`, `GET /{id}`, `POST` (preenche endereço automaticamente pelo CEP via ViaCEP), `PUT /{id}`, `DELETE /{id}` |
| **Produtos** | `/produtos` | `GET`, `GET /{id}`, `POST`, `PUT /{id}`, `DELETE /{id}` |
| **Vendas** | `/vendas` | `GET`, `GET /{id}`, `POST`, `PUT /{id}`, `DELETE /{id}` |

## Como rodar localmente

```bash
git clone https://github.com/Demanxier/Padrao-de-Projeto_Java.git
cd Padrao-de-Projeto_Java

mvn spring-boot:run
```

A aplicação sobe na porta `9000` (definida em `application.properties`) usando banco **H2 em memória**, com Swagger UI disponível em `http://localhost:9000/swagger-ui.html`.

## Licença

MIT — veja [LICENSE](LICENSE).
