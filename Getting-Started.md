# Getting Started:
## Add The Dependency:
### Maven:
```xml
<dependency>
    <groupId>net.badbird5907</groupId>
    <artifactId>JDACommand</artifactId>
    <version>2.0.0-REL</version>
</dependency>
```
### Gradle:
```groovy
dependencies{
    implementation 'net.badbird5907:JDACommand:2.0.0-REL'
}
```
### Classpath/jar
1. Download the jar at https://github.com/Badbird-5907/JDACommand/releases/
2. Add the jar to your classpath
## Writing The Application
This is a quick example bot that says "Hello World" when you send "!Hello":

### Usage:

## Recommended usage:
```java
import net.badbird5907.jdacommand.Command;
import net.badbird5907.jdacommand.CommandBase;
import net.badbird5907.jdacommand.JDACommand;
import net.dv8tion.jda.api.JDA;
import net.dv8tion.jda.api.JDABuilder;
import net.dv8tion.jda.api.entities.MessageChannel;

public class YourClass {
    public static void main(String[] args) {
        JDA jda = new JDABuilder.create("token").build;
        JDACommand command = new JDACommand("prefix", jda);
        command.registerCommandsInPackage("your.package.commands");
    }
}

//in package your.package.commands
public class YourCommandClass extends CommandBase {
    @Command(name = "hello",description = "Responds with \"Hello World!\"")
    protected void execute(String[] args, CommandEvent event, User author, Member member, Guild guild, MessageChannel channel) {
        channel.sendMessage("Hello World!").queue();
    }
}
public class YourCommandClass1 extends CommandBase {
    @Command(name = "hello1",description = "Responds with \"Hello World!\"")
    protected void execute(String[] args, CommandEvent event, User author, Member member, Guild guild, MessageChannel channel) {
        channel.sendMessage("Hello World! (1)").queue();
    }
}
public class YourCommandClass2 extends CommandBase {
    @Command(name = "hello2",description = "Responds with \"Hello World!\"")
    protected void execute(String[] args, CommandEvent event, User author, Member member, Guild guild, MessageChannel channel) {
        channel.sendMessage("Hello World! (2)").queue();
    }
}
```
## Manually registering commands

```java
import net.badbird5907.jdacommand.Command;
import net.badbird5907.jdacommand.CommandBase;
import net.badbird5907.jdacommand.JDACommand;
import net.dv8tion.jda.api.JDA;
import net.dv8tion.jda.api.JDABuilder;
import net.dv8tion.jda.api.entities.MessageChannel;

public class YourClass {
    public static void main(String[] args) {
        JDA jda = new JDABuilder.create("token").build;
        JDACommand command = new JDACommand("prefix", jda);
        command.registerCommand(new YourCommandClass());
    }
}

public class YourCommandClass extends CommandBase {
    @Command(name = "hello",description = "Responds with \"Hello World!\"")
    protected void execute(String[] args, CommandEvent event, User author, Member member, Guild guild, MessageChannel channel) {
        channel.sendMessage("Hello World!").queue();
    }
}
```