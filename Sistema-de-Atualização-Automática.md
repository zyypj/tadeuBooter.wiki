# Sistema de Atualização Automática

Este documento descreve o sistema de atualização automática do **TadeuBooter**, explicando seu funcionamento, razões para usá-lo, suas funcionalidades, estrutura e exemplos práticos de uso.

---

## Introdução

O **AutoUpdater** é um sistema de atualização automática que permite verificar e baixar novas versões do plugin sem a necessidade de intervenção manual.

### Por que usar esse sistema?
- **Automação Completa**: Verifica e baixa atualizações automaticamente.
- **Segurança**: Garante que o plugin esteja sempre atualizado com a versão mais recente.
- **Facilidade de Integração**: Simples de implementar em qualquer plugin.
- **Notificação por Logs**: Informações detalhadas sobre cada etapa do processo.

---

## Como Funciona?

O sistema segue os seguintes passos:
1. **Verificação da Versão**: Obtém a versão mais recente do plugin a partir de um servidor remoto.
2. **Comparação**: Compara a versão atual com a mais recente disponível.
3. **Download da Atualização**: Caso uma versão mais recente esteja disponível, baixa o novo arquivo.

### 🔹 Estrutura do Sistema
1. **`AutoUpdater`** - Classe principal que gerencia o processo de atualização.
2. **`Request`** - Classe auxiliar para fazer requisições HTTP.

### 🔹 Principais Funcionalidades
- **Verificar automaticamente a versão mais recente**.
- **Baixar e armazenar a nova versão do plugin**.
- **Registrar logs detalhados sobre o processo de atualização**.
- **Garantir que o download ocorra de uma fonte confiável**.

---

## Como Usar?

### 1️⃣ Criando uma Instância do Atualizador

No seu plugin principal, adicione o seguinte código no `onEnable()`:

```java
@Override
public void onEnable() {
    File pluginFile = new File("plugins/TadeuBooter.jar");
    AutoUpdater updater = new AutoUpdater(
        "1.0", 
        "https://servidor.com/version.txt", 
        "https://servidor.com/TadeuBooter.jar", 
        pluginFile, 
        getLogger()
    );
    updater.checkAndUpdate();
}
```

### 2️⃣ Funcionamento do Processo de Atualização

Ao iniciar o servidor, o sistema verificará se há uma nova versão disponível. Caso sim, ele baixará automaticamente e armazenará o novo arquivo na pasta `/plugins/`.

Exemplo de saída no console:
```
[INFO] Verificando atualizações...
[INFO] Nova versão encontrada: 1.1. Iniciando atualização...
[INFO] Atualização baixada com sucesso para: plugins/
[INFO] Atualização concluída com sucesso. Reinicie o servidor para aplicar.
```

Caso já esteja atualizado:
```
[INFO] O plugin já está na versão mais recente: 1.0
```

---

## Conclusão

O **AutoUpdater** simplifica o processo de atualização do **TadeuBooter**, garantindo que seu plugin esteja sempre atualizado de forma automática, segura e eficiente.

Caso tenha dúvidas ou precise de mais informações, entre em contato ou abra uma **Issue** no repositório!