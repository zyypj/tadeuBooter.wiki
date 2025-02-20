# Sistema de ScoreBoard

Este documento explica como utilizar o **sistema de ScoreBoard** do **TadeuBooter**, permitindo que seu plugin crie e gerencie placares personalizados para jogadores no Minecraft.

---

## Introdução

O sistema de ScoreBoard foi desenvolvido para oferecer uma solução eficiente e compatível com múltiplas versões do Minecraft, garantindo um placar dinâmico e interativo para os jogadores.

### Por que usar esse sistema?
- **Compatibilidade com múltiplas versões** do Minecraft.
- **Interface simples e intuitiva** para gerenciar títulos e linhas.
- **Uso eficiente de pacotes** para evitar impacto no desempenho.
- **Suporte a prefixos e sufixos** para otimização de mensagens longas.

---

## Como Funciona?

O sistema segue os seguintes passos:
1. **Criação de uma instância do ScoreBoard** associada a um jogador.
2. **Definição de um título para o placar**.
3. **Atualização das linhas de exibição**.
4. **Envio de pacotes para atualizar o placar dinamicamente**.

### 🔹 Estrutura do Sistema
1. **`ScoreBoardBase`** - Classe base que gerencia a lógica fundamental do placar.
2. **`ScoreBoardReflection`** - Gerencia a compatibilidade entre versões do Minecraft.
3. **`ScoreBoard`** - Implementação específica que adiciona métodos de atualização de título e linhas.

### 🔹 Principais Funcionalidades
- **Atualização eficiente do placar** para evitar piscadas na tela.
- **Suporte a diferentes versões do Minecraft**.
- **Verificação automática do tamanho das mensagens** para evitar erros.
- **Suporte a cores e formatação via `ChatColor`**.

---

## Como Usar?

### 1️⃣ Criando um ScoreBoard para um Jogador

Para exibir um placar para um jogador específico, crie uma instância da classe `ScoreBoard` passando o jogador como argumento:

```java
Player player = Bukkit.getPlayer("JogadorExemplo");
if (player != null) {
    ScoreBoard scoreBoard = new ScoreBoard(player);
    scoreBoard.updateTitle(ChatColor.GREEN + "Meu Placar");
    scoreBoard.updateLines(
        "",  
        "§eKills: §c10",
        "§eDeaths: §c5"
    );
}
```

### 2️⃣ Atualizando o Título do ScoreBoard

Para alterar o título do placar dinamicamente, utilize:

```java
scoreBoard.updateTitle(ChatColor.BLUE + "Novo Título");
```

### 3️⃣ Atualizando as Linhas do ScoreBoard

Para modificar as informações exibidas no placar, use:

```java
scoreBoard.updateLines(
    "§eCoins: §6500",
    "§eRank: §bDiamante"
);
```

### 4️⃣ Restrições de Comprimento

- **Antes da versão 1.13**: O título deve ter no máximo **32 caracteres** e cada linha **30 caracteres**.
- **Versão 1.13 ou superior**: O limite aumenta para **1024 caracteres** por linha.
- **O sistema automaticamente ajusta e divide mensagens longas**, mas é recomendável mantê-las dentro dos limites.

---

## Conclusão

O **sistema de ScoreBoard** do **TadeuBooter** oferece uma solução eficiente para gerenciar placares personalizados em servidores Minecraft. Com suporte a múltiplas versões e otimizações para desempenho, ele permite criar placares dinâmicos e responsivos para qualquer servidor.

Caso tenha dúvidas ou precise de mais detalhes, entre em contato ou abra uma **Issue** no repositório!

