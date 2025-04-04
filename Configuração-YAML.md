# Sistema de Configuração YAML

Este documento descreve o funcionamento da classe `YAML` da API do **TadeuBooter** (pacote `com.github.zyypj.tadeuBooter.api.file`), explicando seu uso, funcionalidades e exemplos práticos para gerenciar arquivos de configuração YAML em plugins Minecraft.

---

## Introdução

A classe `YAML` foi criada para simplificar a manipulação de arquivos de configuração, estendendo a `YamlConfiguration` do Bukkit. Entre suas funcionalidades, destacam-se:

- **Carregamento Automático:** Ao ser instanciada, o arquivo de configuração é carregado automaticamente. Se não existir, o sistema tenta copiar um recurso padrão do plugin ou cria um novo arquivo.
- **Salvamento e Recarregamento:** Permite salvar alterações e recarregar a configuração conforme necessário.
- **Tradução de Cores:** Métodos específicos convertem códigos de cor (usando `&`) para o formato adequado, facilitando a formatação de mensagens.
- **Definição de Valores Padrão:** Caso um valor não esteja definido, é possível configurá-lo automaticamente.
- **Backup de Arquivos:** Possibilita a criação de backups para garantir a segurança das configurações.
- **Utilitários Adicionais:** Funções como `getOrSet` e `getKeysRecursive` auxiliam na recuperação e gerenciamento de dados.

---

## Como Funciona?

A classe opera seguindo um fluxo simples e robusto:

1. **Instanciação e Carregamento:**  
   Ao criar uma nova instância, o arquivo de configuração é carregado. Se o arquivo não existir, o sistema utiliza o recurso do plugin ou cria um novo arquivo.

2. **Salvamento e Recarregamento:**  
   Métodos como `save()` e `reload()` permitem salvar alterações e atualizar a configuração de forma dinâmica.

3. **Tradução de Cores:**  
   Métodos como `getString` e `getStringList` suportam a tradução de códigos de cor (`&`) para facilitar a formatação de mensagens.

4. **Backup e Gerenciamento:**  
   A função `backup(String suffix)` cria cópias de segurança do arquivo de configuração, evitando perdas acidentais.

---

## Como Usar?

### 1️⃣ Instanciando e Carregando a Configuração

```java
import com.github.zyypj.tadeuBooter.api.file.YAML;
import org.bukkit.plugin.Plugin;

Plugin plugin = ...; // Referência ao plugin principal
YAML config = new YAML("config.yml", plugin);
```

Caso seja necessário especificar um diretório diferente, utilize o construtor que recebe um `File`.

---

### 2️⃣ Salvando e Atualizando Valores

- **Salvar com salvamento imediato:**
  ```java
  config.set("mensagem.boasvindas", "&aBem-vindo ao servidor!", true);
  ```
  O parâmetro `true` indica que o arquivo será salvo logo após a alteração.

- **Definir valor padrão se a chave não existir:**
  ```java
  config.setDefault("config.pvp", true);
  ```

---

### 3️⃣ Recuperando Valores com Tradução de Cores

- **Recuperar uma string com tradução de cores:**
  ```java
  String mensagem = config.getString("mensagem.boasvindas", true);
  player.sendMessage(mensagem);
  ```

- **Recuperar uma lista de strings com tradução de cores:**
  ```java
  List<String> mensagens = config.getStringList("mensagens.lista", true);
  mensagens.forEach(player::sendMessage);
  ```

- **Recuperar ou definir um valor automaticamente:**
  ```java
  int maxPlayers = config.getOrSet("servidor.maximo_jogadores", 100);
  ```

- **Formatar uma string com parâmetros:**
  ```java
  String formatted = config.getFormatted("mensagem.formatada", "Jogador");
  ```

---

### 4️⃣ Outras Operações

- **Criar Backup do Arquivo:**
  ```java
  config.backup("2025-04-04");
  ```

- **Salvar Alterações:**
  ```java
  config.save();
  ```

- **Recarregar a Configuração:**
  ```java
  config.reload();
  ```

- **Verificar Existência do Arquivo:**
  ```java
  boolean exists = config.exists();
  ```

- **Excluir o Arquivo de Configuração:**
  ```java
  boolean deleted = config.delete();
  ```

- **Recuperar Chaves Recursivamente:**
  ```java
  List<String> keys = config.getKeysRecursive("alguma.secao");
  ```

---

## Benefícios da Classe `YAML`

✅ **Facilidade de Integração:** Automatiza o carregamento e criação de arquivos, eliminando a necessidade de chamadas manuais de configuração.  
✅ **Segurança e Confiabilidade:** Recursos de backup e salvamento garantem a integridade dos dados.  
✅ **Flexibilidade:** Suporta múltiplos tipos de valores, tradução de cores e recuperação de dados de forma intuitiva.  
✅ **Utilitários Avançados:** Métodos como `getOrSet` e `getKeysRecursive` facilitam o gerenciamento avançado de configurações.

---

## Conclusão

A classe `YAML` da API do **TadeuBooter** oferece uma abordagem robusta e simplificada para o gerenciamento de arquivos de configuração YAML em plugins Minecraft. Com funcionalidades que abrangem desde o carregamento automático e tradução de cores até backup e operações avançadas, ela é uma ferramenta essencial para desenvolvedores que buscam eficiência e segurança na manipulação de configurações.

Caso tenha dúvidas ou precise de mais informações, consulte a documentação oficial ou abra uma **Issue** no repositório do projeto.