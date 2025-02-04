# Sistema de Dependências

Este documento explica como utilizar o **sistema de download de dependências** do **TadeuBooter**, permitindo que seu plugin baixe e carregue automaticamente dependências como o **ProtocolLib** sem necessidade de instalação manual.

---

## Introdução

O sistema de gerenciamento de dependências foi desenvolvido para facilitar a adição de bibliotecas essenciais ao seu plugin sem que o administrador precise baixá-las manualmente. Isso garante que todas as dependências sejam resolvidas no momento da inicialização.

### Por que usar esse sistema?
- **Automatiza o processo** de instalação de dependências.
- **Evita erros** causados por falta de bibliotecas necessárias.
- **Reduz a necessidade de suporte** para administração de servidores.
- **Garante compatibilidade** carregando versões corretas.

---

## Como Funciona?

O sistema segue os seguintes passos:
1. **Lê um arquivo JSON** contendo as dependências necessárias.
2. **Verifica se a dependência já está instalada** na pasta `/plugins/`.
3. **Caso não esteja instalada**, faz o download a partir do link informado no JSON.
4. **Carrega a dependência automaticamente** para ser usada pelo plugin.

### 🔹 Estrutura do Sistema
1. **`DependencyInfo`** - Representa informações sobre a dependência (nome, versão, link de download).
2. **`Dependency`** - Gerencia o download e carregamento das dependências.
3. **`Dependencies`** - Lê a configuração JSON e enfileira dependências para download.

### 🔹 Principais Funcionalidades
- **Baixar e carregar dependências automaticamente**.
- **Verifica se o plugin já está instalado** antes de tentar baixá-lo.
- **Executa downloads assíncronos** para não travar o servidor.
- **Sistema de log** para acompanhar os downloads.

---

## Como Usar?

### 1️⃣ Criando o Arquivo JSON

Crie um arquivo chamado `dependencies.json` dentro da pasta do seu plugin e adicione a seguinte estrutura:

```json
{
    "ProtocolLib": [
        "ProtocolLib",
        "5.1.0",
        "https://download-link.com/protocollib-5.1.0.jar"
    ]
}
```

- **Primeiro valor:** Nome da dependência.
- **Segundo valor:** Versão desejada.
- **Terceiro valor:** URL para download.

### 2️⃣ Carregando Dependências no Plugin

Dentro do seu plugin principal (`onEnable()`), use o seguinte código para carregar as dependências automaticamente:

```java
@Override
public void onEnable() {
    File jsonFile = new File(getDataFolder(), "dependencies.json");
    if (!jsonFile.exists()) {
        getLogger().warning("Nenhum arquivo de dependências encontrado.");
        return;
    }
    
    Dependency.setPlugin(this);
    Dependencies dependencies = Dependencies.of(this);
    Dependency[] loadedDependencies = Dependencies.of(jsonFile);
    dependencies.queue(loadedDependencies);
    dependencies.runQueue();
    
    getLogger().info("Todas as dependências foram carregadas com sucesso!");
}
```

### 3️⃣ Verificando a Instalação do ProtocolLib

Após iniciar o servidor, verifique o console. Se o **ProtocolLib** já estiver instalado, ele não será baixado novamente. Caso contrário, o sistema fará o download e carregamento automático.

Exemplo de log:
```
[DependencyLoader] Dependência já existe: ProtocolLib v5.1.0
```
Ou, se for baixada:
```
[DependencyLoader] Downloaded: ProtocolLib v5.1.0 - Time: 2s - Size: 1.2 MB
```

---

## Conclusão

O **sistema de gerenciamento de dependências** do **TadeuBooter** é uma solução eficiente para automatizar o download e carregamento de bibliotecas essenciais, garantindo maior compatibilidade e facilidade para administradores de servidores.

Caso tenha dúvidas ou precise de mais detalhes, entre em contato ou abra uma **Issue** no repositório!