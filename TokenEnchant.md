This is a Minecraft plugin, which provides a framework to create a number of custom made effects (Enchantments/Potion-like effects).

Capability of TokenEnchant is featured in SSundee's Faction Series Youtube video. (Ofc, they have loads of (over 100 new) custom enchantments programmed using TokenEnchantAPI).

[![SSundee using TokenEnchant](https://img.youtube.com/vi/WGvqf0mCZbY/0.jpg)](https://www.youtube.com/watch?v=WGvqf0mCZbY)

Under 18? Make sure you have your parent's permission before you buy!

For Plugin Support (bug report, feature request, etc), please use this site, or Discord's plugin support channel.

[SPOILER="IMPORTANT NOTEs"]
NOTE: version 5.x.x contains a new option for explosive enchants.  If you specify "use_explode_event: true" under explosive enchants such as "Explosive", "Excavation", "Sphered", "Disk", and "Tile", it will not generate BlockBreakEvent for each exploded blocks result in much better performance.  However, this option might not work with other plugins like AutoSell, EZBlocks if they do not support this new BlockExplodeEvent.

Note: "invalid_in_region:" option is not appropriate for some custom enchantments.  Please check the appropriateness of the use of "invalid_in_region:".  This is for the performance reason.  In order to make this option work for all effect, the plugin would need to keep track of all player movement, which is usually very costly operation.

NOTE: To use full custom naming for vanilla enchantment, you need ProtocolLib plugin.
[/SPOILER]

Capability of TokenEnchant is featured in SSundee's latest Faction Series Youtube video. (Ofc, they have loads of (over 100 new) custom enchantments programmed using TokenEnchantAPI).
[MEDIA=youtube]WGvqf0mCZbY[/MEDIA]

This plugin provides an Enchantment Sign, which a player would right-click to enchant an item he is holding.  A player would need in-plugin tokens to enchant an item.  You can specify what sort of enchantments you wish to provide, and which enchantment should be applied to what type of items in a config.yml.

You can also specify how cost of enchantment at different level will increase.  At the moment there are two increment scheme:
Constant: cost = base-cost
Linear: cost = base-cost + (level * base-cost)
Exponential: cost = base-cost + base-cost*level^exponent
The enchantment sign will display the amount of token a player would need.  This sign is individually displayed.  The player just needs to look at the sign with an item, which he wishes to enchant, in his hand.  Then an appropriate token cost will be automatically displayed on the sign.

The ability to merge enchantments using an anvil is available on the spigot version 1.9 and above.  This is because org.bukkit.event.inventory.PrepareAnvilEvent was introduced in 1.9.

Command Alias:
With new Token Alias Commands, you can use external plugins like Backpack plugin and use Tokens to give those features to players!

Test Server:
testserver.vk2gpz.com.
Supported Enchantments / PotionEffects (some are free and some are premium or sold separately):

[SPOILER="Enchantments: (30 types)"]
These effects must be listed under "Enchants:" section.
Aqua affinity (aka Aquatic) (Bukkit name: WATER_WORKER)
Baneofarthropods (Bukkit name: DAMAGE_ARTHROPODS)
Blastprotection (Bukkit name: PROTECTION_EXPLOSIONS)
Curseofbinding (Bukkit name: BINDING_CURSE)
Curseofvanishing (Bukkit name: VANISHING_CURSE)
Depth (Bukkit name: DEPTH_STRIDER) *only available from 1.8.3
Efficiency (Bukkit name: DIG_SPEED)
Featherfall (Bukkit name: PROTECTION_FALL)
Fireaspect (Bukkit name: FIRE_ASPECT)
Fireprotection (Bukkit name: PROTECTION_FIRE)
Flame (Bukkit name: ARROW_FIRE)
Fortune (Bukkit name: LOOT_BONUS_BLOCKS)
FrostWalker (Bukkit name: FROST_WALKER) *only available from 1.9
Infinity (Bukkit name: ARROW_INFINITE)
Knockback (Bukkit name: KNOCKBACK)
Looting (Bukkit name: LOOT_BONUS_MOBS)
Luck (Bukkit name: LUCK)
Lure (Bukkit name: LURE)
Mending (Bukkit name: MENDING) *only available from 1.9
Power (Bukkit name: ARROW_DAMAGE)
Projectileprot (Bukkit name: PROTECTION_PROJECTILE)
Protection (Bukkit name: PROTECTION_ENVIRONMENTAL)
Punch (Bukkit name: ARROW_KNOCKBACK)
Respiration (Bukkit name: OXYGEN)
Sharpness (Bukkit name: DAMAGE_ALL)
Silktouch (Bukkit name: SILK_TOUCH)
Smite (Bukkit name: DAMAGE_UNDEAD)
Sweepingedge (Bukkit name: SWEEPING_EDGE)
Thorns (Bukkit name: THORNS)
Unbreaking (Bukkit name: DURABILITY)
[/SPOILER]
[SPOILER="PotionEffects: (210 types)"]
These effects must be listed under "Potions:" section. (Note: anything under this section would require separate .jar file, which contain those custom effects.  Effects in yellow are privately released ones.)
Haste (Bukkit name: FAST_DIGGING)
Speed (aka Gears) (Bukkit name: SPEED) :
Nightvision (aka Glowing) (Bukkit name: NIGHT_VISION) :
Jump (aka Springs , Anti Gravity) (Bukkit name: JUMP) :
Regeneration  (Bukkit name: REGENERATION);
FireResistance (aka Obsidian Shield with duration: -1) (Bukki name: FIRE_RESISTANCE) :
DamageResist (Bukkit name: DAMAGE_RESISTANCE
Aqua (Bukkit name: WATER_BREATHING)
Saturation (Bukkit name: SATURATION)
HealthBoost (Bukkit name: HEALTH_BOOST)
====
MiningFatigue (Bukkit name: SLOW_DIGGING)
Strength (Bukkit name: INCREASE_DAMAGE)
Blindness (Bukkit name: BLINDNESS)
Confusion (Bukkit name: Confusion)
Harm (aka Instant Damage, Bukkit name: HARM)
Hunger (Bukkit name: HUNGER)
Poison (aka Poisoned) (Bukkit name: POISON)
Slow (Bukkit name: SLOW)
Weakness (aka Voodoo) (Bukkit name: WEAKNESS)
Wither (Bukkit name: WITHER)
====
Molten (custom :  attacker catches fire)
Fly (custom effect : item holder can fly)
Explosive : this is a custom effect, which will blow up surrounding blocks. It has an option of auto smelt. This Explosive effect works with MineResetLitePlus's mined block counting as well as Lucky Block feature!
Excavation : this is a custom effect, It is just like Explosive but it will remove entire cuboid
Sphered : this is a custom effect, It is just like Explosive but it will remove entire sphere
BedrockBreaker (custom: allow you to break a bedrock block)
Disk : this is a custom effect, which will blow up surrounding blocks in circular form with 1 block deep.
Tile: this is a custom effect, which will blow up surrounding blocks in square form with 1 block deep.
GrapplingBow : this is a custom effect, which allow a player to shoot an arrow for grappling.
Universal : this is a custom effect, which allow your tool to automatically morph into an appropriate tool depending on what you're doing.
====
Hook : this is a custom effect, which allow a player to use fishing rod to grapple or fish living entities.
MobDrops : this is a custom effect.  With this effect, when you kill a mob, the mob will drop some extra goodies!
MineBuddy : this custom effect allow you to have a mining buddy. All you mined will automatically sent to your mining buddy's inventory.
Throw : if you enchant your item with this effect, you can throw it to give a damage! Be like Ninja!
AttackDeflector : This custom effect will allow you to deflect attacks including arrow!
SoulBound : If you enchant your item with this effect, the item will stay in your inventory when you die.  Also other people cannot pick it up.
Teleport : You can mark the destination of teleportation, and flick of your enchanted tool, you can teleport back to the defined location or to the top of the mine.
Expelliarmus : Disarm your opponent!
LuckyMining : If you enchant your tool with this effect, you might get lucky and get some prizes!
SquirtleWaterGun : Shoot water gun like Squirtle!
=====
PikachuThunder : Electric damage like Pikachu!
GroundPound : Are you ungry? Pound the ground!
Freedom : Fireworks for Freedom!
Flame : lit the fire after you mined.
Inquisitive : get more EXP orbs upon mob killing.
AutoSell : automatically sell all items in your inventory and VKBackPack.
Guardian : upon taking damage, it will spawn your guardian mob (like PigZombie, IronGolem) to fight for your and protect you!
Lumberjack : just break one block of a tree and connected tree blocks and leave blocks get cut down too!
TNT : you can cause TNT-like explosion with Bow/Arrow or simply breaking a block. (you can mine those exploded block if you have auto pick up plugin!)
Lightning (aka Thundering Blow): You strike Lightning and cause TNT-like explosion! You can also use it for mining as well.
====
Drill : You can drill vertically or horizontally.  The size of drilling hole can be controlled by the level of enchantment.
RetainEXP : Retain your exp upon your death. You simply carry an item which was enchanted with RetainEXP enchant in your inventory or armours/tools.
ItemFishing : fish/steal an item your opponent/mob is currently holding!!
AntiKnockback : Prevents being knocked back.
Vampire : Suck your opponent's health when you attack him/her
FakeLag : cause your opponent to lag like crazy!
Repel : repels your opponents and hostile mobs.
Piercing : pierce through opponent's armour!
Ramming : charge towards your opponent when you attack to increase the damage!
Blast (aka Shockwave) : blast off nearby players and hostile mobs!
====
ShotGun : shoot multiple arrows in one go!
AutoBlocking : automatically turn dust/ore into blocks when your inventory/backpack is full.
Invisibility : make you invisible. (vanilla invisibility effect)
Ninja : disappear like a Ninja!!
QuickTrap : quickly trap your opponent with cob webs!
HealingBow : heal your friend by shooting with this enchant bow.
Camouflage : allows you to blend into the environment as long as you sneak and don't move!
Frozen : apply slowness to the attacker.
MolotovCocktail : enchant a Bow with this and get the petrol bomb  effect.
SkillSwipe : take your opponent's exp when you attack!
====
Rage : ComboAttack (consecutive attack without being damaged) will increase your attack damage!
MoreHearts (aka Overload) : higher level of enchant will give you more hearts (you can go over 10 hearts!)
HeadBlow : 1 hit kill with direct hit to the head!
Toxic : give poison effect to your attacker!
Trickstar : quickly teleport to the behind your opponent!
Hardened : decrease durability loss on your armour!
Death bringer (aka Double Strike) (by [USER=108646]@ThePurpleHoser[/USER]) : double your attack damage!
Enlightened (by [USER=108646]@ThePurpleHoser[/USER]) : Opposite to Deathbringer Enchant! You can reverse the damage into gaining health!
Implants (by [USER=108646]@ThePurpleHoser[/USER]) : Recover health and hunger overtime you take a step with this enchant!
PlungerClimber (by [USER=108646]@ThePurpleHoser[/USER]) : You can climb up the wall with plunger climber enchanted tool!
====
SecureLoot (by [USER=108646]@ThePurpleHoser[/USER]) : You can secure loot (from breaking chests/containers and killing mobs/players) with this enchant so that other cannot pick up your loot!
Curse (by [USER=108646]@ThePurpleHoser[/USER]) : Curse your attacker with this enchant! It will give them mining fatigue!
Decapitate (aka Headless) : Decapitate players and mobs' heads!
KillReward : receive rewards by killing!
NoPushing : prevent from being pushed around!
AutoSmelt : automatically smelt mined ore.
AutoCook : automatically cook caught fish and killed animals.
PickPocket : steal money/item from other player! it also includes "anti" pickpocket enchant!
Tame : instantly tame a tameable animal!
MobSpawnerEgg : Mine a mob spawner and get it as a MobSpawnerEgg!!
====
Voodoo : Use ArmorStand +Voodoo head to give another player damage!
FrostWalker (by [USER=108646]@ThePurpleHoser[/USER]) : Creates frost blocks when walking over water
Slicing (aka JackHammer, by [USER=108646]@ThePurpleHoser[/USER]) : Explode entire layer(s)!!
SkullDigger (aka LuckyBlock digger, by [USER=108646]@ThePurpleHoser[/USER]) : Dig out skull/player head blocks instantly!!
McMMOExp : Multiply McMMO Experience gain! Higher level = more gain!
Elytra : Elytra like feature for 1.7, 1.8 server! (you can use it on 1.9 server too!)
LuckyExcavation (aka Concentrate excavation, by [USER=108646]@ThePurpleHoser[/USER]) : You can get random rewards from Spade-Excavation! Higher level = more drops!!
Boomerang : Throw your weapon to attack and your weapon will return to you when its job is done!
Blunt : Give extra durability damage to your attacker's weapon!
SlipperyHand : Make your opponent's hands slippery and make him lose his item from his hand!
====
PumpkinHead (by [USER=108646]@ThePurpleHoser[/USER]) : Being un-noticed by Endermen with this enchantment!
MagmaWalker (by [USER=108646]@ThePurpleHoser[/USER]) : Creates obsidian blocks when walking over lava
StomperBoots : Break/mine a block by stomping on it!
EvokerFangs (by [USER=108646]@ThePurpleHoser[/USER]) : Attack like Evoker!! Fangs will reach out to your opponent and bite them!
OreSeeker (aka Vein Mining) : Let this enchant to seek other similar ores around you!
Laser (by [USER=108646]@ThePurpleHoser[/USER]) : Swing of tool will cast laser of an item (such as Pumpkin), which will cause explosion!
Slaughter (by [USER=108646]@ThePurpleHoser[/USER]) : Kill multiple mobs in the merged/stacked mobs!! Higher enchant, more kills!
Unbreakable : Simply making an item unbreakable
Melee : Sneak up from behind and kill! in HALO style!
CrossExplosion (by [USER=108646]@ThePurpleHoser[/USER]) : Explode blocks in a cross pattern.
===============
Barbarian (by [USER=108646]@ThePurpleHoser[/USER]) : You can throw an item to give damage to your oponent.
BodyBreaker (by [USER=108646]@ThePurpleHoser[/USER]) : Give durability damage twice the rate.
BoneBreaker (by [USER=108646]@ThePurpleHoser[/USER]) : Knocks back the enemy!
BoostingBoots (by [USER=108646]@ThePurpleHoser[/USER]) : when running this enchant has a chance to get speed effect.
BrothersGuard (by [USER=108646]@ThePurpleHoser[/USER]) : allows you to get absorption hearts when you wear full armor set with this enchantment.
BurnBabyBurn (by [USER=108646]@ThePurpleHoser[/USER]) : When an arrow hit an enemy, it will remove enemy's FireResistance.
Burner (by [USER=108646]@ThePurpleHoser[/USER]) : Smelts the ores as you mine them.
ChainDrag (by [USER=108646]@ThePurpleHoser[/USER]) : Pulls your enemy close to you.
Chainmail (by [USER=108646]@ThePurpleHoser[/USER]) : A chance of taking less damage when you get attacked
Chiseled (by [USER=108646]@ThePurpleHoser[/USER]) : gives you mroe loot upon mining.
===============
ChocolateVision (by [USER=108646]@ThePurpleHoser[/USER]) : See the names of anyone using invis pots
CloudWaking (by [USER=108646]@ThePurpleHoser[/USER]) : Neglects all fall damage.
Collector (by [USER=108646]@ThePurpleHoser[/USER]) : Gives you a better looting effect
Concentrate (by [USER=108646]@ThePurpleHoser[/USER]) : Gives you a high chance of recovering diamonds from excavation. 
DarkenedDiamond (by [USER=108646]@ThePurpleHoser[/USER]) : Gives a chance of wither 1 effect to an enemy.
DawnOfDarkness (by [USER=108646]@ThePurpleHoser[/USER]) : Gives a chance to mildly blind someone
DeathGrinder (by [USER=108646]@ThePurpleHoser[/USER]) : Gives you double the EXP for swords MCMMO than usual
Decay (by [USER=108646]@ThePurpleHoser[/USER]) : Sickens your enemy with the wither effect as well a poison
Desecrate (by [USER=108646]@ThePurpleHoser[/USER]) : Destroying your enemies armor very fast but weapon breaks once your enemies armor does
Desolation (by [USER=108646]@ThePurpleHoser[/USER]) : Protect you but also destroys the attacker's weapon!
===============
DevilsKiss (by [USER=108646]@ThePurpleHoser[/USER]) : Gives a chance of taking away your hearts
Dexterity (by [USER=108646]@ThePurpleHoser[/USER]) : Once in combat with the weapon you get small speed boost.
DialsDia (by [USER=108646]@ThePurpleHoser[/USER]) : This enchant allows you to right click your pickaxe and it faces you in the direction of the closest diamonds.
DiamondTip (by [USER=108646]@ThePurpleHoser[/USER]) : Does more durability damage to armor than regular shots
DiggingBoots (by [USER=108646]@ThePurpleHoser[/USER]) : When jumping, you mine the block down one when you land on top of it.
Disarmed (by [USER=108646]@ThePurpleHoser[/USER]) : Gives a chance when shooting an enemy to drop whatever they're holding at the time.
ElderBow (by [USER=108646]@ThePurpleHoser[/USER]) : Use your wisdom to fire multiple arrows at your struggling target!.
ElderPowers (by [USER=108646]@ThePurpleHoser[/USER]) : The use of your knowledge has given you the ability to craft these powerful pant to increase your armors durability when being hit by an axe.
EnderScape (by [USER=108646]@ThePurpleHoser[/USER]) : Gives a small chance of teleporting to escape when about to die .
Enragement (by [USER=108646]@ThePurpleHoser[/USER]) : if you drop below 3 hearts you have a chance of gaining str 4 for 5 seconds activated on use.
===============
ExplosiveDeath (by [USER=108646]@ThePurpleHoser[/USER]) : Gives the sound and effect of TNT and deals the damage and knockback of TNT as well
ExplosiveTip (by [USER=108646]@ThePurpleHoser[/USER]) :
FearInFire (by [USER=108646]@ThePurpleHoser[/USER]) : These boots when in use release a fierce fire effect scarring off enemies while giving you regen!.
FedTooLittle (by [USER=108646]@ThePurpleHoser[/USER]) : This decrease the hunger of the enemy at an alarming rate.
FlakJacket (by [USER=108646]@ThePurpleHoser[/USER]) : Neglects all TNT damage and knockback effects when hit with TNT or exploded near you.
FrozenBlade (by [USER=108646]@ThePurpleHoser[/USER]) :
Gluttony (by [USER=108646]@ThePurpleHoser[/USER]) : Gives you full hunger bars so there is no need to eat.
GodlyGuard (by [USER=108646]@ThePurpleHoser[/USER]) : Gives you a chance to only take half the damage normally when using block hitting.
GrapplingRod (by [USER=108646]@ThePurpleHoser[/USER]) : this enchant when cast out drags you to where the bobber on the fishing rod lands.
GravityDefiance (by [USER=108646]@ThePurpleHoser[/USER]) : Once you're in combat, it has a chance to throw your enemy into the air making them take fall damage.
=====
Grinder (by [USER=108646]@ThePurpleHoser[/USER]) : Gives a chance to double the efficiency of the pickaxe.
HandyHearts (by [USER=108646]@ThePurpleHoser[/USER]) : This enchant will give you a chance to get an absorption heart when you hit by an enemy.
HeadButt (by [USER=108646]@ThePurpleHoser[/USER]) : This enchant can stun your opponent.
HelpingBlade (by [USER=108646]@ThePurpleHoser[/USER]) : When you attack your enemy with this enchant, it can heal non-enemy player.
KittyCannon (by [USER=108646]@ThePurpleHoser[/USER]) : Swinging your weapon to send a cat out of of your tool! When the cat hits a player, s/he will get damage.
KnowledgeOfElder (by [USER=108646]@ThePurpleHoser[/USER]) : Gives you extra hearts (depending on the level)
Laceration (by [USER=108646]@ThePurpleHoser[/USER]) : Cuts deep into your enemies armor giving a chance of dealing more damage.
LegDay (by [USER=108646]@ThePurpleHoser[/USER]) : Gives you more speed.
LuckyDrop (by [USER=108646]@ThePurpleHoser[/USER]) : Increases the number of drops according the level.
Mace (by [USER=108646]@ThePurpleHoser[/USER]) : When using this against an enemy player, it can do up to 1 heart of damage no matter what the gear is.
===
Martyrdom
MobSwatter
MoneyBlade
Mooncrest
MysticalBlade
Neglect
NightWalker
Over9000
PiercingSpeed
PoisonAura
===
PutridDeath
QuakeTip
Reconstruct
RedSkyAtNight
RegenAura
Rejuvenate
Ricochet
SandSmelter
Savage
SecondChance
===
SharpenedIce
Sharpen
ShotsFired
SirenShot
SpeedTheory
Springs
StarvingEdge
StrengthAura
Summoner
Suncrest
===
SwiftAura
Tank
TightLine
Titanium (by [USER=108646]@ThePurpleHoser[/USER]) :
Trample
TribpleDrop
TripleHook
TrueStrength (by [USER=108646]@ThePurpleHoser[/USER]) :
Voltage
WhisperOfWind (by [USER=108646]@ThePurpleHoser[/USER]) :
===
WinOrLose
ArmoredTank :
Sentimental (by [USER=108646]@ThePurpleHoser[/USER]) : like SoulBound but not bounded to a player, whoever holds the item with enchant can claim its sentimental value.
HalloweeenBats (by [USER=108646]@ThePurpleHoser[/USER]): If you have an item/armor with this enchantment, it will spawn bats around you when you attack or get attacked.  Spawned bats will automatically be despawned.
HalloweenMagmaTrail (by [USER=108646]@ThePurpleHoser[/USER]): This enchant will leave a trail of magma blocks on the floor.  The trail will automatically be put back to the original blocks.  A player will not get damaged from the magma blocks as long as the trail belongs to the player.
HalloweenFlameEffect (by [USER=108646]@ThePurpleHoser[/USER]): If you have an item/armor with this enchantment, it will repeatedly spawn the mobspawner flames around you.
HalloweenWitherBow (by [USER=108646]@ThePurpleHoser[/USER]): If you shoot with a bow with this enchantment, it will shoot a witherskull instead of an arrow, and the witherskull will give damage only to a living entity and leave surrounding blocks without any damages.
MultipleCatch (by [USER=108646]@ThePurpleHoser[/USER]) : When you fish, the number of caught fish multiplies based on your enchantment level.
AutoSellMultiplier (by [USER=477275]@TheGuildsPlugin[/USER]) : Custom Enchant for increasing AutoSell Multiplier!
Antidote (by [USER=108646]@ThePurpleHoser[/USER]) : This enchant will protect you from bad splash/lingering potions!
====
LightningTip (by [USER=477275]@TheGuildsPlugin[/USER]) : This plugin contains a custom enchantment effect that allows you to cause an lightning upon attack using a projectile (arrow) with this enchant.
[/SPOILER]
Commands:
/tokenenchant help or /te or /te help: displays a help menu
/te add <name> <token_amount> : adds <token_amount> tokens to the player <name>
/te remove <name> <token_amount> : remove <token_amount> from the player <name>
/te set <name> <token_amount> : sets <token_amount> tokens to the player <name>
/te reload : reloads the config.yml
/te or /te balance [other] : displays your current token balance of you or [other]
/te withdraw <token_amount> [drop] : withdraws the specified number of tokens from your account and gives you the token items in your inventory.  If [drop] is specified, the excess token items will be dropped on the ground.
/te expexchange [max_exp_to_be_exchanged] : exchanges the specified amount of EXP or all available EXP to tokens.
/te givetokens [name] <amount>  : gives <amount> token items to yourself (or a player [name])
/te pay <player> <token_amount> : send <token_amount> to <player>
/tealiasreload : reloads command aliases.
/te enchant [player][enchant_name][[+]level] : enchants the item [player] is holding with [enchant_name].  If [level] is provided, the command will apply [enchant_name] with [level] to the item, which [player] is holding.  If [+level] is specified, [level] will be "added" to the current enchantment level.
/te refund [player][enchant_name] : refund [player] for the enchantment [enchant_name]
/te repair [player] : repair the item in your (or [player]'s) hand.
/tokenenchant givebp <name> <row> [bpname] cost:xxx : gives <name> a backpacked named [bpname] of size <row> costing xxx.
(since v5) /tokenenchant baltop : lists ranking of token balance.
Aliases:
tokenenchant, te, token
Permissions:
tokenenchant.sign.create : allows you to create a TokenEnchant sign.
tokenenchant.reload : allows you to use /te reload
tokenenchant.add : allows you to use /te add command
tokenenchant.remove : allows you to use /te remove command
tokenenchant.balance : allows you to use /te balance command
tokenenchant.balance.other : allows you to use /te balance <other> command
tokenenchant.withdraw: allows you to use /te withdraw command
tokenenchant.expexchange: allows you to use /te expexchange command
tokenenchant.alias.reload : allows you to use /tealiasreload command.
tokenenchant.enchant : allows you to use /te enchant command.
tokenenchant.refund : allows you to use /te refund <enchant_name>
tokenenchant.refund.other : allows you to use /te refund <player> < enchant_name>
You can specify "permission: xxxx.xxxx" node for each enchantment/potion in the config.yml.  If you specify a permission node, only the player with the permission node can "apply" the enchantment/potion to an item.  If "PermissionMode" is set to "USE" (default "ENCHANT"), this permission is used to determine whether a player can "use" the effect or not.

Installation:
Then you need to install TokenEnchant.jar in the plugins folder.  You would also need Vault.jar (since the support of regular economy instead of tokens)

Please make sure to install TE-XXXEnchant.jar file (which contain custom enchantments) in plugins/TokenEnchant/enchants folder.

Many massages are customisable in config.yml and most messages can be turned of by giving an empty string (""), including many cool down messages ("Potions.XXXX.cooldown_message:")

Dependency: There are no hard dependency to any other plugins.
Vault: if this is installed, you can use its economy as currency,
WorldGuard: if this is installed, you can use worldguard region to block certain custom enchants in the specific region.

Work with:
VKBackPack
EZBlock
DeluxChat
AutoSell  (make sure to set "pickup: false" in Explosive)
VKAutoPickup (all TokenEnchant features will work with this plugin)
AutoPickup (use_explode_event option will not work with this plugin)
MineResetLitePlus
FeatherBoard
Faction (MassiveCore's official 2.x version)
mcMMO
PrisonMines

Usage:
Once you set the configuration, you just need to create an enchant sign:
to place "Enchant" sign, you need to write !Enchant! in the 1st line, the placeholder "{ench_cost}" will be used to automatically display an appropriate cost.
to place "Exchange" sign, you need to write !Exchange! in the 1st line
to place "Withdraw" sign, you need to write !Withdraw! in the 1st line and the exchange rate placeholder "{ex_rate}" will be replaced by the exchange rate you defined in the config.yml.
to place "ExpExchange" sign, you need to write !ExpExch! in the 1st line and the exp exchange rate placeholder "{exp_rate}" will be replaced by the EXP exchange rate you defined in the config.yml.
to place "Repair" sign, you need to write !Repair! in the 1st line
[ATTACH=full]12123[/ATTACH]

[ATTACH=full]12027[/ATTACH]

NOTE: Sound enum IDs have been changed in 1.9.  If you get errors saying Sound enum IDs you have in your config is not found, please use Sound enum ID from spigot version you're using.  You can look up 1.8 Sound enum IDs at here

Custom naming:
All custom effects supports "alias:" option so that you can use your own name (including color) for all effects (even vanilla enchantments!!)
The following example shows Efficiency level 13 and Excavation level 1 has been customised using "alias:" option.  With this option, Efficiency 13 will not show as "Efficiency enchantment.level.13" and you can control how you want it to show up!

For Developers:

You can access TokenEnchant's token management methods through its public methods:

[CODE]import com.vk2gpz.tokenenchant.TokenEnchant;
...
     public TokenEnchant getTokenEnchant() {
         Plugin plugin = Bukkit.getServer().getPluginManager().getPlugin("TokenEnchant");
         if ((plugin == null) || (!(plugin instances TokenEnchant))) {
             return null;
            }
         return (TokenEnchant)plugin;
     }
....
         TokenEnchant te = getTokenEnchant();
....
         double token =  te.getTokens(player); //player can be OfflinePlayer
         te.setTokens(player, amount); // current = amount
         te.addTokens(player, amount);  // current = current +amount
         te.removeTokens(player, amount);// current = current - amount


         String balance = te.getTokensInString(player);  // token value in beautified string.
...[/CODE]
License: Please read this prior to your purchase.

[SPOILER="Software License"]License for TokenEnchant
License Summary
Commercial use allowed
Cannot modify source-code nor binary-code for any purpose (cannot create derivative works)
Attribution to software creator must be made as specified:
Licensee must clearly state where you obtained this piece of software form
Additional terms:
Do not reverse engineer this software including decompiling of the distributed code.
THE SOFTWARE - Terms and conditions




Preamble: This Agreement sets the terms, rights, restrictions and obligations on using [TokenEnchant] (hereinafter: The Software) created and owned by Licensor, who is the original author and copyright holder of this Software, as detailed herein.  This Agreement, signed on the date of your purchase or the date you obtained this software [hereinafter: Effective Date] governs the relationship between YOU (who obtained this software), a Business Entity, (hereinafter: Licensee) and LICENSOR, a LICENSOR AFFILIATION whose principal place of business is (Hereinafter: Licensor).



License Grant: Licensor hereby grants Licensee a Personal, Non-assignable & non-transferable, Commercial, Royalty free, Without the rights to create derivative works, Non-exclusive license, all with accordance with the terms set forth and other legal restrictions set forth in 3rd party software used while running Software.
Limited: Licensee may use Software for the purpose of:
Running Software on Licensee’s Website(s) and Server(s);
Allowing 3rd Parties to run Software on Licensee’s Website(s) and Server(s);
Publishing Software’s output to Licensee and 3rd Parties;
Distribute verbatim copies of Software’s output (including compiled binaries);
Non Assignable & Non-Transferable: Licensee may not assign or transfer his rights and duties under this license.

Commercial, Royalty Free: Licensee may use Software for any purpose, including paid-services, without any royalties

With Attribution Requirements: Licensee must clearly state where you obtained this piece of software form



Term & Termination: The Term of this license shall be until terminated. Licensor may terminate this Agreement, including Licensee’s license in the case where Licensee :
became insolvent or otherwise entered into any liquidation process; or

exported The Software to any jurisdiction where licensor may not enforce his rights under this agreements in; or

Licensee was in breach of any of this license's terms and conditions and such breach was not cured, immediately upon notification; or

Licensee in breach of any of the terms of clause 2 to this license; or

Licensee otherwise entered into any arrangement which caused Licensor to be unable to enforce his rights under this License.



Payment: In consideration of the License granted under clause 2, Licensee shall pay Licensor a FEE, via Credit-Card, PayPal or any other mean which Licensor may deem adequate. Failure to perform payment shall construe as material breach of this Agreement.



Upgrades, Updates and Fixes: Licensor may provide Licensee, from time to time, with Upgrades, Updates or Fixes, as detailed herein and according to his sole discretion. Licensee hereby warrants to keep The Software up-to-date and install all relevant updates and fixes, and may, at his sole discretion, purchase upgrades, according to the rates set by Licensor. Licensor shall provide any update or Fix free of charge; however, nothing in this Agreement shall require Licensor to provide Updates or Fixes.
Upgrades: for the purpose of this license, an Upgrade shall be a material amendment in The Software, which contains new features and or major performance improvements and shall be marked as a new version number. For example, should Licensee purchase The Software under version 1.X.X, an upgrade shall commence under number 2.0.0.

Updates: for the purpose of this license, an update shall be a minor amendment in The Software, which may contain new features or minor improvements and shall be marked as a new sub-version number. For example, should Licensee purchase The Software under version 1.1.X, an upgrade shall commence under number 1.2.0.

Fix: for the purpose of this license, a fix shall be a minor amendment in The Software, intended to remove bugs or alter minor features which impair the The Software's functionality. A fix shall be marked as a new sub-sub-version number. For example, should Licensee purchase Software under version 1.1.1, an upgrade shall commence under number 1.1.2.



Support: Software is provided under an AS-IS basis and without any support, updates or maintenance. Nothing in this Agreement shall require Licensor to provide Licensee with support or fixes to any bug, failure, mis-performance or other defect in The Software.
Bug Notification: Licensee may provide Licensor of details regarding any bug, defect or failure in The Software promptly and with no delay from such event; Licensee shall comply with Licensor's request for information regarding bugs, defects or failures and furnish him with information, screenshots and try to reproduce such bugs, defects or failures.

Feature Request: Licensee may request additional features in Software, provided, however, that (i) Licensee shall waive any claim or right in such feature should feature be developed by Licensor; (ii) Licensee shall be prohibited from developing the feature, or disclose such feature request, or feature, to any 3rd party directly competing with Licensor or any 3rd party which may be, following the development of such feature, in direct competition with Licensor; (iii) Licensee warrants that feature does not infringe any 3rd party patent, trademark, trade-secret or any other intellectual property right; and (iv) Licensee developed, envisioned or created the feature solely by himself.



Liability: To the extent permitted under Law, The Software is provided under an AS-IS basis. Licensor shall never, and without any limit, be liable for any damage, cost, expense or any other payment incurred by Licensee as a result of Software’s actions, failure, bugs and/or any other interaction between The Software  and Licensee’s end-equipment, computers, other software or any 3rd party, end-equipment, computer or services.  Moreover, Licensor shall never be liable for any defect in source code written by Licensee when relying on The Software or using The Software’s source code.



Warranty: 
Intellectual Property: Licensor hereby warrants that The Software does not violate or infringe any 3rd party claims in regards to intellectual property, patents and/or trademarks and that to the best of its knowledge no legal action has been taken against it for any infringement or violation of any 3rd party intellectual property rights.

No-Warranty: The Software is provided without any warranty; Licensor hereby disclaims any warranty that The Software shall be error free, without defects or code which may cause damage to Licensee’s computers or to Licensee, and that Software shall be functional. Licensee shall be solely liable to any damage, defect or loss incurred as a result of operating software and undertake the risks contained in running The Software on License’s Server(s) and Website(s).

Prior Inspection: Licensee hereby states that he inspected The Software thoroughly and found it satisfactory and adequate to his needs, that it does not interfere with his regular operation and that it does meet the standards and scope of his computer systems and architecture. Licensee found that The Software interacts with his development, website and server environment and that it does not infringe any of End User License Agreement of any software Licensee may use in performing his services. Licensee hereby waives any claims regarding The Software's incompatibility, performance, results and features, and warrants that he inspected the The Software.



No Refunds: Licensee warrants that he inspected The Software according to clause 7(c) and that it is adequate to his needs. Accordingly, as The Software is intangible goods, Licensee shall not be, ever, entitled to any refund, rebate, compensation or restitution for any reason whatsoever, even if The Software contains material flaws.



Indemnification: Licensee hereby warrants to hold Licensor harmless and indemnify Licensor for any lawsuit brought against it in regards to Licensee’s use of The Software in means that violate, breach or otherwise circumvent this license, Licensor's intellectual property rights or Licensor's title in The Software. Licensor shall promptly notify Licensee in case of such legal action and request Licensee’s consent prior to any settlement in relation to such lawsuit or claim.



Governing Law, Jurisdiction: Licensee hereby agrees not to initiate class-action lawsuits against Licensor in relation to this license and to compensate Licensor for any legal fees, cost or attorney fees should any claim brought by Licensee against Licensor be denied, in part or in full.
[/SPOILER]