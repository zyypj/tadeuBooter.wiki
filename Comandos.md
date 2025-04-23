# Sistema de Comandos via Anotações

Este módulo fornece um sistema de comandos baseado em anotações para plugins Bukkit/Spigot, permitindo definir comandos, subcomandos de profundidade ilimitada, autocompleção e validação de argumentos de forma simples e sem boilerplate.

---

## Estrutura de Pacotes

```
com.github.zyypj.tadeuBooter.api.minecraft.command
├── annotation
│   ├── ArgType.kt        # enum de tipos suportados (INT, DOUBLE etc.)
│   ├── Validate.kt       # @Validate para checar argumentos
│   ├── Command.kt        # @Command
│   ├── Execute.kt        # @Execute
│   ├── SubCommand.kt     # @SubCommand com caminho hierárquico
│   └── TabComplete.kt    # @TabComplete com caminho hierárquico
└── core
    └── CommandRegister.kt # registra instâncias anotadas
```

---

## Anotações Disponíveis

### `@Command`  
Marca uma classe como comando principal.

```kotlin
@Target(CLASS)
@Retention(RUNTIME)
annotation class Command(
  val name: String,
  val description: String = "",
  val usage: String = "",
  val aliases: Array<String> = [],
  val permission: String = "",
  val permissionMessage: String = "§cVocê não tem permissão para usar este comando."
)
```

### `@Execute`  
Marca um método executor de comando (raiz ou subcomando).  
Assinatura esperada: `(sender: CommandSender, args: Array<String>) -> Boolean`.

```kotlin
@Target(FUNCTION)
@Retention(RUNTIME)
annotation class Execute
```

### `@SubCommand`  
Define um subcomando em qualquer nível de profundidade.  

```kotlin
@Target(FUNCTION)
@Retention(RUNTIME)
annotation class SubCommand(
  val path: Array<String>,                      // exemplo: ["guild","givepoints"]
  val permission: String = "",                  // permissão específica
  val permissionMessage: String = "§cVocê não tem permissão para usar este subcomando."
)
```

### `@TabComplete`  
Fornece sugestões de autocompleção para um caminho hierárquico.

```kotlin
@Target(FUNCTION)
@Retention(RUNTIME)
annotation class TabComplete(
  val path: Array<String> = []  // vazio = raiz; ex: ["guild","givepoints"]
)
```

### `@Validate` e `ArgType`  
Valida tipos de argumentos antes da execução.

```kotlin
enum class ArgType { INT, LONG, DOUBLE, BOOLEAN, STRING }

@Repeatable
@Target(FUNCTION)
@Retention(RUNTIME)
annotation class Validate(
  val index: Int,                 // índice do argumento (0-based)
  val type: ArgType,              // tipo esperado
  val errorMessage: String = "Argumento inválido"
)
```

---

## Definindo Comandos e Subcomandos

### Exemplo: `/guild givepoints <guild> <points>`

```kotlin
@Command(
  name = "guild",
  description = "Gerencia guilds",
  usage = "/guild <sub> [args]",
  permission = "guild.base",
  permissionMessage = "§cVocê não tem permissão para usar /guild."
)
class GuildCommand {

  @Execute
  fun onRoot(sender: CommandSender, args: Array<String>): Boolean {
    sender.sendMessage("Uso: /guild givepoints <guild> <points>")
    return true
  }

  @SubCommand(
    path = ["givepoints"],
    permission = "guild.givepoints",
    permissionMessage = "§cSem permissão para dar pontos."
  )
  @Validate(index = 0, type = ArgType.STRING, errorMessage = "Nome da guild inválido.")
  @Validate(index = 1, type = ArgType.INT,    errorMessage = "Pontos devem ser número inteiro.")
  @Execute
  fun givePoints(sender: CommandSender, args: Array<String>): Boolean {
    val guildName = args[0]
    val points    = args[1].toInt()
    GuildManager.givePoints(guildName, points)
    sender.sendMessage("§a${points} pontos adicionados à guild $guildName.")
    return true
  }

  @TabComplete(path = ["givepoints"])
  fun completeGivePoints(sender: CommandSender, args: Array<String>): List<String> {
    return when (args.size) {
      1 -> GuildManager.listAll().filter { it.startsWith(args[0], ignoreCase = true) }
      else -> emptyList()
    }
  }
}
```

Este exemplo permite `/guild givepoints MyGuild 10`, valida os dois parâmetros antes de chamar o método e fornece autocompleção para o nome da guild.

---

## Registro de Comandos

No `onEnable()` do seu plugin, registre todas as instâncias:

```kotlin
override fun onEnable() {
  CommandRegister.registerCommands(
    this,
    GuildCommand(),
    OutroCommand(),
    MaisUmCommand()
  )
}
```

O `CommandRegister`:

1. Lê `@Command` na classe.
2. Mapeia todos os métodos `@Execute` (raiz e subcomandos), `@Validate` e `@TabComplete`.
3. Registra um `org.bukkit.command.Command` dinâmico.
4. Aplica checagens de permissão, validações e dispatch conforme caminho de argumentos.

---

## Permissões e Mensagens

- **Raiz**: `permission` e `permissionMessage` em `@Command`.  
- **Subcomandos**: `permission` e `permissionMessage` em `@SubCommand`.  
- Ao faltar permissão, envia a mensagem customizada e interrompe execução.

---

## Autocompleção

- `@TabComplete(path = [])` → sugestões no nível raiz (p. ex. subcomandos disponíveis).  
- `@TabComplete(path = ["guild","givepoints"])` → sugestões específicas para o subcomando.  
- Sugestões são filtradas por permissão dos subcomandos.

---

## Resumo

- **Hierarquia ilimitada** de subcomandos via `path: Array<String>`.  
- **Validação de argumentos** com `@Validate` e tipos (`ArgType`).  
- **Autocompleção contextual** por nível.  
- **Mensagens customizadas** para negação de permissão.  
- **Registro simples** em `onEnable()` sem `plugin.yml`.  

Este sistema é leve, extensível e totalmente compatível com Kotlin e Java.