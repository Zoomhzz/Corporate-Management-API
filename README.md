# 🏢 Corporate Management API (Atividade Pontuada 2)

Um ecossistema backend robusto e seguro, desenvolvido para centralizar as operações administrativas de uma empresa. O sistema gere simultaneamente as bases de dados de **Clientes**, **Funcionários** e **Fornecedores**, aplicando regras de negócio rigorosas e proteção de dados sensíveis.

Desenvolvido com **Java 17** e **Spring Boot 3**, o projeto destaca-se pela sua arquitetura limpa, separação de responsabilidades e foco na integridade das informações.

## 🚀 Principais Funcionalidades e Boas Práticas

* **Padrão DTO (Data Transfer Object):** As entidades da base de dados (`Models`) nunca são expostas ao utilizador final. A comunicação é feita exclusivamente através de `RequestDTO` e `ResponseDTO`, garantindo que dados sensíveis não são vazados.
* **Segurança e Encriptação:** Integração com `BCryptPasswordEncoder` para encriptar as palavras-passe dos Clientes antes de serem guardadas na base de dados.
* **Validação de Dados (Bean Validation):** Uso de anotações como `@NotBlank`, `@Email`, e `@Size` para garantir que apenas dados válidos entram no sistema.
* **Tratamento Global de Exceções:** Implementação de um `GlobalExceptionHandler` (`@RestControllerAdvice`) para intercetar falhas de regras de negócio (ex: CPF já registado) e devolver mensagens de erro em formato JSON amigável e padronizado.
* **Regras de Negócio Avançadas:** A camada de `Service` possui verificações inteligentes para impedir o registo ou a atualização de CPFs, CNPJs e e-mails duplicados.

## 📦 Estrutura do Domínio

1. **👥 Clientes:** Gere Nome, CPF, Data de Nascimento, E-mail (único) e Senha (encriptada).
2. **💼 Funcionários:** Gere Nome, CPF (único), E-mail (único), Telefone, Setor e Salário.
3. **🤝 Fornecedores:** Gere Nome, CNPJ (único), E-mail (único) e Telefone.

## 🛠️ Stack Tecnológica

* **Linguagem:** Java 17
* **Framework:** Spring Boot 3
* **Persistência de Dados:** Spring Data JPA / Hibernate
* **Segurança:** Spring Security (BCrypt)
* **Validação:** Hibernate Validator (Jakarta Validation)
* **Gestão de Dependências:** Maven

## 🔗 Endpoints da API

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| **GET** | `/dev` | Retorna as informações do desenvolvedor (Rodrigo Costa). |
| **GET** | `/clientes` | Lista todos os clientes (seguro via DTO). |
| **POST** | `/clientes` | Regista um novo cliente. |
| **PUT** | `/clientes/{id}` | Atualiza os dados de um cliente existente. |
| **DELETE** | `/clientes/{id}` | Remove um cliente do sistema. |
| **GET** | `/funcionarios` | Lista todos os funcionários. |
| **POST** | `/funcionarios` | Regista um novo funcionário. |
| **GET** | `/fornecedores` | Lista todos os fornecedores. |
| **POST** | `/fornecedores` | Regista um novo fornecedor. |

*(Os métodos PUT, DELETE e GET por ID também estão implementados para Funcionários e Fornecedores seguindo a mesma estrutura).*

## ⚙️ Como executar o projeto localmente

1. Clona este repositório:
   ```bash
   git clone [https://github.com/Zoomhzz/nome-do-repositorio.git](https://github.com/Zoomhzz/nome-do-repositorio.git)
