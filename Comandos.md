# tadeuBooter Command Framework

Este framework de comandos para Bukkit/Spigot é baseado em anotações e fornece:

- **Comandos e subcomandos** de profundidade ilimitada (`@Command`, `@SubCommand`)
- **Autocompleção** hierárquica (`@TabComplete`)
- **Validação** de argumentos (`@Validate`, `ArgType`)
- **Binding automático** de parâmetros (`@Param`)
- **Restrição** por tipo de remetente (`@AllowedSenders`, `SenderType`)
- **Cooldown** por jogador (`@Cooldown`)
- **Help** automático (`@AutoHelp`)
- **Métricas** de uso e latência (`@Metric`)

---

## 📁 Estrutura de Pacotes

```
com.github.zyypj.tadeuBooter.api.minecraft.command
├── annotation
│   ├── ArgType.kt         # enum de tipos (INT, LONG, etc.)
│   ├── Validate.kt        # @Validate para checagem de tipo
│   ├── SenderType.kt      # enum SenderType { PLAYER, CONSOLE, BOTH }
│   ├── AllowedSenders.kt  # @AllowedSenders para restringir remetente
│   ├── Cooldown.kt        # @Cooldown para cooldown por jogador
│   ├── Param.kt           # @Param para binding automático
│   ├── AutoHelp.kt        # @AutoHelp para gerar seção help
│   ├── Metric.kt          # @Metric para métricas de uso
│   ├── Command.kt         # @Command
│   ├── Execute.kt         # @Execute
│   ├── SubCommand.kt      # @SubCommand com path hierárquico
│   └── TabComplete.kt     # @TabComplete com path hierárquico
└── core
    └── CommandRegister.kt  # registra handlers e aplica toda a lógica
```

---

## 📝 Anotações e Funcionalidades

### `@Command`
- Marca a classe como comando principal.
- **Parâmetros:**
  - `name`: nome do comando (ex: `"guild"`).
  - `description`: texto para `/help`.
  - `usage`: string de uso (ex: `"/guild <sub> [args]"`).
  - `aliases`: aliases.
  - `permission`: permissão base.
  - `permissionMessage`: mensagem ao faltar permissão.

```kotlin
@Target(CLASS)
@Retention(RUNTIME)
annotation class Command(
  val name: String,
  val description: String = "",
  val usage: String = "",
  val aliases: Array<String> = [],
  val permission: String = "",
  val permissionMessage: String = "§cVocê não tem permissão."
)
```

### `@Execute`
- Marca o método executor (raiz ou subcomando).
- **Requisitos:** retorna `Boolean` e suporta parâmetros:
  - `CommandSender sender`
  - `String[] args` (se não usar `@Param`)
  - parâmetros anotados com `@Param`

```kotlin
@Target(FUNCTION)
@Retention(RUNTIME)
annotation class Execute
```

### `@SubCommand`
- Define um subcomando em qualquer profundidade.
- **Parâmetros:**
  - `path`: array de segmentos (ex: `["givepoints"]` ou `["guild","invite"]`).
  - `permission`, `permissionMessage`: permissão específica.

```kotlin
@Target(FUNCTION)
@Retention(RUNTIME)
annotation class SubCommand(
  val path: Array<String>,
  val permission: String = "",
  val permissionMessage: String = "§cSem permissão."
)
```

### `@TabComplete`
- Sugestões de autocompleção por caminho.
- **Parâmetros:**
  - `path`: array igual ao de `@SubCommand` (ou vazio para raiz).

```kotlin
@Target(FUNCTION)
@Retention(RUNTIME)
annotation class TabComplete(
  val path: Array<String> = []
)
```

### `@Param` & `ArgType`
- Injeta parâmetros convertidos, evitando `String[]`.
- **Parâmetros de `@Param`:**
  - `index`: posição no `args`.
  - `type`: `ArgType.INT`, `LONG`, `DOUBLE`, `BOOLEAN`, `STRING`.
  - `default`: valor padrão.
  - `errorMessage`: mensagem de erro.

```kotlin
enum class ArgType { INT, LONG, DOUBLE, BOOLEAN, STRING }

@Target(VALUE_PARAMETER)
@Retention(RUNTIME)
annotation class Param(
  val index: Int,
  val type: ArgType,
  val default: String = "",
  val errorMessage: String = "Argumento inválido"
)
```

### `@Validate`
- Valida `String[] args` antes de chamar o método.

```kotlin
@Repeatable
@Target(FUNCTION)
@Retention(RUNTIME)
annotation class Validate(
  val index: Int,
  val type: ArgType,
  val errorMessage: String = "Argumento inválido"
)
```

