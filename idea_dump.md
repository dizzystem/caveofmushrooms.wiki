Upcoming features:
- Form data for multiple drops
- Multiple completion of tasks (in case we complete tasks too fast)
- Cutscene framework... and cutscenes of course

Discussed:
- In the early game, you need to craft blueleaf ink to create a map to look around. There are also poolcaps in the first 
area. You can craft poolcap water by using lots of poolcaps, and craft faux blueleaf tea by putting blueleaves into water.
- Later, ambershine contains a combustible powder that creates a flame when doused in water, allowing you to create a 
campfire out of a poolcap. 
- Discuss whether boats and torches can break. If they break, either you return to your previous area, or the gathering 
speed will be gated so much that you have to return anyway. If you need to craft lots of torches in your new area, this 
will serve as a natural barrier, causing you to have to prepare before moving to the next level
- A permanent torch can be made using glowring later in the game. Could there be mushrooms that only appear in the dark?
- Stoneroses now soften when heated, and harden when hydrated and sealed with glue, allowing you to mould it. If you were to make a knife, it can be sharpened for a cheaper cost (by simply remoulding)
- The starting knife can have infinite durability, but there is a magnetic mushroom that prevents its use mid-game.
- Possibly bring back the combat system? Let mushrooms have defence, let knives deal critical hits and variable damage, 
don't let durability decrease by a fixed amount. Implement leveling system?

------------------------------------------
Unused ideas:
Categories:
- Structural (tools, buildings)
  Machining table, requiring gears and rope and a sawblade
  What about rope/clothing?
    - outfits that make you better at stuff, better outfits requiring better tools/materials/skill levels?
    - to avoid micromanagement, don't let them mix and match outfits (make shoes always benefit movement, hats always benefit construction etc, or make only full sets give a bonus)
  make like general categories of resources that can be used interchangably
  - eg a recipe to make 1 rope from lousy tier 1 mushroom, another recipe to make 5 rope from powerful tier 3 mushroom, but it's the same rope
  a lab for faster research
- Food (eat for buffs)
  - Specific recipes?
  - Boil poisonous mushrooms to make them edible
  - Cooking fire, cooking pot, frying pan ? 
  Food as equipment slots? (1 food, 1 drink; as a later unlock, appetiser and dessert) (consumed over time)
- Terraforming (improves growing environment) (consumed over time by growing other mushrooms)
  - Fertility (red)
  - Moisture (blue)
  - Light (green)
  - Warmth?
  Photosynthetic green tree-like mushrooms growing in light spots generate fertility,
    some other mushrooms absorb geothermal energy from warm spots to generate light?
    moisture collected by mushrooms with large hanging fans of thin material, which can be made into cloth
    a kind of mushroom that blooms briefly before withering so you have to hurry to gather items\
    stone-eater mushrooms that slowly dissolve through solid rock
    acidic/alkaline mushrooms that grow well in acidic/alkaline soil and can be used for soil testing?
    acidic/alkaline mushrooms that make the soil more acidic/alkaline? can we merge this with the above somehow 
      (fertilize soil with composted mushrooms?)
  Mushrooms regrow if their roots are still alive; roots can be dug up with a shovel but they're destroyed
  To plant mushrooms, you have to sacrifice a gathered one of the same kind to extract its spores
  Chasms where you can go deeper to a new map?  Or just acting as roadblocks that you can't cross (ensure all hexes are accessible, though)
  I'm not sure about this "growing your own mushrooms" part, it seems complicated to implement and doesn't really add much

Gathering a mushroom makes you better at gathering that specific mushroom so you can gather it faster
Four skills:
Picking
Crafting

a location atop the mushroom trees, which you need climbing gear to get to

crafting your first item in any one slot should be a big thing, like the slot doesn't exist before that point so it's essentially innovating a new slot

before unlocking an area's mushrooms, you have to explore it first?  idk

triangle formula for xp gain, later mushrooms give more xp
start out being only able to gather one kind of mushroom, level up to gather the other two in the starting cave, and then unlock crafting and start making things
have a gather stat that's your modified gather level by equipment bonuses and affects your rate of gathering

research mushrooms at the journal, consuming blueleaf ink and some of that mushroom
cost increases with every research
provides a gather speed improvement?  new recipes?  other stuff

bigger shrooms are too big to cut with a knife, craft an axe first
  
Being able to actually craft mushrooms into tools and food and so on.
Equipment:
- Mushroom knife (curved)
- Mushroom axe (tier 2)
Different kinds of equipment needed to harvest different categories of mushroom?
- Basket
- Shoes
- Spade
- Locked into initial hexes (adjacent to Sun's Landing) without light source (torch: short duration, lantern: long duration)
- Map - lets you travel
- Road - lets you travel to and from that hex faster
- Cooking pot - lets you boil mushrooms to remove poison

waterproofing things?

a psychedelic mushroom that "takes you to a different place" where there are some more mushrooms to gather

endurance stat that makes you have to rest less often
* doing work fills up your exhaustion bar
* after it fills, you stop work; not doing anything empties it out

Plot:
  - You're a mushroom hobbyist, sneaking into a nature reserve rumoured to have strange and exotic fungi for mushroom-hunting.
  - Maybe a tutorial stage where you examine/gather a mushroom and move a square.
  - Suddenly, a park ranger appears!  Get chased until you lose them by falling down a hole.  (the ranger did not see you fell down a hole, so no rescue is coming)
  - Survive in cave until you can build a way out?

---------------------------------
Implemented features (remove this section later)
- Buffs: Harvest and build speed. Other speeds can be easily implemented. Currently rate of completion is being scaled
in an additive manner. Might rework if new features are added. 
- Map is now moved to a modal window, so you can only open it once you craft the map.
- Equipment now have durability, and you deal fixed damage to a mushroom. The mushroom also returns to full health 
when you are done. 