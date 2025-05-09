**Bem-vindo a biblioteca TadeuBooter. Este projeto tem como objetivo fornecer um booter para facilitar o desenvolvimento de sistemas para Minecraft e suas aplicações.**

***

# Como usar no seu projeto
### 1. Adicionando a Dependência
O **TadeuBooter** está disponível no [JitPack](https://jitpack.io/#zyypj/tadeuBooter/), facilitando sua integração com projetos que utilizam Maven ou Gradle.

### Maven
Adicione o repositório JitPack em ``pom.xml``:
```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>
```
E a dependência:
```xml
<dependency>
    <groupId>com.github.zyypj</groupId>
    <artifactId>tadeuBooter</artifactId>
    <version>1.9.2</version>
</dependency>
```

### Gradle
Adicione o repositório em ``build.gradle``:
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}
```
E a dependência:
```gradle
dependencies {
    implementation 'com.github.zyypj:tadeuBooter:1.9.2'
}
```

### 2. Relocate:
É obrigatório transferir todas packages e classes do booter para seu plugin na hora de builder, aqui está como você fará isso:

### Com Maven (Shade Plugin):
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
                                <shadedPattern>[SUA PACKAGE].relocated.tadeuBooter</shadedPattern> 
                            </relocation>
                        </relocations>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

### Com Gradle (Shadow Jar):
Adicione o plugin:
```gradle
plugins {
    id 'java'
    # Para java 1.8
    id("com.github.johnrengelman.shadow") version "7.1.0"
    # Para Java mais recentes
    id("com.gradleup.shadow") version "9.0.0-beta13"
}
```
Faça a configuração do plugin:
```gradle

shadowJar {
    relocate 'com.github.zyypj.tadeuBooter', '[SUA-PACKAGE].relocated.tadeuBooter'
}

tasks {
    build {
        dependsOn shadowJar
    }
}
```

### Extra: Versão BETA
O **tadeu booter** tem uma versão beta sempre disponível, para usar, use:

### Com Maven
```xml
<dependency>
  <groupId>com.github.zyypj</groupId>
  <artifactId>tadeuBooter</artifactId>
  <version>development-SNAPSHOT</version>
</dependency>
```

### Com Gradle
```gradle
dependencies {
  implementation 'com.github.zyypj:tadeuBooter:development-SNAPSHOT'
}
```

***

# Agradecimentos
Obrigado ao [syncwrld](https://github.com/syncwrld) pela disponibilidade da base do booter e de alguns códigos.

***

# Contribuições e Feedback
Contribuições são bem-vindas! Se encontrar problemas ou tiver sugestões de melhorias, sinta-se à vontade para abrir uma [issue](https://github.com/zyypj/tadeuBooter/issues) ou enviar um [pull request](https://github.com/zyypj/tadeuBooter/pulls).