# Sistema de Inventários

Este documento descreve o **Sistema de Inventários** do **TadeuBooter**, explicando seu funcionamento, estrutura e exemplos práticos de uso.

---

## Introdução

O **Sistema de Inventários** do **TadeuBooter** simplifica a criação, manipulação e exibição de inventários personalizados no Minecraft. Ele oferece suporte a diferentes tipos de inventários, incluindo:

- **Inventários Simples**
- **Inventários Globais**
- **Inventários Paginados**
- **Inventário da Bigorna**
- **Sistema de Atualização Dinâmica**
- **Suporte a Callbacks de Cliques**

### Por que usar esse sistema?

- **Facilidade**: Cria inventários rapidamente sem precisar lidar diretamente com `Inventory` e `ItemStack`.
- **Eficiência**: Otimizado para minimizar impacto no desempenho.
- **Personalização**: Suporte a visões globais e paginação de itens.
- **Callbacks e Eventos**: Manipula interações do jogador de forma intuitiva.

---

## Estrutura do Sistema

O sistema se baseia em **Inventários (`CustomInventoryImpl`)**, **Viewers (`ViewerImpl`)** e **Editores (`InventoryEditor`)**.

### Hierarquia
```
CustomInventoryImpl
├── GlobalInventory
├── PagedInventory
├── AnvilInventory
└── SimpleInventory

ViewerImpl
├── GlobalViewer
├── PagedViewer
├── AnvilViewer
└── SimpleViewer

InventoryEditor → Manipula os itens do inventário
```

### Principais Componentes

- **`CustomInventoryImpl`** → Base para qualquer inventário.
- **`Viewer` e `ViewerImpl`** → Gerencia a visão do jogador.
- **`InventoryEditor`** → Manipula itens dentro do inventário.
- **`InventoryItem`** → Representa itens com callbacks.
- **`InventoryManager`** → Gerencia inventários e viewers.

---

## Como Criar Inventários

### Criando um Inventário de Bigorna
```java
import com.github.zyypj.tadeuBooter.minecraft.inventories.inventory.impl.anvil.AnvilInventory;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;

public class MeuInventarioAnvil extends AnvilInventory {

    public MeuInventarioAnvil() {
        super("meuAnvil", "Renomeie seu item", new ItemStack(Material.PAPER));
        
        // Definir o comportamento ao receber um input
        this.setOnInput(input -> System.out.println("Jogador digitou: " + input));
        
        // Definir ações para eventos específicos
        this.setOnConfirm(player -> player.sendMessage("§aVocê confirmou a entrada!"));
        this.setOnCancel(player -> player.sendMessage("§cVocê cancelou a entrada."));
        this.setOnClose(player -> player.sendMessage("§eInventário fechado."));
    }
}
```

### Criando um Inventário Simples
```java
public class MeuInventario extends SimpleInventory {
    public MeuInventario() {
        super("meuInventario", "&6Meu Inventário", 27);
    }

    @Override
    protected void configureInventory(@NotNull Viewer viewer, @NotNull InventoryEditor editor) {
        InventoryItem item = InventoryItem.of(new ItemStack(Material.DIAMOND))
            .callback(ClickType.LEFT, event -> event.getPlayer().sendMessage("&aVocê clicou!"));
        
        editor.setItem(13, item); // Define um item no slot 13
    }
}
```

### Registrando e Abrindo
```java
MeuInventario inventario = new MeuInventario().init();
inventario.openInventory(player);
```

---

## Criando um Inventário Paginado

Inventários paginados permitem exibir listas grandes de itens, com suporte para navegação entre páginas.

```java
public class MeuInventarioPaginado extends PagedInventory {
    public MeuInventarioPaginado() {
        super("pagedInventory", "Inventário Paginado", 54);
    }

    @Override
    protected List<InventoryItemSupplier> createPageItems(@NotNull PagedViewer viewer) {
        List<InventoryItemSupplier> items = new ArrayList<>();
        for (int i = 0; i < 50; i++) {
            int finalI = i;
            items.add(() -> InventoryItem.of(new ItemStack(Material.GOLD_INGOT))
                .callback(ClickType.LEFT, event -> event.getPlayer().sendMessage("Item " + finalI)));
        }
        return items;
    }
}
```

### Abrindo com Paginação
```java
MeuInventarioPaginado pagedInventory = new MeuInventarioPaginado().init();
pagedInventory.openInventory(player);
```

---

## Criando um Inventário Global

Um inventário global permite que todos os jogadores vejam e interajam com o mesmo inventário.

```java
public class MeuInventarioGlobal extends GlobalInventory {
    public MeuInventarioGlobal() {
        super("globalInventory", "Inventário Global", 27);
    }

    @Override
    protected void configureInventory(@NotNull InventoryEditor editor) {
        InventoryItem item = InventoryItem.of(new ItemStack(Material.BEACON))
            .callback(ClickType.RIGHT, event -> event.getPlayer().sendMessage("&bItem global clicado!"));

        editor.setItem(13, item);
    }
}
```

### Abrindo para Todos os Jogadores
```java
MeuInventarioGlobal globalInventory = new MeuInventarioGlobal().init();
for (Player player : Bukkit.getOnlinePlayers()) {
    globalInventory.openInventory(player);
}
```

---

## Atualização Dinâmica de Inventário

Se quiser atualizar o inventário de um jogador após uma ação:
```java
meuInventario.updateInventory(player);
```
Se quiser atualizar todos os jogadores em um inventário global:
```java
globalInventory.updateInventory();
```

---

## 📩 Manipulando Cliques

Todos os itens podem ter callbacks personalizados:
```java
InventoryItem item = InventoryItem.of(new ItemStack(Material.DIAMOND_SWORD))
    .callback(ClickType.RIGHT, event -> event.getPlayer().sendMessage("&cAtaque especial ativado!"))
    .defaultCallback(event -> event.getPlayer().sendMessage("&eClique registrado!"));
```

---

## Construindo e Testando

1️⃣ **Adicione o TadeuBooter ao seu projeto**  
2️⃣ **Implemente suas classes de inventário**  
3️⃣ **Registre os inventários no servidor**  
4️⃣ **Teste e refine sua interface**

---

## Conclusão

O **Sistema de Inventários** do **TadeuBooter** fornece uma solução poderosa e flexível para a criação de GUIs personalizadas no Minecraft. Com suporte para inventários simples, globais e paginados, ele facilita a interação dos jogadores de forma eficiente e organizada.

Se precisar de mais detalhes, abra uma **Issue** no repositório!

