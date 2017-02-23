***
### CREATING NEW BOSSES
***
  
Again, making bosses is pretty much the same as making new monsters. Go to **\bosses\to make\** and copy/rename/edit the file you copy. There's only two major differences between bosses and monsters.  
  
First, in [Descriptions] bosses have a **BossQuote=** line that they say upon being summoned into battle. You can change this to whatever, but keep in mind the bot will add the " " around whatever you put in this line.  
  
Second, for drops, you will need to put them in the **drops.db** file.  
  
For example, **BossName=Potion**, where BossName is replaced by the actual Boss name.  
  
This is the item that the boss will drop to the most stylish player upon defeat. You can set this to any item that exists in items.db, whether it be a healing item, a battle item, or a food (stat) item.