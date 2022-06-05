# Getting Started:
## Add The Dependency:
### Maven:
```xml
<dependency>
    <groupId>net.badbird5907</groupId>
    <artifactId>JDACommand</artifactId>
    <version>4.0.1-REL</version>
</dependency>
```
### Gradle:
```groovy
dependencies{
    implementation 'net.badbird5907:JDACommand:4.0.1-REL'
}
```

# Important
To allow command argument names to work correctly, you need to pass `-parameters` to your compiler <br/>
Maven:
```xml
<plugins>
    <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>${maven-compiler-plugin.version}</version>
        <configuration>
            <parameters>true</parameters>
        </configuration>
    </plugin>
</plugins>
```
Gradle:
```groovy
compileJava {
    options.compilerArgs << '-parameters'
}
```

### Classpath/jar
1. Download the jar at https://github.com/Badbird5907/JDACommand/releases/
2. Add the jar to your classpath
## Writing The Application
This is a quick example bot that says "Hello World" when you use "/hello":

# Usage:

## Recommended usage:
```java
public class YourClass {
    public static void main(String[] args) {
        JDA jda = JDABuilder.createDefault("token").build();
        JDACommand command = new JDACommand(jda);
        command.registerCommandsInPackage("your.package.commands");
    }
}

//in package your.package.commands
public class ExampleCommand {
    @Command(name = "hello", description = "Replies with \"Hello!\"")
    public void hello(CommandContext ctx, @Sender User sender) {
        ctx.reply("Hello, " + sender.getAsTag() + "!");
    }
}
```
## Manually registering commands

```java
public class YourClass {
    public static void main(String[] args) {
        JDA jda = JDABuilder.createDefault("token").build();
        JDACommand command = new JDACommand(jda);
        command.registerCommand(new ExampleCommand());
    }
}
```