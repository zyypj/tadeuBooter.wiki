# Sistema de Comandos via Anotações

Este módulo fornece um sistema de comandos baseado em anotações para plugins Bukkit/Spigot, permitindo definir comandos, subcomandos e autocompleção de forma simples e sem boilerplate.

---

## Estrutura de Pacotes

```
com.github.zyypj.tadeuBooter.api.minecraft.command
├── annotation
│   ├── Command.kt        # @Command
│   ├── Execute.kt        # @Execute
│   ├── SubCommand.kt     # @SubCommand
│   └── TabComplete.kt    # @TabComplete
└── core
    └── CommandRegister.kt # registro de instâncias anotadas
```

---

## Instalação

1. Adicione a dependência Reflections (para varredura de anotações) no seu **build.gradle** ou **pom.xml**:
   ```groovy
   implementation 'org.reflections:reflections:0.10.2'
   ```
2. Inclua o módulo de comandos `tadeuBooter` no classpath do seu plugin.

---

## Anotações Disponíveis

### @Command
Anota uma classe como comando principal.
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
Marca o método executor de comando. Deve ter assinatura `(CommandSender, Array<String>) -> Boolean`.
```kotlin
@Target(FUNCTION)
@Retention(RUNTIME)
annotation class Execute
```

### @SubCommand
Define um método como subcomando.
```kotlin
@Target(FUNCTION)
@Retention(RUNTIME)
annotation class SubCommand(
    val name: String,
    val permission: String = "",
    val permissionMessage: String = "§cVocê não tem permissão para usar este subcomando."
)
```

### @TabComplete
Indica método de autocompleção para comando raiz ou subcomando.
```kotlin
@Target(FUNCTION)
@Retention(RUNTIME)
annotation class TabComplete(
    val forSub: String = ""   // vazio = raiz
)
```

---

## Definindo Comandos

Exemplo de uso em **Kotlin**:
```kotlin
@Command(
  name = "warp",
  description = "Gerencia warps",
  usage = "/warp <sub> [args]",
  aliases = ["tp"],
  permission = "myplugin.warp",
  permissionMessage = "§cVocê não tem permissão para usar o /warp."
)
class WarpCommand {

  @Execute
  fun onRoot(sender: CommandSender, args: Array<String>): Boolean {
    sender.sendMessage("Uso: /warp add|remove|list")
    return true
  }

  @SubCommand(
    name = "add",
    permission = "myplugin.warp.add",
    permissionMessage = "§cVocê não pode adicionar warps."
  )
  @Execute
  fun onAdd(sender: CommandSender, args: Array<String>): Boolean {
    // lógica de criação
    return true
  }

  @TabComplete(forSub = "")
  fun completeRoot(sender: CommandSender, args: Array<String>): List<String> =
    listOf("add","remove","list").filter { it.startsWith(args.getOrNull(0) ?: "") }

  @TabComplete(forSub = "remove")
  fun completeRemove(sender: CommandSender, args: Array<String>): List<String> =
    WarpManager.list(sender.uniqueId).filter { it.startsWith(args.getOrNull(0) ?: "") }
}
```

Exemplo em **Java**:
```java
@Command(name = "home", permission = "myplugin.home")
public class HomeCommand {

  @Execute
  public boolean onRoot(CommandSender sender, String[] args) { /* ... */ }

  @SubCommand(name = "set", permission = "myplugin.home.set")
  @Execute
  public boolean onSet(CommandSender sender, String[] args) { /* ... */ }

  @TabComplete(forSub = "set")
  public List<String> completeSet(CommandSender sender, String[] args) { /* ... */ }
}
```

---

## Registro de Comandos

No método `onEnable()` do seu plugin, chame:
```kotlin
override fun onEnable() {
  CommandRegister.registerCommands(
    this,
    WarpCommand(),
    TeleportCommand(),
    HomeCommand()
  )
}
```
Isso registra cada instância anotada, lendo suas anotações e criando comandos no servidor.

---

## Permissões e Mensagens

- **Comando raiz**: controle via `permission` e `permissionMessage` em `@Command`.
- **Subcomando**: define `permission` e `permissionMessage` em `@SubCommand`.
- Ao faltar permissão, a mensagem customizada é enviada e a execução para.

---

## Autocompleção (Tab-Complete)

- Métodos anotados com `@TabComplete(forSub="")` fornecem sugestões de subcomandos.
- `@TabComplete(forSub="nome")` fornece sugestões para argumentos do subcomando.
- Subcomandos são filtrados automaticamente de acordo com permissões.

---

## Interoperabilidade com Java

- Use as mesmas anotações em classes Java.
- Chame `CommandRegister.registerCommands(this, new SeuHandler())` no `onEnable()`.

---

## Resumo

Este sistema permite definir comandos de forma declarativa, usando anotações, sem `plugin.yml` ou implementação manual de `CommandExecutor`. É leve, extensível e funciona em Kotlin e Java.