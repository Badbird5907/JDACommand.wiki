# What are bot owners
Bot owners are the 'owners' of the bot. They can have permissions to execute commands that are owner-only.

## Usage:
```java
//this adds a owner to the bot
JDACommand.addOwner(1234L); //params is the owner user id as a long.
```
```java
//this returns true if a user is a owner and false if they are not a owner.
JDACommand.isOwner(net.dv8tion.jda.api.entities.User); //pass through a user object.
```