# Sistema de Banco de Dados - TadeuBooter

Este documento detalha o sistema de banco de dados do **TadeuBooter**, explicando seu funcionamento, as razões para usá-lo, suas funcionalidades, estrutura e exemplos práticos de uso.

---

## 📌 Introdução

O sistema de banco de dados do **TadeuBooter** foi projetado para fornecer uma camada de persistência eficiente e flexível para armazenar dados. Ele suporta múltiplos bancos de dados, incluindo **SQLite** e **MySQL**, permitindo que os desenvolvedores escolham a melhor opção para suas necessidades.

### ✅ Por que usar esse sistema?
- **Abstração Total**: Permite trabalhar com diferentes bancos de dados sem modificar código.
- **Gerenciamento Automático**: Controla conexões, inserções, atualizações e exclusões de maneira simplificada.
- **Flexibilidade**: Funciona tanto com **SQLite** (banco de dados local) quanto com **MySQL** (banco de dados remoto).
- **Facilidade de Integração**: Pode ser integrado diretamente a qualquer plugin sem a necessidade de configurações complexas.

---

## ⚙️ Como Funciona?

O sistema de banco de dados segue um modelo baseado em **herança e abstração**, permitindo fácil customização e suporte a múltiplas implementações de armazenamento.

### 🔹 Estrutura do Sistema
1. **`DatabaseHolder`**: Define a interface para classes que gerenciam o banco de dados.
2. **`Database`**: Classe base que contém os métodos para abrir, fechar, atualizar e consultar um banco de dados.
3. **`DatabaseModel`**: Define um modelo genérico para o banco de dados.
4. **`SQLiteDatabase`**: Implementação do banco de dados para **SQLite**.
5. **`MySQLDatabase`**: Implementação do banco de dados para **MySQL**.
6. **`DatabaseRegister`**: Responsável por registrar e instanciar diferentes tipos de banco de dados.

### 🔹 Principais Funcionalidades
- **Abrir e fechar conexões** automaticamente.
- **Executar comandos SQL** sem precisar lidar com `PreparedStatement` manualmente.
- **Manipular objetos armazenáveis** (`DatabaseStorable`), que podem ser inseridos, atualizados e removidos.
- **Gerenciar múltiplos bancos de dados simultaneamente**.

---

## 🏗 Como Foi Implementado?

A implementação é baseada em **classes genéricas e herança**, permitindo uma organização modular. Cada banco de dados implementa sua própria versão do método `getJdbcUrl()`, garantindo compatibilidade com diferentes SGBDs.

**📌 Padrões Utilizados:**
- **Factory Method** para criar bancos de dados dinamicamente.
- **Singleton** para registrar instâncias de bancos de dados.
- **DAO (Data Access Object)** para manipulação de dados de forma independente da lógica do negócio.

### 🔹 Código Base das Classes Principais
#### 📂 `DatabaseHolder`
Gerencia a conexão do banco de dados e fornece acesso ao diretório de arquivos e logger.
```java
public interface DatabaseHolder<H> {
    String getName();
    File getDataFolder();
    Logger getLogger();
    H getHandle();
}
```

#### 📂 `Database`
Classe base para gerenciamento de conexões e operações SQL.
```java
public abstract class Database<M extends DatabaseModel<?>> {
    private final M model;
    private final DatabaseHolder holder;
    protected final Properties properties;
    protected Connection connection;
    
    public abstract String getJdbcUrl();
    public void open() { ... }
    public void close() { ... }
    public ResultSet query(String query, Object... replacements) { ... }
    public Database<M> update(String command, Object... replacements) { ... }
}
```

#### 📂 `SQLiteDatabase`
Implementação do banco de dados SQLite.
```java
public class SQLiteDatabase extends Database<SQLiteDatabaseModel> {
    private final File file;
    public SQLiteDatabase(SQLiteDatabaseModel model, Properties properties, DatabaseHolder<?> holder) {
        super(model, holder, properties);
        file = new File(holder.getDataFolder(), properties.getProperty("database", "database.db"));
    }
    @Override
    public String getJdbcUrl() {
        return getModel().getBaseUrl().replace("{database}", file.getAbsolutePath());
    }
}
```

#### 📂 `MySQLDatabase`
Implementação do banco de dados MySQL.
```java
public class MySQLDatabase extends Database<MySQLDatabaseModel> {
    @Override
    public String getJdbcUrl() {
        return getModel().getBaseUrl()
            .replace("{host}", getProperties().getProperty("host", "localhost"))
            .replace("{port}", getProperties().getProperty("port", "3306"))
            .replace("{database}", getProperties().getProperty("database", getHolder().getName()));
    }
}
```

---

## 🚀 Como Usar?

### 1️⃣ Criando uma Conexão com o Banco de Dados

#### 🔹 Exemplo com SQLite
```java
DatabaseHolder<?> holder = ...;
Properties properties = new Properties();
properties.setProperty("database", "meu_banco.db");
SQLiteDatabase database = new SQLiteDatabase(new SQLiteDatabaseModel(), properties, holder);
database.open();
```

#### 🔹 Exemplo com MySQL
```java
DatabaseHolder<?> holder = ...;
Properties properties = new Properties();
properties.setProperty("host", "localhost");
properties.setProperty("port", "3306");
properties.setProperty("database", "meu_banco");
MySQLDatabase database = new MySQLDatabase(new MySQLDatabaseModel(), properties, holder);
database.open();
```

### 2️⃣ Executando Consultas
```java
ResultSet rs = database.query("SELECT * FROM usuarios WHERE id = ?", 1);
while (rs.next()) {
    System.out.println("Nome: " + rs.getString("nome"));
}
```

### 3️⃣ Inserindo Dados
```java
database.update("INSERT INTO usuarios (id, nome) VALUES (?, ?)", 1, "João");
```

### 4️⃣ Fechando a Conexão
```java
database.close();
```

---

## 📌 Conclusão

O sistema de banco de dados do **TadeuBooter** facilita a persistência de dados no Minecraft, oferecendo suporte para SQLite e MySQL de maneira flexível e modular. Com ele, você pode criar, consultar e manipular bancos de dados de maneira eficiente, sem precisar lidar com complexidades do JDBC manualmente.

Caso tenha dúvidas ou precise de mais detalhes, fique à vontade para abrir uma **Issue** no repositório!