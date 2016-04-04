### How to use CEX  
  
## Setup:  
• Add CEX.jar to your /plugins/ folder  
• Eclipse: add CEX.jar as an external jar File  
  
## Usage:  
`public class MyExecutor {`

	`@Command(format="/punish <player>")`
	`public void punishCommand(CommandSender sender, Results res){`

		`Player p = res.getPlayer(0);`
		`p.damage(5);`

	`}`

`}`