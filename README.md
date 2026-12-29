# TODO
- Code review and commit outstanding changes in [girltimedata](https://github.com/willowv/girltimedata-1.21.1)

# Ideas

## Attributes / Skills
- Enchanting - modifies enchantability of item when using an enchantment table
- Ranged crit rate vs Melee crit rate (Apothic combines them currently)
- Arrow deflection - % chance of an arrow being deflected - have projectile protection use this rather than reducing damage?
- skill where mining ore gives you a bit of health back
- beast mastery xp from killing while riding a horse?
- hunting skill level 1 is actually more where I want level 5 to be (maybe, looting 3 is skewing this)
- make mining xp depend on hardness of the block?
- Make melee crit skill into armor piercing, put crit skill in ranged
- A repeatable purchaseable skill for additional skill levels once you're maxed out - gives you emeralds?? diamonds?? reputation?

## Enchantments
- allow aqua afinity enchant on tools?
- Two-handed weapon specific enchantments
  - Charging (sprint speed up while wielding)
  - Knockback (remove from one-handed weapons)
  - Arrow deflection (improvement for Carried Cover)
  - Armor piercing
- One-handed weapon specific enchantments
  - Dodge chance
- Any weapon enchantments
  - Ice Aspect (cold damage)
- different tiers of the fragility curse which change the damage multiplier

## Villager/Pet AI
- (lit) campfires should be meeting places
- have villagers sit during meeting time instead of idle
  - tune distance so they fill the pews in the cabin church if there's a bell at the back
  - let villagers open gates if they're trapped?
- moss carpet trapping villagers?
- Finer control over what sorts of blocks villager will walk on
- allays can get stuck in create seats; also they should teleport with you
- Default new pets into guardian mode? Or just add a tooltip for the collar and book explaining?
- help wanted mod - set priority for job selection on a given poi block
- show me where mod - if a villager is missing something (bed, job, hangout), you can tell them to follow you. if you lead them to one, they'll tip you with experience and an emerald / nuggets
- A mod that teleports villagers to an appropriate location when their chunk is loaded (so they aren't standing in the middle of town when you return late at night)

## Jade
- separate out the villager jade plug-in into its own, less gendered mod for others to use
- add a cat jade plug-in that surfaces more about cat behavior
- add to villager plug-in: bell displays names of the villagers who hang out there
- add to villager plug-in: tooltip if they don't have enough food nutrition in their inventory for breeding
- flag whether breaking a container will drop its contents or it will retain them

## Bounties
- Add Supplementaries Candy to the sweets objectives
- Resources that may need a sink
  - Leather
  - Rotten flesh
  - Bones

## Structures
- add some random little villager shops around the world, perhaps instead of the villager buildings that they immediately flee lol
- oasis market stalls (probably market stalls in general) need bearding
- are the cabin's scaffolding windows why my cabin villagers are dead?
- reduce mbs:gate to somewhere frequency

## Compatibility
- rope conversion recipes and tooltips about their different behaviors
- add storage crate to carryon
- Shield parry with basic weapons two-handed weapons???

## Quality of Life
- inventory delete slot
- make the quiver not on left shift

## Recipes
- combining redstone and lapis for purple dye? (for emergency cave escape?)
- add a craft recipe from warped/crimson caps to warped/crimson fungus

## Trades
- have shepherds sell random clothes instead of random dyes
- try making a moth pathfinding map instead of nature's compass?

## More tooltips / loading screen tips
- Goat horn draws aggro from all nearby hostiles
- wraith soul bead leads you to the nearest nether fortress
- stonelings like glow shrooms
- Shiba mechanics (fetch arrows and tridents, look for dark spots, lay down on bed)
- throwing an eye of ender in the end leads somewhere interesting

## Loot changes
- idas:tudor_pub has huge gendered bathrooms, which is kind of funny but I have to decide how I feel about keeping that in my trans mod
- Integrated Structures has lore books in its loot tables that introduce what seem to be canonically male characters, I might need to specifically pull those out given my "all Villagers are TMA" premise
- need a new source of purple dye in the nether for emergency warp scroll crafting
- don't put fragility on leather/stone/gold/chain loot or enchanted books below max enchantment level
- add more potions, tipped arrows, rope, etc. to random loot
- remove uncraftable potion loot

## Advancements
- First waystone discovered

## Finishing touches
- Make ponder tutorials for all the modpack features
- Make a simple demo world/map to walk people through the various features
- a singleplayer version, a client-only version, and a server-only version
  - maybe performance options as well
- Use localized strings instead of plain text for my bounties, skills, lore tags, etc.
- Custom trans End Poem

# Potential Issues
- hat stand rendering error?
- lunchbox tooltips on how to use it
- fix double music - bg music will play over jukebox music
- Bounty complete sound/particles missing - this may be due to an NPE in bountiful
- I'd like it if every spawner spawned at least one monster to deal with
- make sure enderman variants are spawning in the bop nether biomes
- make it so hitting the target dummy doesn't consume weapon durability
- biomes o plenty redhead song unlocalized