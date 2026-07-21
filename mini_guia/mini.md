

Este Miniguia de Estudo foi elaborado com base nas diretrizes da Microsoft, práticas de arquitetura de sistemas e documentações técnicas presentes nas fontes selecionadas.

---

## 1. Introdução

Uma **API (Application Programming Interface)** funciona como um contrato entre dois softwares, definindo como os componentes devem interagir. De forma simples, ela atua como um **mensageiro ou garçom** que leva o pedido do cliente ao servidor e traz a resposta de volta.

Uma **API REST (Representational State Transfer)** é um estilo de arquitetura para projetar aplicações em rede que utiliza o protocolo **HTTP** como base para a comunicação. O padrão REST tornou-se predominante por ser **independente de plataforma e linguagem**, permitindo que sistemas heterogêneos (Java, Python, C#, etc.) se integrem de forma simples e escalável através de mensagens estruturadas, geralmente em formato **JSON**.

---

## 2. Fundamentos da Arquitetura REST

A arquitetura REST baseia-se em restrições que garantem performance e simplicidade:

*   **Recursos (Resources):** São o conceito central; qualquer dado ou serviço (usuário, produto, pedido) é um recurso. Eles devem ser nomeados com **substantivos**, não verbos.
*   **URI (Uniform Resource Identifier):** Cada recurso é identificado de forma única por uma URI, como `https://api.demo.com/v1/products/123`.
*   **Cliente e Servidor:** Existe uma separação clara de responsabilidades; o cliente foca na interface e experiência do usuário, enquanto o servidor gerencia dados e lógica.
*   **Stateless (Sem Estado):** O servidor não armazena informações de contexto do cliente entre as requisições. Cada solicitação deve ser atômica e conter todos os dados necessários para ser processada.
*   **Cache:** As respostas devem ser rotuladas como cacheáveis ou não, permitindo que clientes e intermediários melhorem a performance ao reutilizar dados.
*   **Interface Uniforme:** Utiliza métodos HTTP padrão e representações de recursos (como JSON) para desacoplar o cliente da implementação interna do serviço.
*   **Arquitetura em Camadas (Layered System):** O cliente não sabe se está conectado diretamente ao servidor final ou a um intermediário, como um **balanceador de carga** ou proxy.

---

## 3. Comunicação HTTP

A comunicação em uma API REST ocorre através de um ciclo de **Requisição (Request)** e **Resposta (Response)**.

### Estrutura da Comunicação:
*   **Request:** Contém o método (verbo), a URI, os **Headers** (metadados como `Content-Type` ou `Authorization`) e o **Body** (dados enviados ao servidor).
*   **Response:** Contém o **Status Code**, Headers (como `Cache-Control`) e o Body (o recurso solicitado).
*   **Parâmetros:**
    *   **Path Parameters:** Usados para identificar um recurso específico na URI (ex: `/users/{id}`).
    *   **Query Parameters:** Usados para filtrar, ordenar ou paginar resultados após o sinal `?` (ex: `/products?category=eletronics`).

---

## 4. Métodos HTTP

Os verbos HTTP indicam a ação a ser realizada sobre o recurso:

| Método | Finalidade | Quando utilizar | Exemplo Prático |
| :--- | :--- | :--- | :--- |
| **GET** | Recuperar dados. | Consultas que não alteram o estado do servidor. | `GET /orders/1` |
| **POST** | Criar um recurso. | Enviar dados para criar um novo registro. | `POST /customers` |
| **PUT** | Substituir um recurso. | Atualizar o objeto inteiro; é **idempotente**. | `PUT /products/123` |
| **PATCH** | Atualização parcial. | Alterar apenas campos específicos de um recurso. | `PATCH /users/5` |
| **DELETE** | Remover dados. | Excluir um recurso permanentemente. | `DELETE /orders/99` |

*   **Erros comuns:** Usar verbos na URI (ex: `/create-user`) em vez de métodos HTTP, ou usar GET para enviar dados sensíveis, o que expõe informações na URL.

---

## 5. Códigos de Status HTTP

O servidor utiliza códigos numéricos para informar o resultado da operação:

| Grupo | Significado | Exemplo Prático |
| :--- | :--- | :--- |
| **1xx** | Informacional. | Requisição recebida e processamento contínuo. |
| **2xx** | Sucesso. | **200 OK** (sucesso) ou **201 Created** (recurso criado). |
| **3xx** | Redirecionamento. | **304 Not Modified** (recurso em cache não alterado). |
| **4xx** | Erro do Cliente. | **400 Bad Request**, **401 Unauthorized** ou **404 Not Found**. |
| **5xx** | Erro do Servidor. | **500 Internal Server Error** (falha inesperada no servidor). |

---

## 6. Boas Práticas para Desenvolvimento

Seguir padrões garante que a API seja previsível e fácil de usar:

*   **Nomeação:** Use substantivos no **plural** para coleções (ex: `/customers`) e hierarquia para itens (ex: `/customers/1/orders`).
*   **Versionamento:** Implemente versões na URI (ex: `/v1/`) para evitar quebras em clientes antigos ao realizar atualizações majoritárias.
*   **Paginação e Filtragem:** Essencial para performance; use parâmetros como `limit`, `page` ou `offset` para evitar carregar milhares de registros de uma vez.
*   **Idempotência:** Garanta que múltiplas chamadas idênticas de PUT ou DELETE resultem no mesmo estado final no servidor.
*   **Consistência:** Mantenha o mesmo padrão de nomenclatura (ex: camelCase) e estrutura de resposta em todos os endpoints.

---

## 7. Segurança

Proteger os endpoints é vital, pois APIs são portas de entrada para dados sensíveis:

*   **HTTPS:** Obrigatório para criptografar dados em trânsito via SSL/TLS.
*   **Autenticação vs. Autorização:** Autenticação confirma **quem você é**; Autorização define **o que você pode fazer**.
*   **JWT (JSON Web Token):** Formato de token *stateless* comum para carregar identidades e permissões de forma assinada.
*   **OAuth2:** Framework de autorização que permite delegação de acesso a terceiros sem compartilhar senhas.
*   **API Keys:** Chaves simples usadas para identificar aplicativos clientes, mas devem ser usadas com cuidado pois não expiram sozinhas.
*   **Rate Limiting:** Controla o número de requisições por usuário/IP para evitar ataques DDOS e abusos.
*   **CORS:** Restringe quais domínios web podem fazer chamadas para sua API, prevenindo acessos maliciosos de outros sites.

---

## 8. OpenAPI e Swagger

*   **OpenAPI:** É uma especificação (padrão) para descrever APIs REST, permitindo que humanos e máquinas entendam as capacidades do serviço sem ver o código-fonte.
*   **Swagger:** É um conjunto de ferramentas que implementa o padrão OpenAPI. O **Swagger UI** gera uma interface visual interativa onde desenvolvedores podem testar os endpoints diretamente no navegador.
*   **Benefícios:** Reduz o tempo de documentação, facilita a integração entre equipes e permite a geração automática de bibliotecas de cliente (SDKs).

---

## 9. Testes de APIs

Ferramentas como o **Postman** são fundamentais para validar o comportamento da API:
*   **Testar Endpoints:** Permite enviar diferentes métodos HTTP e visualizar cabeçalhos e corpos de resposta.
*   **Collections:** Organiza requisições em grupos para facilitar o fluxo de desenvolvimento e compartilhamento com o time.
*   **Automação:** É possível escrever scripts para validar se o Status Code é 200 ou se o JSON retornado possui a estrutura correta.

---

## 10. Aplicação Prática (Conceitos Gerais)

Embora o FastAPI não seja detalhado nas fontes, as implementações modernas de APIs (como em .NET ou Express mencionados nos documentos) seguem estes passos:
*   **Rotas:** Definir qual função do código responde a cada método e URI.
*   **Models e Validação:** Garantir que os dados recebidos no Body sigam um esquema rígido (como no OpenAPI).
*   **Documentação Automática:** Integração com bibliotecas que geram o arquivo `openapi.json` e a interface Swagger UI automaticamente a partir do código.

---

## 11. Glossário

*   **Endpoint:** A URL final de um recurso na API.
*   **Payload:** O corpo de dados enviado ou recebido em uma requisição.
*   **HATEOAS:** Princípio de incluir links hipermídia nas respostas para guiar a navegação do cliente.
*   **Idempotente:** Uma operação que, se repetida várias vezes, não altera o resultado além da primeira aplicação.
*   **Header:** Metadados da mensagem HTTP que carregam informações de controle e segurança.

---

## 12. Principais Aprendizados

*   REST é um estilo arquitetural, não um protocolo, mas depende fortemente do HTTP.
*   A **ausência de estado (stateless)** é o que permite a alta escalabilidade de sistemas modernos.
*   A segurança deve ser implementada em múltiplas camadas: HTTPS, autenticação robusta e limites de taxa.
*   Documentação com OpenAPI/Swagger é o "padrão ouro" para colaboração técnica.

---

## 13. Resumo Final

Construir APIs REST modernas exige a conexão de três pilares: **Design orientado a recursos** (usando URIs claras e métodos HTTP corretos), **Segurança centrada em identidade** (com JWT e OAuth2) e **Documentação Automática** (via OpenAPI). Ao manter o servidor *stateless* e seguir as boas práticas de nomenclatura e paginação, desenvolvedores garantem sistemas escaláveis que podem ser consumidos por qualquer tecnologia na web.