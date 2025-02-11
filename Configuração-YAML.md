# Sistema de Configuração YAML

Este documento detalha o funcionamento da classe `YAML` dentro do **TadeuBooter**, explicando seu uso, funcionalidades e exemplos práticos de como gerenciar arquivos de configuração YAML em um ambiente Minecraft.

---

## Introdução

A classe `YAML` foi projetada para simplificar o gerenciamento de arquivos de configuração no **TadeuBooter**. Ela estende `YamlConfiguration` do Bukkit e oferece métodos personalizados para manipulação eficiente de configurações, incluindo:
- **Carregamento e salvamento automático** de arquivos de configuração.
- **Tradução de códigos de cor** dentro de strings YAML.
- **Criação de configurações padrão** caso um valor ainda não esteja definido.
- **Validação e recarregamento** automático do arquivo de configuração.


## Como Funciona?

A classe `YAML` segue um modelo simples e eficiente:
- No momento da instanciação, o arquivo de configuração é **carregado automaticamente**.
- Caso o arquivo não exista, ele é **criado e preenchido com valores padrão**.
- É possível **salvar e recarregar** a configuração a qualquer momento.

### 🔹 Estrutura do Sistema
1. **Instanciação**: O arquivo de configuração é carregado no construtor.
2. **Modificação**: Valores podem ser modificados e salvos automaticamente.
3. **Recuperação de Valores**: Suporte para strings, listas, booleanos, inteiros e doubles.
4. **Tradução de Cores**: Suporte para códigos de cor `&`.


## Como Usar?

### 1️⃣ Criando e Carregando um Arquivo YAML

```java
Plugin plugin = ...; // Referência ao plugin principal
YAML config = new YAML("config.yml", plugin);
```

Isso carregará automaticamente o arquivo `config.yml` dentro da pasta do plugin.

---

### 2️⃣ Definindo Valores no YAML

```java
config.set("mensagem.boasvindas", "&aBem-vindo ao servidor!", true);
```

O terceiro parâmetro (`true`) garante que o valor seja salvo imediatamente no arquivo YAML.

---

### 3️⃣ Obtendo Valores do YAML

#### 🔹 Recuperando Strings com Tradução de Cores
```java
String mensagem = config.getString("mensagem.boasvindas", true);
player.sendMessage(mensagem);
```

#### 🔹 Recuperando Inteiros
```java
int maxPlayers = config.getInt("servidor.maximo_jogadores", 100);
```

#### 🔹 Recuperando Booleanos
```java
boolean pvpAtivo = config.getBoolean("config.pvp", false);
```

#### 🔹 Recuperando Listas de Strings com Cores
```java
List<String> mensagens = config.getStringList("mensagens.lista", true);
mensagens.forEach(player::sendMessage);
```

---

### 4️⃣ Salvando e Recarregando a Configuração

#### 🔹 Salvando Alterações
```java
config.save();
```

#### 🔹 Recarregando Configurações
```java
config.reload();
```

---

### 5️⃣ Definindo Valores Padrão
Caso um valor não exista no arquivo, ele pode ser definido automaticamente:
```java
config.setDefault("config.pvp", true);
```
Isso evita que a chave fique ausente do YAML.

---

## Benefícios da Classe `YAML`

✅ **Facilidade de Uso**: Simplifica a manipulação de arquivos YAML sem precisar chamar `saveDefaultConfig` manualmente.
✅ **Performance Otimizada**: Salvamento condicional evita operações desnecessárias no disco.
✅ **Tradução Automática de Cores**: Permite usar `&` em mensagens YAML para formatação.
✅ **Evita Exceções**: Gerencia automaticamente erros comuns, como arquivos ausentes ou configurações inválidas.


---

## Conclusão

A classe `YAML` do **TadeuBooter** é uma solução eficiente para gerenciar configurações YAML dentro de plugins Minecraft, oferecendo uma API simplificada e poderosa para armazenamento e recuperação de dados.

Caso tenha dúvidas ou precise de mais detalhes, fique à vontade para abrir uma **Issue** no repositório!

