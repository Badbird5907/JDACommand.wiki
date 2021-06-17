# Getting Started:
## Add The Dependency:
### Maven:
```xml
<dependency>
    <groupId>net.badbird5907</groupId>
    <artifactId>JDACommand</artifactId>
    <version>1.4.0-REL</version>
</dependency>
```
### Gradle:
```groovy
dependencies{
    implementation 'net.badbird5907:JDACommand:1.4.0-REL'
}
```
### Classpath/jar
1. Download the jar at https://github.com/Badbird-5907/JDACommand/releases/
2. Add the jar to your classpath
## Writing The Application
This is a quick example bot that says "Hello World" when you send "!Hello"
```java
import net.badbird5907.jdacommand.Command;
import net.badbird5907.jdacommand.JDACommand;
import net.dv8tion.jda.api.JDA;
import net.dv8tion.jda.api.JDABuilder;
import net.dv8tion.jda.api.entities.MessageChannel;

public class YourClass {
    public static void main(String[] args) {
        JDA jda = new JDABuilder.create("token").build;
        //JDACommand command = new JDACommand("PREFIX", jda);
        JDACommand command = new JDACommand("!", jda);
        command.init();
        command.registerCommand(new YourCommandClass("Hello", "Responds With \"Hello World\""));
    }
}

public class YourCommandClass extends Command {
    public YourCommandClass(String name, String description) {
        super(name, description);
    }

    @Override
    protected void execute(String[] args, CommandEvent event, User author, Guild guild, MessageChannel channel) {
        channel.sendMessage("Hello World").queue();
    }
}
```