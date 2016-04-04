### How to use CEX - CommandExecutor  
  
## Setup:  
• Add CEX.jar to your /plugins/ folder  
• Eclipse: add CEX.jar as an external jar File  
  
## Usage:  
In this example we are gonna make a punish command.  
To use CEX you need to create a method with the following parameters:  

**Method Decleration**  
`public void punishPlayer(CommandSender sender, Results res){}`    
The CommandSender object is the one who executed the command.    
The Results object is an object where you can get his parameters from.    
    
Now you need to make an annotation above the method:    
**Annotation**  
`@Command(format="/punish <player>")`    
The Command annotation has the _parameter format_. There you tell CEX the _name_ and _parameters_ of your command.    
In this example our command name is **"punish"** and we expect only ONE parameter which must be a **player**.