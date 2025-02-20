# Utilitários

Este documento descreve os utilitários disponíveis no **TadeuBooter**, explicando seu funcionamento, razões para usá-los, suas funcionalidades, estrutura e exemplos práticos de uso.

---

## Introdução

Os utilitários do **TadeuBooter** fornecem funcionalidades úteis para o desenvolvimento de plugins Minecraft, tornando a manipulação de itens, títulos, números, cooldowns e mensagens mais intuitiva e eficiente.

### Por que usar esses utilitários?
- **Facilidade de Uso**: API intuitiva para agilizar o desenvolvimento.
- **Redução de Código Repetitivo**: Funções encapsuladas evitam reimplementação de lógica comum.
- **Compatibilidade**: Implementações otimizadas para Bukkit/Spigot/Paper.
- **Eficiência**: Métodos otimizados para reduzir impacto no desempenho do servidor.

---

## Como Funciona?

Cada utilitário encapsula operações específicas, permitindo fácil manipulação de diferentes aspectos do jogo.

### 🔹 Estrutura do Sistema
1. **`TitleBuilder`**: Envia títulos personalizados para jogadores.
2. **`NumberFormat`**: Formata números com sufixos de abreviação.
3. **`ItemBuilder`**: Facilita a criação e personalização de itens no Minecraft.
4. **`CooldownController`**: Gerencia cooldowns para jogadores.
5. **`ActionBarBuilder`**: Envia mensagens no Action Bar para jogadores.
6. **`HologramBuilder`**: Gerencia a criação e atualização de hologramas no Minecraft.

### 🔹 Principais Funcionalidades
- **Enviar títulos personalizados** com `TitleBuilder`.
- **Formatar números automaticamente** com `NumberFormat`.
- **Criar e modificar itens** de maneira simples com `ItemBuilder`.
- **Gerenciar cooldowns** de habilidades ou comandos com `CooldownController`.
- **Enviar mensagens para o Action Bar** com `ActionBarBuilder`.
- **Criar hologramas customizados** para exibir informações visuais no jogo com `HologramBuilder`.

---

## Como Foi Implementado?

Cada classe foi implementada para fornecer uma interface amigável e funcional, utilizando APIs internas do Bukkit/Spigot e técnicas de reflexão quando necessário.

**Padrões Utilizados:**
- **Encapsulamento**: Mantém a lógica bem organizada e reutilizável.
- **Fluent API**: Métodos retornam a própria instância para facilitar o encadeamento de chamadas.
- **Reflexão** (TitleBuilder): Para compatibilidade com diferentes versões do Minecraft.

### 🔹 Código Base das Classes Principais

#### `TitleBuilder`
Permite enviar títulos e subtítulos personalizados para jogadores.
```java
TitleBuilder title = new TitleBuilder()
    .setTitle("&6Bem-vindo ao servidor!")
    .setSubtitle("&7Divirta-se jogando.")
    .setFadeInTime(20)
    .setStayTime(60)
    .setFadeOutTime(20);

title.send(jogador);
```

#### `NumberFormat`
Formata números de maneira intuitiva.
```java
String formatted = NumberFormat.format(1234567); // Retorna "1.2M"
```

#### `ItemBuilder`
Facilita a criação e personalização de itens.
```java
ItemStack item = new ItemBuilder(Material.DIAMOND_SWORD)
    .setDisplayName("&bEspada Lendária")
    .setGlow(true)
    .addEnchant(Enchantment.DAMAGE_ALL, 5)
    .setLore("&7Uma espada poderosa!", "&eForjada por mestres.")
    .build();
```

#### `CooldownController`
Gerencia cooldowns para jogadores.
```java
CooldownController cooldown = CooldownController.getCooldownController(jogador);
cooldown.createCooldown("habilidade", 10);
if (cooldown.isInCooldown("habilidade")) {
    long tempoRestante = cooldown.getCooldown("habilidade");
}
```

#### `ActionBarBuilder`
Envia mensagens para a barra de ação do jogador.
```java
new ActionBarBuilder().sendActionBar("&aVocê ganhou 100 moedas!", jogador);
```

#### `HologramBuilder`
Gerencia hologramas personalizados no Minecraft, permitindo exibir textos flutuantes acima de locais específicos.
```java
Location location = jogador.getLocation().add(0, 2, 0);
UUID hologramId = HologramBuilder.createHologram(location, Arrays.asList(
    "&aHolograma de Teste",
    "&bCriado pelo HologramBuilder",
    "&ePosição: " + location.getBlockX() + ", " + location.getBlockY() + ", " + location.getBlockZ()
));
```
Também é possível atualizar ou remover um holograma existente:
```java
HologramBuilder.updateHologram(hologramId, Arrays.asList("&cTexto atualizado!"));
HologramBuilder.removeHologram(hologramId);
```

---

## Como Usar?

### 1️⃣ Adicionando ao seu código

Importe a classe necessária no seu projeto e utilize os métodos disponíveis. Todas as classes seguem um padrão de **Fluent API**, permitindo chamadas encadeadas.

### 2️⃣ Testando no Servidor

Compile seu plugin e execute no Spigot/Paper. Os utilitários funcionam de forma eficiente em qualquer versão compatível.

---

## Conclusão

Os utilitários do **TadeuBooter** facilitam a manipulação de elementos essenciais no desenvolvimento de plugins para Minecraft. Com métodos intuitivos e eficientes, eles reduzem a complexidade do código e melhoram a produtividade.

Caso tenha dúvidas ou precise de mais detalhes, fique à vontade para abrir uma **Issue** no repositório!