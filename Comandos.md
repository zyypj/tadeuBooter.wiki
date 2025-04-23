# Sistema de Comandos via Anotações

Este módulo oferece um framework de comandos para Bukkit/Spigot baseado em anotações, suportando:
- Comandos e subcomandos de profundidade ilimitada
- Autocompleção hierárquica
- Validação de argumentos (@Validate / ArgType)
- Restrição por tipo de remetente (@AllowedSenders / SenderType)
- Controle de cooldown por jogador (@Cooldown)

---

## Estrutura de Pacotes

```
com.github.zyypj.tadeuBooter.api.minecraft.command
├── annotation
│   ├── ArgType.kt        # enum de tipos de argumento (INT, LONG, etc.)
│   ├── Validate.kt       # @Validate para checagem de argumentos
│   ├── SenderType.kt     # enum SenderType (PLAYER, CONSOLE, BOTH)
│   ├── AllowedSenders.kt # @AllowedSenders para restringir remetentes
│   ├── Cooldown.kt       # @Cooldown para limitar taxa de uso
│   ├── Command.kt        # @Command
│   ├── Execute.kt        # @Execute
│   ├── SubCommand.kt     # @SubCommand com path hierárquico
│   └── TabComplete.kt    # @TabComplete com path hierárquico
└── core
    └── CommandRegister.kt # registra instâncias anotadas e aplica lógica
```

---

## Anotações Disponíveis

### @Command
Define classe como comando principal.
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

### @Execute
Marca método executor (raiz ou subcomando). Deve ter assinatura `(sender: CommandSender, args: Array<String>) -> Boolean`.
```kotlin
@Target(FUNCTION)
@Retention(RUNTIME)
annotation class Execute
```

### @SubCommand
Define um subcomando em qualquer nível hierárquico.
```kotlin
@Target(FUNCTION)
@Retention(RUNTIME)
annotation class SubCommand(
  val path: Array<String>,                   // ex: ["guild","givepoints"]
  val permission: String = "",
  val permissionMessage: String = "§cVocê não tem permissão para usar este subcomando."
)
```

### @TabComplete
Provedor de sugestões para caminho hierárquico.
```kotlin
@Target(FUNCTION)
@Retention(RUNTIME)
annotation class TabComplete(
  val path: Array<String> = []               // vazio = raiz
)
```

### ArgType e @Validate
Validação de tipo de argumento antes de executar o método.
```kotlin
enum class ArgType { INT, LONG, DOUBLE, BOOLEAN, STRING }

@Repeatable
@Target(FUNCTION)
@Retention(RUNTIME)
annotation class Validate(
  val index: Int,                             // índice do argumento (0-based)
  val type: ArgType,                          // tipo esperado
  val errorMessage: String = "Argumento inválido"
)
```

### SenderType e @AllowedSenders
Restringe quem pode executar (jogador, console ou ambos).
```kotlin
enum class SenderType { PLAYER, CONSOLE, BOTH }

@Target(FUNCTION)
@Retention(RUNTIME)
annotation class AllowedSenders(
  val value: SenderType,
  val errorMessage: String = "§cVocê não pode executar este comando por este remetente."
)
```

### @Cooldown
Impoe cooldown por jogador entre execuções.
```kotlin
@Target(FUNCTION)
@Retention(RUNTIME)
annotation class Cooldown(
  val seconds: Int,
  val key: String = "",                      // opcional: usa nome do comando + path
  val message: String = "§cAguarde {time}s para usar este comando novamente."
)
```

---

## Exemplo Completo

```kotlin
@Command(
  name = "guild",
  permission = "guild.base",
  permissionMessage = "§cVocê não tem permissão para usar /guild."
)
class GuildCommand {

  @Execute
  @AllowedSenders(SenderType.PLAYER, errorMessage = "Apenas jogadores podem usar este comando.")
  fun onRoot(sender: CommandSender, args: Array<String>): Boolean {
    sender.sendMessage("Uso: /guild givepoints <guild> <points>")
    return true
  }

  @SubCommand(path = ["givepoints"], permission = "guild.givepoints",
              permissionMessage = "§cSem permissão para dar pontos.")
  @Validate(index = 0, type = ArgType.STRING, errorMessage = "Nome da guild inválido.")
  @Validate(index = 1, type = ArgType.INT,    errorMessage = "Pontos devem ser inteiro.")
  @Cooldown(seconds = 30, message = "§cEspere {time}s antes de usar novamente.")
  @Execute
  fun givePoints(sender: CommandSender, args: Array<String>): Boolean {
    val guildName = args[0]
    val pts       = args[1].toInt()
    GuildManager.givePoints(guildName, pts)
    sender.sendMessage("§a${pts} pontos adicionados à guild $guildName.")
    return true
  }

  @TabComplete(path = ["givepoints"])
  fun completeGivePoints(sender: CommandSender, args: Array<String>): List<String> {
    return when (args.size) {
      1 -> GuildManager.listAll().filter { it.startsWith(args[0], true) }
      else -> emptyList()
    }
  }
}
```

---

## Registro em onEnable()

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

---

Este sistema unifica anotações, validações, permissões, cooldowns e autocompleção em uma API declarativa, rápida e compatível com Kotlin e Java.