### `@AllowedSenders` & `SenderType`
- Restringe quem pode executar: jogador, console ou ambos.

```kotlin
enum class SenderType { PLAYER, CONSOLE, BOTH }

@Target(FUNCTION)
@Retention(RUNTIME)
annotation class AllowedSenders(
  val value: SenderType,
  val errorMessage: String = "§cRemetente não permitido."
)
```

### `@Cooldown`
- Impõe intervalo mínimo entre execuções por jogador.

```kotlin
@Target(FUNCTION)
@Retention(RUNTIME)
annotation class Cooldown(
  val seconds: Int,
  val key: String = "",
  val message: String = "§cAguarde {time}s para usar."
)
```

### `@AutoHelp`
- Gera automaticamente `help` sem implementar manualmente.

```kotlin
@Target(CLASS)
@Retention(RUNTIME)
annotation class AutoHelp(
  val title: String = "",
  val header: String = "=== Help ==="
)
```

### `@Metric`
- Registra contagem de chamadas e latência.

```kotlin
@Target(FUNCTION)
@Retention(RUNTIME)
annotation class Metric(val name: String = "")
```

---

## 🚀 Exemplos Completos

### Kotlin
```kotlin
@Command(name="guild", permission="guild.base", permissionMessage="§cSem permissão.")
@AutoHelp(title="Guild Help", header="=== Guild ===")
class GuildCommand {

  @Execute
  @AllowedSenders(SenderType.PLAYER)
  fun onRoot(sender: CommandSender, args: Array<String>): Boolean {
    sender.sendMessage("Use: /guild givepoints <guild> <points>")
    return true
  }

  @SubCommand(path=["givepoints"], permission="guild.givepoints", permissionMessage="§cSem permissão.")
  @Validate(0, ArgType.STRING, "Guild inválida.")
  @Validate(1, ArgType.INT,    "Pontos devem ser inteiro.")
  @Param(0, ArgType.STRING)
  @Param(1, ArgType.INT)
  @Cooldown(30, message="§cEspere {time}s.")
  @Metric(name="guild.givepoints")
  @Execute
  fun givePoints(sender: CommandSender, guild: String, points: Int): Boolean {
    GuildManager.givePoints(guild, points)
    sender.sendMessage("§a${points} pontos em $guild.")
    return true
  }

  @TabComplete(path=["givepoints"])
  fun completeGivePoints(sender: CommandSender, args: Array<String>): List<String> =
    if (args.size==1) GuildManager.listAll().filter { it.startsWith(args[0], true) }
    else emptyList()
}
```

### Java
```java
@Command(name="guild", permission="guild.base", permissionMessage="§cSem permissão.")
@AutoHelp(title="Guild Help", header="=== Guild ===")
public class GuildCommand {

  @Execute
  @AllowedSenders(SenderType.PLAYER)
  public boolean onRoot(CommandSender sender, String[] args) {
    sender.sendMessage("Use: /guild givepoints <guild> <points>");
    return true;
  }

  @SubCommand(path={"givepoints"}, permission="guild.givepoints", permissionMessage="§cSem permissão.")
  @Validate(index=0, type=ArgType.STRING, errorMessage="Guild inválida.")
  @Validate(index=1, type=ArgType.INT,    errorMessage="Pontos devem ser inteiro.")
  @Param(index=0,type=ArgType.STRING)
  @Param(index=1,type=ArgType.INT)
  @Cooldown(seconds=30, message="§cEspere {time}s.")
  @Metric(name="guild.givepoints")
  @Execute
  public boolean givePoints(CommandSender sender, String guild, Integer points) {
    GuildManager.givePoints(guild, points);
    sender.sendMessage("§a" + points + " pontos em " + guild + ".");
    return true;
  }

  @TabComplete(path={"givepoints"})
  public List<String> completeGivePoints(CommandSender sender, String[] args) {
    if (args.length==1) {
      return GuildManager.listAll().stream()
        .filter(g -> g.toLowerCase().startsWith(args[0].toLowerCase()))
        .collect(Collectors.toList());
    }
    return Collections.emptyList();
  }
}
```

---

## ⚙️ Registro em `onEnable()`

```kotlin
override fun onEnable() {
  CommandRegister.registerCommands(
    this,
    GuildCommand(),
    HomeCommand(),
    AnotherCommand()
  )
}
```

O `CommandRegister` se encarrega de ler todas as anotações e configurar permisos, validações, parâmetros, cooldowns, metrics, tab-complete e help automático.

---

Desfrute de um sistema de comandos totalmente declarativo, extensível e pronto para produção em Kotlin e Java!  