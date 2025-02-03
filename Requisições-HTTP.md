# Sistema de Requisições HTTP

Este documento descreve o sistema de requisições HTTP do **TadeuBooter**, explicando seu funcionamento, razões para usá-lo, suas funcionalidades, estrutura e exemplos práticos de uso.

---

## Introdução

O sistema de requisições HTTP do **TadeuBooter** fornece uma maneira simples e eficiente de realizar chamadas HTTP, facilitando a comunicação com APIs externas. Ele encapsula a complexidade do `HttpURLConnection`, tornando o processo de requisição mais intuitivo e robusto.

### Por que usar esse sistema?
- **Facilidade de Uso**: Oferece uma interface limpa para realizar requisições HTTP.
- **Gerenciamento Automático**: Controla tempo limite, manipulação de cabeçalhos e tratamento de erros.
- **Suporte a Respostas Estruturadas**: A resposta inclui status, tempo de requisição e cabeçalhos de forma organizada.
- **Compatibilidade**: Funciona sem dependências externas, apenas com a API padrão do Java.

---

## Como Funciona?

O sistema encapsula as operações HTTP dentro de classes especializadas, permitindo requisições GET de maneira simples e estruturada.

### 🔹 Estrutura do Sistema
1. **`Request`**: Classe responsável por gerenciar uma requisição HTTP, incluindo tempo limite, manipulação de SSL e cabeçalhos.
2. **`RequestResponse`**: Representa a resposta de uma requisição, contendo os dados retornados, status HTTP e cabeçalhos.
3. **`ResponseStatus`**: Enum que classifica os códigos de status HTTP em valores compreensíveis.

### 🔹 Principais Funcionalidades
- **Executar requisições HTTP GET** com facilidade.
- **Gerenciar tempo limite** para evitar bloqueios na execução.
- **Retornar uma resposta estruturada** com código HTTP, tempo de resposta e dados brutos.
- **Mapear códigos HTTP** em valores semânticos para facilitar a interpretação.

---

## Como Foi Implementado?

A implementação utiliza a classe `HttpURLConnection` do Java para abrir conexões HTTP e processar respostas.

**Padrões Utilizados:**
- **Encapsulamento**: Esconde a complexidade da API nativa do Java.
- **Tratamento de Exceções**: Gerencia erros comuns de conexão e requisição.
- **Imutabilidade**: As respostas são imutáveis para garantir segurança dos dados.

### 🔹 Código Base das Classes Principais
#### `Request`
Realiza a requisição HTTP e constrói a resposta.
```java
public class Request<T> {
    private HttpURLConnection requestConnection;
    private RequestResponse<T> response;
    private String contentType;
    private Exception exception;
    private long requestTime;
    private boolean requireSSL = true;
    private final URL url;
    private int timeout;

    public Request(String url) { this.url = new URL(url); }
    public Request(URL url) { this.url = url; }
    public Request(URL url, int timeoutInMillis) { this.url = url; this.timeout = timeoutInMillis; }

    public boolean execute() { ... }
    private void buildResponse() throws IOException { ... }
}
```

#### `RequestResponse`
Armazena os dados da resposta HTTP.
```java
public class RequestResponse<T> {
    private final T rawData;
    private final String data;
    private final Integer statusCode;
    private final Long time;
    private final String headers;
    private final ResponseStatus responseStatus;
}
```

#### `ResponseStatus`
Enum para representar os status HTTP.
```java
public enum ResponseStatus {
    SUCCESS, BAD_REQUEST, NOT_FOUND, INTERNAL_SERVER_ERROR, UNKNOWN;
    public static ResponseStatus get(int code) { ... }
}
```

---

## Como Usar?

### 1️⃣ Criando uma Requisição HTTP

```java
Request<String> request = new Request<>("https://api.exemplo.com/dados");
boolean sucesso = request.execute();
```

### 2️⃣ Obtendo a Resposta
```java
if (sucesso) {
    RequestResponse<String> response = request.getResponse();
    System.out.println("Status: " + response.getStatusCode());
    System.out.println("Dados: " + response.getData());
}
```

### 3️⃣ Manipulando Erros
```java
if (!sucesso) {
    System.out.println("Erro na requisição: " + request.getException().getMessage());
}
```

---

## Conclusão

O sistema de requisições HTTP do **TadeuBooter** fornece uma maneira prática e segura de se comunicar com APIs externas, encapsulando a complexidade do `HttpURLConnection` e oferecendo uma interface intuitiva.

Caso tenha dúvidas ou precise de mais detalhes, fique à vontade para abrir uma **Issue** no repositório!