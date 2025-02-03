# TadeuBooter

Bem-vindo ao repositório **TadeuBooter**. Este projeto tem como objetivo fornecer um booter para gerenciamento de diversas funções dentro do ambiente Minecraft e suas aplicações.

---

## Como Usar no Seu Projeto

### 1. Adicionando a Dependência

O **TadeuBooter** está disponível no [[JitPack](https://jitpack.io/)](https://jitpack.io/), facilitando sua integração com projetos que utilizam Maven ou Gradle.

#### Maven
Adicione o repositório JitPack ao `pom.xml`:
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```
E a dependência:
```xml
<dependency>
    <groupId>com.github.zyypj</groupId>
    <artifactId>tadeuBooter</artifactId>
    <version>1.3.0</version>
</dependency>
```

#### Gradle
Adicione o repositório no `build.gradle`:
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}
```
E a dependência:
```gradle
dependencies {
    implementation 'com.github.zyypj:tadeuBooter:1.3.0'
}
```

### 2. Relocate: OBRIGATÓRIO

#### Com Gradle (Shadow Plugin)
```gradle
plugins {
    id 'java'
    id("com.github.johnrengelman.shadow") version "7.1.0"
}

group = 'com.github.zyypj'
version = '1.0'

repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.zyypj:tadeuBooter:1.3.0'
}

shadowJar {
    relocate 'com.github.zyypj.tadeuBooter', 'com.github.zyypj.lcteams.relocated.tadeuBooter'
    minimize()
}

tasks {
    build {
        dependsOn shadowJar
    }
}
```

#### Com Maven (Shade Plugin)
```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-shade-plugin</artifactId>
            <version>3.4.1</version>
            <executions>
                <execution>
                    <phase>package</phase>
                    <goals>
                        <goal>shade</goal>
                    </goals>
                    <configuration>
                        <relocations>
                            <relocation>
                                <pattern>com.github.zyypj.tadeuBooter</pattern>
                                <shadedPattern>com.github.zyypj.lcteams.relocated.tadeuBooter</shadedPattern>
                            </relocation>
                        </relocations>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

---

## Estrutura do Projeto

### Funcionalidades Principais
- **Gerenciamento de Scoreboard**: Suporte para integração com diferentes sistemas e personalização avançada.
- **Manipulação de Texto**: Construção de mensagens estilizadas, barras de progresso e formatação de textos.
- **Sistema de Atualização**: Atualizador automático para garantir que o booter esteja sempre atualizado.
- **Gerenciamento de Pacotes**: Utiliza **ProtocolLib** para manipulação avançada de pacotes, incluindo animações, hologramas e partículas.
- **Sistema de Banco de Dados**: Suporte a MySQL e SQLite para armazenar e recuperar informações de forma eficiente.
- **Serialização de Dados**: Métodos para salvar e carregar informações de inventário, localização e outras estruturas complexas.
- **Utilitários para Desenvolvimento**: Inclui cache, ferramentas de depuração e gerenciamento de requisições HTTP.

📌 **A manipulação de pacotes requer ProtocolLib para funcionamento adequado.**

---

## Documentação em Desenvolvimento
Este repositório está em construção e em breve terá explicações detalhadas sobre o uso de cada funcionalidade.

---

## Agradecimentos
Obrigado ao [**[syncwrld](https://github.com/syncwrld)**](https://github.com/syncwrld) pela disponibilidade de alguns códigos.

---

## Contribuições e Feedback
Contribuições são bem-vindas! Se encontrar problemas ou tiver sugestões de melhorias, sinta-se à vontade para abrir uma [[issue](https://github.com/zyypj/tadeuBooter/issues)](https://github.com/zyypj/tadeuBooter/issues) ou enviar um [[pull request](https://github.com/zyypj/tadeuBooter/pulls)](https://github.com/zyypj/tadeuBooter/pulls).

---

## Links úteis

- [[JitPack - TadeuBooter](https://jitpack.io/#zyypj/tadeuBooter/v0.5)](https://jitpack.io/#zyypj/tadeuBooter/v0.5)
- [[Repositório no GitHub](https://github.com/zyypj/tadeuBooter)](https://github.com/zyypj/tadeuBooter)

---

# Lembrando, eu sou o Tadeu :D