# Wiki Atualizada: Sistema de Comandos via Anotações

Este framework de comandos para Bukkit/Spigot, baseado em anotações, oferece:

- Comandos e subcomandos de profundidade ilimitada  
- Autocompleção hierárquica  
- Validação de argumentos (`@Validate` / `ArgType`)  
- Binding automático de parâmetros (`@Param`)  
- Restrição por tipo de remetente (`@AllowedSenders` / `SenderType`)  
- Controle de cooldown por jogador (`@Cooldown`)  
- Geração automática de `/comando help` (`@AutoHelp`)  
- Coleta de métricas de uso e latência (`@Metric`)  

---

## Estrutura de Pacotes

```
com.github.zyypj.tadeuBooter.api.minecraft.command
├── annotation
│   ├── ArgType.kt
│   ├── Validate.kt
│   ├── SenderType.kt
│   ├── AllowedSenders.kt
│   ├── Cooldown.kt
│   ├── Param.kt
│   ├── AutoHelp.kt
│   ├── Metric.kt
│   ├── Command.kt
│   ├── Execute.kt
│   ├── SubCommand.kt
│   └── TabComplete.kt
└── core
    └── CommandRegister.kt
```

---

## Anotações Principais

- **`@Command`** — define a classe como comando raiz.  
- **`@Execute`** — marca o método executor.  
- **`@SubCommand(path = […])`** — subcomando hierárquico.  
- **`@TabComplete(path = […])`** — autocompletação por nível.  
- **`@Param(index, type)`** — binding e conversão de parâmetros.  
- **`@Validate(index, type)`** — validação de tipos.  
- **`@AllowedSenders(SenderType)`** — restringe jogador/console.  
- **`@Cooldown(seconds)`** — cooldown por jogador.  
- **`@AutoHelp(title, header)`** — gera `/comando help`.  
- **`@Metric(name)`** — coleta uso e latência.

---

## Exemplo Completo em Kotlin

```kotlin
@Command(
  name = "guild",
  permission = "guild.base",
  permissionMessage = "§cVocê não pode usar /guild."
)
@AutoHelp(title = "Comandos de Guild", header = "=== Guild Help ===")
class GuildCommand {

  @Execute
  @AllowedSenders(SenderType.PLAYER, errorMessage = "Apenas jogadores podem usar este comando.")
  fun onRoot(sender: CommandSender, args: Array<String>): Boolean {
    sender.sendMessage("Use: /guild givepoints <guild> <points>")
    return true
  }

  @SubCommand(path = ["givepoints"], permission = "guild.givepoints",
              permissionMessage = "§cSem permissão para dar pontos.")
  @Validate(index = 0, type = ArgType.STRING,  errorMessage = "Guild inválida.")
  @Validate(index = 1, type = ArgType.INT,     errorMessage = "Pontos devem ser inteiro.")
  @Param(index = 0, type = ArgType.STRING)
  @Param(index = 1, type = ArgType.INT)
  @Cooldown(seconds = 30, message = "§cEspere {time}s para dar pontos de novo.")
  @Metric(name = "guild.givepoints")
  @Execute
  fun givePoints(sender: CommandSender, guild: String, points: Int): Boolean {
    GuildManager.givePoints(guild, points)
    sender.sendMessage("§a${points} pontos adicionados à guild $guild.")
    return true
  }

  @TabComplete(path = ["givepoints"])
  fun completeGivePoints(sender: CommandSender, args: Array<String>): List<String> {
    return when (args.size) {
      1 -> GuildManager.listAll()
               .filter { it.startsWith(args[0], ignoreCase = true) }
      else -> emptyList()
    }
  }
}
```

---

## Exemplo Completo em Java

```java
@Command(
  name = "guild",
  permission = "guild.base",
  permissionMessage = "§cVocê não pode usar /guild."
)
@AutoHelp(title = "Comandos de Guild", header = "=== Guild Help ===")
public class GuildCommand {

  @Execute
  @AllowedSenders(value = SenderType.PLAYER, errorMessage = "Apenas jogadores podem usar este comando.")
  public boolean onRoot(CommandSender sender, String[] args) {
    sender.sendMessage("Use: /guild givepoints <guild> <points>");
    return true;
  }

  @SubCommand(path = {"givepoints"}, permission = "guild.givepoints",
              permissionMessage = "§cSem permissão para dar pontos.")
  @Validate(index = 0, type = ArgType.STRING, errorMessage = "Guild inválida.")
  @Validate(index = 1, type = ArgType.INT,    errorMessage = "Pontos devem ser inteiro.")
  @Param(index = 0, type = ArgType.STRING)
  @Param(index = 1, type = ArgType.INT)
  @Cooldown(seconds = 30, message = "§cEspere {time}s para dar pontos de novo.")
  @Metric(name = "guild.givepoints")
  @Execute
  public boolean givePoints(CommandSender sender, String guild, Integer points) {
    GuildManager.givePoints(guild, points);
    sender.sendMessage("§a" + points + " pontos adicionados à guild " + guild + ".");
    return true;
  }

  @TabComplete(path = {"givepoints"})
  public List<String> completeGivePoints(CommandSender sender, String[] args) {
    if (args.length == 1) {
      return GuildManager.listAll().stream()
        .filter(g -> g.toLowerCase().startsWith(args[0].toLowerCase()))
        .collect(Collectors.toList());
    }
    return Collections.emptyList();
  }
}
```

---

## Registro em `onEnable()`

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

Com isso você tem uma API declarativa, poderosa e totalmente compatível com Kotlin e Java.