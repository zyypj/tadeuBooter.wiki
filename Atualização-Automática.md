# Sistema de Atualização Automática

Este documento descreve o sistema de atualização automática do **TadeuBooter**, explicando seu funcionamento, razões para usá-lo, suas funcionalidades, estrutura e exemplos práticos de uso.

---

## Introdução

O sistema de atualização automática do **TadeuBooter** permite que o plugin verifique e baixe novas versões automaticamente, garantindo que esteja sempre atualizado sem a necessidade de downloads manuais.

### Por que usar esse sistema?
- **Automação Completa**: Verifica e baixa atualizações sem intervenção manual.
- **Segurança**: Baixa a versão correta do plugin a partir de um servidor confiável.
- **Facilidade de Integração**: Pode ser adicionado a qualquer plugin com pouca configuração.
- **Notificação por Logs**: Informa o administrador sobre o progresso e possíveis erros no processo de atualização.

---

## Como Funciona?

O sistema realiza três etapas principais:
1. **Verificação da Versão**: Obtém a versão mais recente de um servidor remoto.
2. **Comparação**: Compara a versão atual com a mais recente disponível.
3. **Download da Atualização**: Caso haja uma versão mais recente, baixa o novo arquivo para ser aplicado na próxima reinicialização.

### 🔹 Estrutura do Sistema
1. **`AutoUpdater`**: Classe principal que gerencia o processo de atualização.
2. **`Request`**: Utilizada para obter a versão mais recente do plugin.

### 🔹 Principais Funcionalidades
- **Verificar atualizações** automaticamente.
- **Baixar a nova versão do plugin** caso necessário.
- **Registrar logs detalhados** sobre o processo de atualização.
- **Garantir que o download ocorra de uma fonte confiável.**

---

## Como Foi Implementado?

A implementação utiliza a classe `HttpURLConnection` para buscar a versão mais recente e baixar a atualização. O código foi projetado para ser eficiente e confiável.

**Padrões Utilizados:**
- **Encapsulamento**: Mantém as operações de atualização organizadas.
- **Tratamento de Exceções**: Lida com possíveis falhas na verificação e download.
- **Gerenciamento de Recursos**: Usa `try-with-resources` para garantir fechamento correto de streams.

### 🔹 Código Base das Classes Principais
#### `AutoUpdater`
Gerencia a verificação e download de atualizações.
```java
public class AutoUpdater {
    private final String currentVersion;
    private final String updateCheckUrl;
    private final String downloadUrl;
    private final File pluginFile;
    private final Logger logger;

    public AutoUpdater(String currentVersion, String updateCheckUrl, String downloadUrl, File pluginFile, Logger logger) {
        this.currentVersion = currentVersion;
        this.updateCheckUrl = updateCheckUrl;
        this.downloadUrl = downloadUrl;
        this.pluginFile = pluginFile;
        this.logger = logger;
    }

    public void checkAndUpdate() { ... }
    private String getLatestVersion() { ... }
    private boolean isUpToDate(String latestVersion) { ... }
    private boolean downloadUpdate() { ... }
}
```

---

## Como Usar?

### 1️⃣ Criando uma Instância do Atualizador

```java
Logger logger = Logger.getLogger("Updater");
File pluginFile = new File("plugins/TadeuBooter.jar");
AutoUpdater updater = new AutoUpdater("1.0", "https://servidor.com/version.txt", "https://servidor.com/TadeuBooter.jar", pluginFile, logger);
```

### 2️⃣ Verificando e Baixando Atualizações
```java
updater.checkAndUpdate();
```

### 3️⃣ Verificando Logs
O sistema informará via console se a atualização foi bem-sucedida ou se houve erros.

---

## Conclusão

O sistema de atualização automática do **TadeuBooter** garante que o plugin esteja sempre na versão mais recente de forma eficiente e segura. Ele automatiza o processo de verificação e download, reduzindo a necessidade de intervenção manual.

Caso tenha dúvidas ou precise de mais detalhes, fique à vontade para abrir uma **Issue** no repositório!
