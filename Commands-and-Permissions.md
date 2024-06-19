# Instructions
Permission: pf.admin for all permissions   
[] = Optional      
{} = Mandatory     
|| = Or  

# Ranks
Usage: must give player permission for each rank   
permission: pf.ranks.{rankName}   
###  Rankup
Command: /rankup    
Usage: players use this to rankup   
Permission: pf.rankup 
### Rankup Others
Command: /rankup {player}  
Usage: force rank other players   
Permission: pf.rankup.others   
### Rank List
Command: /ranks
Usage: gives a list of all ranks available   
Permission: pf.rankup.others  
### Rank Info
Command: /rank
Usage: gives information about current rank   
Permission: pf.rank   
# Shop  
Usage: must give player permission for each shop   
permission: pf.shops.{shopName}     
### Sell
Command: /sell    
Usage: ability to sell to current shop   
Permission: pf.sell   
### Sell Others
Command: /sell {player} [shopName]   
Usage: ability to sell to current shop   
Permission: pf.sell.others   
### Prices
Command: /prices {shopName}   
Usage: opens a GUI with price information about the shop   
Permission: pf.prices   
# Prison Foundations
### Mines
Command: /pf mines    
Usage: command for mine  
Permission: pf.mines    
> Command: /pf mines regiontool  
Usage: gives player a tool to select to points for mine creation   
Command: /pf mines hologramremover  
Usage: gives you a tool to remove mine holograms    
Command: /pf mines setspawn {mineName}  
Usage: spawn to teleport players when mine resets   
Command: /pf mines tp {mineName} [playerName]  
Usage: you can teleport self or others to mine spawn point   
Command: /pf mines createMine {mineName}  
Usage: creates mine with given mine name {must select two points with regiontool}  
Command: /pf mines menu  
Usage: opens a gui menu to edit mostly everything from a mine in-game   
> 
### Reload
Command: /pf reload    
Usage: main pf commands must be admin for this   
### Hand Grenades
Command: /pf handgrenades give {player} {bombName} [ammount]  
Usage: gives selected bomb to player  
Permission: pf.handgrenades    
### Multipliers
Command: /pf multipliers    
Usage: command for multipliers  
Permission: pf.multipliers    
> Command: /pf multipliers give {playerName} {ammount} {permanent||Day:Hour:Minutes:Seconds}   
Usage: gives a unique multipler to a player can choose from permanent or timed  
Command: /pf multipliers set {playerName} {ammount}  
Usage: removes all current multipliers and sets a new multiplier    
Command: /pf multipliers clear {player} 
Usage: clears all multipliers and sets multipler to 1   
> 
### Custom Enchantments
Command: /pf enchant {enchantName}  
Usage: gives you custom enchantment book   
Permission: pf.enchants  
### Mine Signs
Command: /pf signs {mineName} {percentage | time}   
Usage: gives you a sign with information about mines that updates when you place it  
Permission: pf.signs    
Command: /pf signs {mineName} {percentage | time}   
Usage: gives you a sign with information about mines that updates when you place it  
Permission: pf.signs    
