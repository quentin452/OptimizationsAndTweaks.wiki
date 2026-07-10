> **AUTO-GENERATED — do not hand-edit.** Regenerated from `asm/Mixin.java` + each mixin's
> javadoc by `Cat-Pack-Utilities/wiki_sync.py` at every release. To toggle mixins, see
> [Config-File](Config-File) (MixinConfigResolver categories).

**297 mixins** (271 common, 26 client) across **104** target groups.

## core (81)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinBiomeCache` | common | always | Optimizes BiomeCache class. |
| `MixinBiomeGenBase` | common | avoid(TargetedMod.DRAGONAPI).and(avoid(TargetedMod.ALFHEIM)) | Optimizes BiomeGenBase class (not injected if DRAGONAPI or Alfheim is installed). |
| `MixinBlockDynamicLiquid` | common | always | Optimizes BlockDynamicLiquid class. |
| `MixinBlockFalling` | common | always | Optimizes BlockFalling. |
| `MixinBlockFluidClassic` | common | always | Optimizes BlockFluidClassic class from Vanilla. |
| `MixinBlockLeaves` | common | always | Optimizes BlockLeaves class. |
| `MixinBlockLiquid` | common | always | Reduces TPS lags caused by BlockLiquid. |
| `MixinChunkProviderServerCascadeNet` | common | always | Arms the `CascadeGuard` populate flag around `ChunkProviderServer.populate`, so `MixinWorld` can skip cross-chunk neighbour notifications during worldgen (the experimental cascade net). |
| `MixinCodecIBXM` | client | always | Optimizes CodecIBXM class. |
| `MixinCompressedStreamTools` | common | always | *(no javadoc yet)* |
| `MixinDataWatcher` | common | always | Removes an unnecessary lock in the DataWatcher class that was causing lag. |
| `MixinEnchantment` | common | always | Mirror OaT's entity id-conflict resolution (see MixinEntityRegistry) for enchantments. |
| `MixinEntity` | common | always | Performance optimizations for the vanilla Entity class. |
| `MixinEntityAIFollowParent` | common | always | Reduces TPS lags caused by EntityAIFollowParent. |
| `MixinEntityAINearestAttackableTarget` | common | always | Optimizes EntityAINearestAttackableTarget class. |
| `MixinEntityAIPlay` | common | always | Optimizes EntityAIPlay class. |
| `MixinEntityAITempt` | common | always | Optimizes EntityAITempt + add a max follower count to reduce TPS lags when a lot of entities try to follow you. |
| `MixinEntityAgeable` | common | always | *(no javadoc yet)* |
| `MixinEntityAnimal` | common | always | Optimizes EntityAnimal. |
| `MixinEntityArrowAttack` | common | always | Optimizes EntityArrowAttack + should fix a large bottleneck with witchery entities like Guard. |
| `MixinEntityItem` | common | always | Optimizes EntityItem. |
| `MixinEntityList` | common | always | (WIP) optimizes the EntityList class. |
| `MixinEntityLiving` | common | always | Reduces TPS lags caused by EntityLiving. |
| `MixinEntityLivingBase` | common | always | *(no javadoc yet)* |
| `MixinEntityLookHelper` | common | always | Micro (TPS) optimizations on EntityLookHelper IA. |
| `MixinEntityMob` | common | always | Tries to fix ghost cascading worldgen caused by EntityMob from vanilla. |
| `MixinEntityMoveHelper` | common | always | Reduces TPS lags caused by EntityMoveHelper. |
| `MixinEntityPlayer` | common | always | Fixed player-thrown items being incorrectly removed during chunk generation. |
| `MixinEntityRegistry` | common | always | Fixes EntityRegistry ids or names conflicts caused by some mods. |
| `MixinEntityRenderer` | client | avoid(TargetedMod.OPTIFINE).and(avoid(TargetedMod.FASTCRAFT) | Optimizes EntityRenderer class (skipped if fastcraft or optifine or alfheim is present). |
| `MixinEntitySpellParticleFX` | client | always | Optimizes EntitySpellParticleFX. |
| `MixinEntitySquid` | common | always | Optimizes the EntitySquid class. |
| `MixinEntityTracker` | common | always | Optimizes EntityTracker class. |
| `MixinEntityZombie` | common | always | Optimizes EntityZombie class. |
| `MixinEventBus` | common | always | *(no javadoc yet)* |
| `MixinExplosion` | common | always | Optimizes Explosion class. |
| `MixinExtendedBlockStorage` | common | always | Optimizes ExtendedBlockStorage class from vanilla (Code is mostly disabled for now because cause TPS overhead). |
| `MixinFMLClientHandler` | common | always | Optimizes FMLClientHandler. |
| `MixinFMLClientHandlerMissingDeps` | common | always | Makes the missing-dependency screen list EVERY mod with an unsatisfied requirement instead of only the first one. |
| `MixinFMLServerHandler` | common | always | Optimizes FMLServerHandler; auto-confirms future FML queries after the first confirmation. |
| `MixinForgeHooksClient` | common | always | *(no javadoc yet)* |
| `MixinGodZillaFix` | common | always | Fixes Mobzilla log spam from orespawn by disabling the warning (disabled by default). |
| `MixinGui` | client | always | Optimizes Gui class. |
| `MixinGuiModsMissing` | client | always | Renders the missing-dependency screen for ALL conflicting mods (grouped by mod), instead of the single set the vanilla screen shows. |
| `MixinItemRenderer` | client | always | *(no javadoc yet)* |
| `MixinLanguageRegistry` | common | always | Optimizes LanguageRegistry class. |
| `MixinLaunchClassLoader` | common | always | Optimizes the LaunchClassLoader class (but it seems to do nothing in-game — needs testing). |
| `MixinLowerStringMap` | common | always | *(no javadoc yet)* |
| `MixinMathHelper` | common | always | Optimizes MathHelper class. |
| `MixinMinecraft` | common | avoid(TargetedMod.FALSETWEAKS) | Optimizes Minecraft (skipped if falsetweaks is enabled, causing crashes with occlusion renderer). |
| `MixinMinecraftServerGui` | server | always | Optimizes MinecraftServerGui. |
| `MixinModelRenderer` | client | avoid(TargetedMod.OPTIFINE).and(avoid(TargetedMod.ANGELICA)) | Optimizes ModelRenderer class (skipped if optifine is present). |
| `MixinModifiableAttributeInstance` | common | always | Optimizes ModifiableAttributeInstance class. |
| `MixinNBTBase` | common | avoid(TargetedMod.DRAGONAPI) | *(no javadoc yet)* |
| `MixinNBTTagCompound` | common | avoid(TargetedMod.DRAGONAPI) | Optimizes MNBTTagCompound class (not injected if DragonAPI is installed). |
| `MixinNetHandlerPlayClient` | common | always | Tries to fix a "Default value cannot be lower than minimum value" and a "Server attempted to spawn an unknown entity" crash, both caused by thread-unsafety in NetHandlerPlayClient. |
| `MixinPathEntity` | common | config: enablePathFindingOptimizations | *(no javadoc yet)* |
| `MixinPathFinder` | common | config: enablePathFindingOptimizations | Routes vanilla pathfinding through the async Rust executor. |
| `MixinPathNavigate` | common | config: enablePathFindingOptimizations | Captures the speed an AI asks its navigator to move at, so the async path apply (`MixinPathFinder`) can restore it instead of hardcoding 1.0. |
| `MixinRenderBlocks` | client | always | Optimizes RenderBlocks class. |
| `MixinRenderGlobal` | client | avoid(TargetedMod.FASTCRAFT).and(avoid(TargetedMod.OPTIFINE) | Optimizes RenderGlobal class (skipped if fastcraft or optifine is present). |
| `MixinRenderItem` | client | avoid(TargetedMod.FASTCRAFT) | Optimizes RenderItem class. |
| `MixinRenderManager` | client | avoid(TargetedMod.SKINPORT).and(avoid(TargetedMod.ANGELICA)) | Optimizes RenderManager (skipped if skinport mod is loaded to prevent weird skin bug). |
| `MixinSaveFormatOld` | common | always | Optimizes SaveFormatOld. |
| `MixinSaveHandler` | common | always | *(no javadoc yet)* |
| `MixinServersideAttributeMap` | common | always | *(no javadoc yet)* |
| `MixinStartupQuery` | common | config: enableFMLAutoConfirmAfterFirstConfirmation | Auto-confirms future FML startup queries after the first manual confirmation. |
| `MixinStatList` | common | always | Adds a way to debug Registered stat ID in logs. |
| `MixinStatsComponent` | server | always | The original `func_120034_a` (the 500ms stats-refresh tick) forces a full `System.gc()` every call -- redirecting that single call to a no-op drops the forced GC stall while leaving the rest of the original (untouched) method (memory/tick-avg string formatting, repaint) unmodified. |
| `MixinStitcher` | client | avoid(TargetedMod.FALSETWEAKS) | Optimizes Stitcher class. |
| `MixinStitcher_Slot` | client | always | *(no javadoc yet)* |
| `MixinStringTranslate` | common | always | Optimizes StringTranslate class. |
| `MixinTesselator` | client | avoid(TargetedMod.OPTIFINE) | Optimizes EntityAILookIdle. |
| `MixinTextureUtil` | client | always | Optimizes TextureUtil class. |
| `MixinThreadedFileIOBase` | common | always | Optimizes ThreadedFileIOBase. |
| `MixinTileEntityRendererDispatcher` | common | always | Fixes concurrent modification exception from TileEntityRendererDispatcher. |
| `MixinWorld` | common | always | Performance optimizations for the vanilla World class; also improves the logging around "Exception getting block type in world" and avoids throwing a RuntimeException there to prevent a crash. |
| `MixinWorldChunkManager` | common | always | *(no javadoc yet)* |
| `MixinWorldGenMinable` | common | always | *(no javadoc yet)* |
| `MixinWorldServer` | common | avoid(TargetedMod.LAGGOOGLES) | Optimizes WorldServer; calls findChunksForSpawning every 4 ticks instead of every tick. |
| `MixinWorldType` | common | always | Optimizes WorldType class from vanilla. |

## KoRIN (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinKoRINEventHandler` | common | requires KORINBLUEBEDROCK | Optimizes KoRINEventHandler class from Korin Blue Bedrock mod. |

## accessor (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `PathNavigateAccessor` | common | config: enablePathFindingOptimizations | *(no javadoc yet)* |

## adventurersamulet (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinEntityEagle` | common | requires ADVENTURERS_AMULETS | Reduces TPS lags caused by EntityEagle from Adventurer's Amulets. |

## aether (3)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinAetherTileEntities` | common | requires AETHER | Renames Aether's tile entities to avoid tile-entity name conflicts with other mods (e.g. |
| `MixinPlayerAether` | common | requires AETHER | Reduces TPS lags caused by PlayerAether from Aether. |
| `MixinPlayerAetherEvents` | common | requires AETHER | Optimizes PlayerAetherEvents class from Aether mod. |

## ai (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinEntityAIPanic` | common | m -> Boolean.getBoolean("oat.aitrace") | Devtools-only trace of EntityAIPanic's lifecycle, applied only when `-Doat.aitrace=true`. |

## akatsuki (5)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinAnimTickHandler` | common | requires AKATSUKI | Reduces TPS lags caused by AnimTickHandler from Akatsuki mod. |
| `MixinAnimationHandler` | common | requires AKATSUKI | Reduces TPS lags caused by AnimationHandler from Akatsuki mod. |
| `MixinEntitySasori` | common | requires AKATSUKI | Reduces TPS lags caused by EntitySasori from Akatsuki mod. |
| `MixinEntitySasori2` | common | requires AKATSUKI | Reduces TPS lags caused by EntitySasori2 from Akatsuki mod. |
| `MixinPuppetKadz` | common | requires AKATSUKI | Reduces TPS lags caused by PuppetKadz from Akatsuki mod. |

## angelica (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinClientProxy` | common | requires ANGELICA | Original `onKeypress` dereferences `glsmKeyBinding` without a null check (NPEs before the key binding is registered -- seen alongside Dynamic Light + Falsetweaks). |

## animalsplus (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinEntitySwimming` | common | requires ANIMALSPLUS | Optimizes EntitySwimming class from Animal Plus. |

## atum (4)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinAtumWeightedLootSet` | common | requires ATUM2 | Fixes enchantment NPE from Atum mod (AtumWeightedLootSet). |
| `MixinWorldGenOasis` | common | requires ATUM2 | Fixes some cascading worldgen caused by WorldGenOasis class from Atum mod. |
| `MixinWorldGenPyramid` | common | requires ATUM2 | Fixes some cascading worldgen caused by WorldGenPyramid class from Atum mod. |
| `MixinWorldGenRuins` | common | requires ATUM2 | Fixes some cascading worldgen caused by WorldGenRuins class from Atum mod. |

## betterburning (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinBetterBurning` | common | requires BETTERBURNING | Original `onLivingTick` dereferences `event.entityLiving.worldObj` unconditionally; the fix only adds null guards for `event`/`event.entityLiving`/`worldObj` before that. |

## biomesoplenty (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinBOPBiomeDecorator` | common | requires BIOMESOPLENTY | Removes the `Double.parseDouble(number.toString())` string round-trip in BoP's weighted grass/flower picker. |
| `MixinBiomeFeatures` | common | requires BIOMESOPLENTY | Caches the reflective field lookup in `BiomeFeatures#getFeature`. |

## birdsnest (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinBirdNests` | common | requires BIRDSNEST | *(no javadoc yet)* |
| `MixinOnJoinWorldHandlerBird` | common | requires BIRDSNEST | *(no javadoc yet)* |

## blocklings (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinEntityBlockling` | common | requires BLOCKLINGS | *(no javadoc yet)* |
| `MixinItemBlockling` | common | requires BLOCKLINGS | Fixes null crash from BlockLing. |

## buildcraft (4)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinBlockBuildCraftFluid` | common | requires BUILDCRAFT | Tweaks BlockBuildCraftFluid class from Buildcraft (removed fire propagation on the liquid,like Oil Liquid from Buildcraft oil Tweak). |
| `MixinBuildCraftConfig` | common | requires BUILDCRAFTOILTWEAKS | Optimizes the BuildCraftConfig class from BuildCraft. |
| `MixinOilTweakEventHandler` | common | requires BUILDCRAFTOILTWEAKS | *(no javadoc yet)* |
| `MixinSpringPopulate` | common | requires BUILDCRAFT | *(no javadoc yet)* |

## catwalks2 (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinCommonProxy` | common | requires CATWALK2UNOFFICIAL | Optimizes the CommonProxy class from Catwalks 2 (only applied against the GTNH fork; skipped if the original mod is used). |

## chromaticraft (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinDungeonGenerator` | common | requires CHROMATICRAFT | *(no javadoc yet)* |

## codechickencore (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinClassDiscoverer` | common | requires CODECHICKENCORE | Optimizes ClassDiscoverer from CodeChickenCore. |
| `MixinWorldExtensionManager` | common | requires CODECHICKENCORE | Null-guard for CodeChickenLib's world-exit crash. |

## cofhcore (5)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinBlockTickingWater` | common | requires COFHCORE | Fixes stackoverflow from cofhcore. |
| `MixinCOFHCORE` | common | requires COFHCORE | Disables the version check from CoFHCore. |
| `MixinHooksCore` | common | requires COFHCORE | Optimizes HooksCore class from CofhCore. |
| `MixinOreDictionaryArbiter` | common | requires COFHCORE | *(no javadoc yet)* |
| `MixinUpdateCheckThreadCOFH` | common | requires COFHCORE | Disables the update checker from CoFHCore (or any mod that requires CoFHCore). |

## colorediron (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinColoredIron` | common | requires COLOREDIRON | Fixes a crash caused by ColoredIron class from Colored iron mod. |

## coroutil (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinPFQueue` | common | requires COROUTIL | Optimizes PFQueue class from CoroUtil. |
| `MixinPFQueueTryPath` | common | requires COROUTIL | *(no javadoc yet)* |

## disastercraft (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinBiomeListDisaster` | common | requires DISASTERCRAFT | Adds a config to change biome IDs from the DisasterCraft mod. |
| `MixinMainDisastercraft` | common | requires DISASTERCRAFT | *(no javadoc yet)* |

## diseasecraft (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinMedUtils` | common | requires DISEASECRAFT | `medTimedown` was a byte-for-byte behavioral copy of DiseaseCraft's original method (same world-isRemote guard, same per-disease loop, same getInteger/setInteger/attackEntityFrom calls, identical StringBuilder-driven key concatenation in both versions) -- no actual delta found against decompiled DiseaseCraft 223623, despite the "fix lag caused by StringBuilder" doc. |

## easybreeding (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinEntityAIEatDroppedFood` | common | requires EASYBREEDING | Optimizes EntityAIEatDroppedFood from Easy Breeding mod. |

## entityculling (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinCullTask` | common | requires ENTITYCULLING | Appears to fix issue #936 (https://github.com/quentin452/OptimizationsAndTweaks/issues/936) from privates- minecraft-modpack. |

## essenceofthegod (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinBarTickHandler` | client | always | *(no javadoc yet)* |
| `MixinPlayerStats` | client | always | *(no javadoc yet)* |

## eternalfrost (5)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinBlockMobSpawner2` | common | requires ETERNALFROST | *(no javadoc yet)* |
| `MixinBlockMobSpawner3` | common | requires ETERNALFROST | *(no javadoc yet)* |
| `MixinEFConfiguration` | common | requires ETERNALFROST | Widens Eternal Frost's dimension/biome ID config bounds from vanilla's 255 cap to 65536, so they don't silently clamp/crash on modpacks with an extended ID space (dimension IDs and the 7 biome IDs). |
| `MixinTileEntitySnowbarkChestRenderer` | common | requires ETERNALFROST | *(no javadoc yet)* |
| `MixinVanillaMobSpawnerBaseLogic` | common | requires ETERNALFROST | *(no javadoc yet)* |

## etfuturumrequiem (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinDeepslateOreRegistry` | common | requires ETFUTURMREQUIEM | Fixes a null crash on startup from DeepslateOreRegistry's init method, from Et Futurum Requiem combined with certain other mods. |
| `MixinUtils` | common | requires ETFUTURMREQUIEM | Optimizes Utils class from Et Futurum Requiem. |

## experienceore (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinWorldGenHandlerExperienceOre` | common | requires EXPERIENCEORE | *(no javadoc yet)* |

## extrautilities (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinBlockBreakingRegistry` | client | requires EXTRAUTILS | Optimizes BlockBreakingRegistry class from Extra Utilities. |
| `MixinThaumcraftHelperEU` | common | requires EXTRAUTILS | Optimizes ThaumcraftHelper class from Extra Utilities. |

## familliarsAPI (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinFamiliar` | common | requires FAMILIARSAPI | TODO: Fix https://github.com/quentin452/privates-minecraft-modpack/issues/48. |

## fantasticfish (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinFantasticEvents` | common | requires FANTASTICFISH | Fixes cascading worldgen caused by FantasticEvents class from Fantastic Fish mod. |
| `MixinFantasticMod` | common | requires FANTASTICFISH | Adds a config to disable book on player spawning in the world. |

## farlanders (13)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinEntityElder` | common | requires FARLANDERS | *(no javadoc yet)* |
| `MixinEntityEnderGolem` | common | requires FARLANDERS | *(no javadoc yet)* |
| `MixinEntityEnderGuardian` | common | requires FARLANDERS | *(no javadoc yet)* |
| `MixinEntityEnderminion` | common | requires FARLANDERS | *(no javadoc yet)* |
| `MixinEntityFanEnderman` | common | requires FARLANDERS | *(no javadoc yet)* |
| `MixinEntityFarlander` | common | requires FARLANDERS | *(no javadoc yet)* |
| `MixinEntityLootr` | common | requires FARLANDERS | *(no javadoc yet)* |
| `MixinEntityMystic` | common | requires FARLANDERS | *(no javadoc yet)* |
| `MixinEntityMysticEnderminion` | common | requires FARLANDERS | *(no javadoc yet)* |
| `MixinEntityRebel` | common | requires FARLANDERS | *(no javadoc yet)* |
| `MixinEntityTitan` | common | requires FARLANDERS | *(no javadoc yet)* |
| `MixinEntityWanderer` | common | requires FARLANDERS | *(no javadoc yet)* |
| `MixinVillageRoad` | common | requires FARLANDERS | Fixes infinite loop when generating roads from farlanders village. |

## flaxbeardssteampower (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinSteamcraftEventHandler` | common | requires FLAXBEARDSTEAMPOWER | *(no javadoc yet)* |

## fossilsandarcheologyrevivals (4)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinAcademyGenerator` | common | requires FOSSILANDARCHEOLOGYREVIVAL | Fixes an infinite loop during worldgen caused by AcademyGenerator class from Fossil and archeology Revival. |
| `MixinShipWreckGenerator` | common | requires FOSSILANDARCHEOLOGYREVIVAL | Fixes an infinite loop during worldgen caused by ShipWreckGenerator class from Fossil and archeology Revival. |
| `MixinTarGenerator` | common | requires FOSSILANDARCHEOLOGYREVIVAL | Fixes some cascading worldgen caused by TarGenerator class from Fossil and Archeology Revivals. |
| `MixinWorldGenMiscStructures` | common | requires FOSSILANDARCHEOLOGYREVIVAL | Fixes cascading worldgens caused by WorldGenMiscStructures class from Fossil and archeology Revival. |

## gadomancy (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinInfusionVisualDisguiseArmor` | common | requires GADOMANCY | Original `getResearchKey` does `result == null ? null : (String) result[0]` -- if `getCraftingRecipeKey` ever returns a non-null but EMPTY array, `result[0]` throws `ArrayIndexOutOfBoundsException`. |

## ganysnether (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinNetherWorldGenGanys` | common | requires HAMSTERIFIC | Fixes some cascading worldgen from Steamcraft2 mod. |

## gardenstuff (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinWorldGenCandelilla` | common | requires GARDENSTUFF | Fixes some cascading worldgen caused by GardenStuff mod. |

## gemsnjewels (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinModBlocksGemsNJewels` | common | requires GEMSNJEWELS | Adds oredicts for Gems n jewels mod. |

## goblins (5)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinGOBLINWorldGenFireplace` | common | requires GOBLINS | Fixes cascading worldgens caused by GOBLINWorldGenFireplace class from Goblin mod. |
| `MixinGOBLINWorldGenGVillage1` | common | requires GOBLINS | Fixes cascading worldgens caused by GOBLINWorldGenGVillage1 class from Goblin mod. |
| `MixinGOBLINWorldGenHuts` | common | requires GOBLINS | Fixes cascading worldgens caused by GOBLINWorldGenHuts class from Goblin mod. |
| `MixinGoblinClientProxy` | client | requires GOBLINS | Fixes the Goblin mod incorrectly setting the nametag range, which made all nametags invisible. |
| `MixinMobSpawnerGoblinLogic` | common | requires GOBLINS | Fixes NoSuchMethodError caused by MobSpawnerGoblinlogic from Goblin mod. |

## grim3212 (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinGrimModule` | common | requires GRIM3212 | Original `registerMod` calls `this.registerSection(...)` followed by `this.registerVersionCheck(modID, modVersion)`. |

## growthcraft (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinAppleFuelHandler` | common | requires GROWTHCRAFT | Growthcraft's `AppleFuelHandler#getBurnTime` crashes with an NPE when `GrowthCraftApples.blocks.appleSapling` (or its `getItem()`) isn't initialized yet -- the original unconditionally calls `appleSapling.getItem().equals(item)` once `fuel != null`. |

## hamsterific (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinEntityHamster` | common | requires HAMSTERIFIC | Original `setInBall`/`setBallColor` store their flag via `dataWatcher.updateObject(id, (byte) value)` -- boxed as `Byte`. |

## hardcorewither (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinEventHandler` | common | requires HARDCOREWITHER | Original `onLivingUpdate` dereferences `event.entity.worldObj` and `this.powerUpManager` unconditionally (besides the Wither-class check). |

## ic2 (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinPriorityExecutor` | common | requires INDUSTRIALCRAFT | *(no javadoc yet)* |
| `MixinTickHandler` | common | requires INDUSTRIALCRAFT | Reduces TPS lags caused by TickHandler from Industrial craft 2 (IC2). |

## industrialupgrade (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinRegisterOreDict` | common | requires INDUSTRIALUPGRADE | Adds oredicts for Industrial Upgrade. |

## instrumentus (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinPlayerSpecials` | client | requires INSTRUMENTUS | Original `nameIsGood` calls `getTextWithoutFormattingCodes` + `equals` four times (one per allow-listed name). |

## jewelrycraft2 (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinEntityEventHandler` | common | requires JEWELRYCRAFT2 | *(no javadoc yet)* |

## kitchencraft (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinKitchenCraftMachines` | common | requires KITCHENCRAFT | KitchenCraft's `loadRF()` prints "Initialized RF value to ..." once (on the first call, guarded by `rfCheckLoaded`) and then ALSO prints "Checking RF: ..." on every single call, unconditionally -- spam on every check. |

## koto (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinEntityDarkMiresi` | common | requires KINGDOMSOFTHEOVERWORLD | Optimizes EntityDarkMiresi class. |
| `MixinPatchWorldGenCloudNine` | common | requires KINGDOMSOFTHEOVERWORLD | Reduces TPS lags during generation of WorldGenCloudNine from Kingdom of the Overworld. |

## lootpluplus (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinLootPPHelper` | common | requires LOOTPLUSPLUS | Optimizes LootPPHelper from Loot++ Mod. |

## lotofmobs (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinLotsOMobs` | common | requires LOTOFMOBS | *(no javadoc yet)* |
| `MixinLotsOMobsBiomes` | common | requires LOTOFMOBS | Adds a config to change biome IDs from the Lots O' Mobs mod. |

## lotofthings (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinGenRainbowFlowers` | common | requires LOTSOFTHINGS | *(no javadoc yet)* |
| `MixinLOTGeneration` | common | requires LOTSOFTHINGS | *(no javadoc yet)* |

## lotr (3)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinLOTRBiome` | common | requires LORDOFTHERINGS | Adds config for LOTR biome IDs (not injected if the personal LOTR fork is used). |
| `MixinLOTRMod` | common | requires LORDOFTHERINGS | *(no javadoc yet)* |
| `MixinLOTRWorldProvider` | common | avoid(TargetedMod.LORDOFTHERINGSFORK).and(require(TargetedMo | Fixes a crash between LOTR and EndlessIDs (skipped if the personal LOTR fork is used). |

## lotrimprovements (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinMain` | common | requires LORDOFTHERINGSFORK | Disables the attack indicator from LOTR Improvements if the personal LOTR fork is installed. |

## malcore (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinVersionInfo` | common | requires MALCORE | Removes the version check from the Mal Core mod. |

## manametal (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinEventFog` | client | always | *(no javadoc yet)* |

## manametalmod (8)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinEventGUI` | client | requires MANAMETAL | Prevents a client crash on entering survival caused by ManaMetalMod's HUD handler. |
| `MixinFixCascadingFromManaMetalAreaClear` | common | requires MANAMETAL | Fixes cascading worldgen caused by ManaMetalMod's dungeon/village area clearing. |
| `MixinFixCascadingFromManaMetalEventCave` | common | requires MANAMETAL | Fixes cascading worldgen caused by ManaMetalMod's cave decoration. |
| `MixinFixCascadingFromManaMetalWorldGenCaveDecoration` | common | requires MANAMETAL | Fixes cascading worldgen caused by ManaMetalMod's cave decoration. |
| `MixinFixCascadingFromManaMetalWorldGenCrystal` | common | requires MANAMETAL | Fixes cascading worldgen caused by ManaMetalMod's crystal decoration. |
| `MixinFixCascadingFromManaMetalWorldGenDungeonDoor` | common | requires MANAMETAL | Fixes cascading worldgen caused by ManaMetalMod's dungeon door structure generator. |
| `MixinFixCascadingFromManaMetalWorldGenRock` | common | requires MANAMETAL | Fixes cascading worldgen caused by ManaMetalMod's surface rock decoration. |
| `MixinSchematic` | common | requires MANAMETAL | Silences ManaMetalMod's missing-schematic boot/worldgen log spam. |

## mankini (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinBatMankiniJump` | common | requires MANKINI | *(no javadoc yet)* |

## masterchef (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinWorldGenNori` | common | requires MASTERCHEF | Fixes cascading worldgen caused by WorldGenNori class from Master Chef mod. |

## matmos (5)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinBlockCountModule` | common | requires MATMOS | *(no javadoc yet)* |
| `MixinForgeBase` | common | requires MATMOS | *(no javadoc yet)* |
| `MixinScanRaycast` | common | requires MATMOS | *(no javadoc yet)* |
| `MixinScannerModule` | common | requires MATMOS | *(no javadoc yet)* |
| `MixinSheetDataPackage` | common | requires MATMOS | *(no javadoc yet)* |

## mekanism (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinMekanismUtils` | common | requires MEKANISM | Cuts the ~15s Mekanism post-init spends in `OreDictManager` auto-generating recipes. |

## minefactoryreloaded (5)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinFixCascadingforMineFactoryReloadedWorldGen` | common | requires MINEFACTORYRELOADED | *(no javadoc yet)* |
| `MixinFixNoSuchMethodException` | common | requires MINEFACTORYRELOADED | *(no javadoc yet)* |
| `MixinFixRubberTreesCascadingWorldgenLag` | common | requires MINEFACTORYRELOADED | Fixes some cascading worldgen caused by rubber trees from the MineFactory Reloaded mod. |
| `MixinFixWorldGenLakesMetaCascadingWorldgenLag` | common | requires MINEFACTORYRELOADED | Fixes some cascading worldgen caused by lakes from the MineFactory Reloaded mod. |
| `MixinWorldGenMassiveTree` | common | requires MINEFACTORYRELOADED | Fixes cascading worldgens caused by WorldGenMassiveTree class from Minefactory Reloaded mod. |

## minegicka (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinModBaseMinegicka` | common | requires MINEGICKA | Adds a config to change PotionID from Minegicka. |

## minenautica (8)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinAluminumOxideWorldGen` | common | requires MINENAUTICA | Fixes an infinite loop during worldgen caused by AluminumOxideWorldGen class from Minenautica (disabled by default cause issues). |
| `MixinBiomeGenGrassyPlateaus` | common | requires MINENAUTICA | *(no javadoc yet)* |
| `MixinBiomeGenKelpForest` | common | requires MINENAUTICA | Reduces cascading worldgen caused BiomeGenKelpForest class from Minenautica (disabled by default cause issues). |
| `MixinBiomeRegistry` | common | requires MINENAUTICA | Adds a config to change biome IDs from the Minenautica mod. |
| `MixinBloodgrass` | common | requires MINENAUTICA | Reduces cascading worldgen caused Bloodgrass class from Minenautica (disabled by default cause issues). |
| `MixinCanBlockStay` | common | requires MINENAUTICA | Reduces cascading worldgen caused CanBlockStay class from Minenautica (disabled by default cause issues). |
| `MixinGenerateCoral` | common | requires MINENAUTICA | Reduces cascading worldgen caused GenerateCoral class from Minenautica (disabled by default cause issues). |
| `MixinMinenautica` | common | requires MINENAUTICA | *(no javadoc yet)* |

## minestones (3)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinItemMinestone` | common | requires MINESTONES | Makes items from Minestones mod with 64 of stacksize instead of 1. |
| `MixinMSConfig` | common | requires MINESTONES | Minestones reads `stoneDropRate` as a plain integer "1 in X" config value. |
| `MixinMSEvents` | common | requires MINESTONES | Minestones' `MSEvents#onEntityDrop` rolls its stone-drop chance as an integer "1 in X" (`MSUtils.randomInt(1, MSConfig.stoneDropRate) == 1`). |

## mowziesmobs (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinStructureGeneratorBaseMM` | common | requires MOWZIESMOBS | Optimizes StructureGeneratorBase class from Mowzie's Mobs mod. |

## mythandmonsters (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinMAMClientProxy` | common | requires MYTHANDMONSTERS | Disables DevCape Rendering register from Myth and Monsters. |
| `MixinMAMWorldGenerator` | common | requires MYTHANDMONSTERS | Fixes cascading worldgen caused by MAMWorldGenerator from the Mythic and Monsters mod, by rewriting the worldgen using Recurrent Complex (only applied if both Recurrent Complex and Mythic and Monsters are present). |

## nei (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinNEIServerUtils` | common | requires NEI | Reduces TPS lags caused by NEIServerUtils from NEI. |
| `MixinWorldOverlayRenderer` | common | requires NEI | Fixes null crash between F7 Key from NEi and Small Stairs block. |

## netherlicious (7)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinBiomeBlobGen` | common | requires NETHERLICIOUS | Fixes cascading worldgen caused by BiomeBlobGen class from Netherlicious. |
| `MixinCrystalFormationBig` | common | requires NETHERLICIOUS | Fixes cascading worldgen caused by CrystalFormationBig class from Netherlicious. |
| `MixinCrystalFormationHangingBig` | common | requires NETHERLICIOUS | Fixes cascading worldgen caused by CrystalFormationHangingBig class from Netherlicious. |
| `MixinNetherliciousEventHandler` | common | requires NETHERLICIOUS | Optimizes NetherliciousEventHandler class from Netherlicious. |
| `MixinRuptureSpike` | common | requires NETHERLICIOUS | Fixes cascading worldgen caused by RuptureSpike class from Netherlicious. |
| `MixinVentGeneratorSingle` | common | requires NETHERLICIOUS | Fixes cascading worldgen caused by VentGeneratorSingle class from Netherlicious. |
| `MixinWorldGeneratorAdv` | common | requires NETHERLICIOUS | Fixes cascading worldgen caused by WorldGeneratorAdv class from Netherlicious. |

## notenoughpets (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinEventHandlerNEP` | common | requires NOTENOUGHPETS | Reduces TPS lag caused by EventHandlerNEP from NotEnoughPets. |

## obsgreenery (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinWorldGenTreeBase` | common | requires OBSGREENERY | Fixes cascading worldgens caused by WorldGenTreeBase class from ObsGreenery mod. |
| `MixinWorldGenTreeBlackWattle` | common | requires OBSGREENERY | Fixes cascading worldgens caused by WorldGenTreeBlackWattle class from ObsGreenery mod. |

## opis (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinopisProfilerEvent` | common | requires OPIS | Fixes a null crash when terminating the profiler from the Opis mod alongside certain other mods. |

## packagedauto (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinNeiHandlerPackagedAuto` | common | requires PACKAGEDAUTO | Original `onNEIConfigsLoaded` rebuilds the recipe-category handler map from every loaded GuiCraftingRecipe handler; that's the RAM cost this mixin disables (see javadoc). |

## pamsharvestcraft (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinFixPamsTreesCascadingWorldgenLag` | common | requires PAMSHARVESTCRAFT | Fixes some cascading worldgen caused by PamTrees from Pam's Harvestcraft Mod. |
| `MixinFixWorldGenPamFruitTree` | common | requires PAMSHARVESTCRAFT | Fixes some cascading worldgen from Pams Harvestcraft mod. |

## pneumaticraft (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinHackTickHandler` | common | requires PNEUMATICRAFT | *(no javadoc yet)* |

## portalgun (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinSettings` | common | requires PORTALGUN | Both `handlePortalGunRecipe` and `handleLFBRecipe` call `recipe.getRecipeOutput().isItemEqual(...)` unconditionally while pruning the vanilla recipe list; `getRecipeOutput()` can return null for some `net.minecraft.item.crafting.ShapedRecipes`, NPE-ing the server tick loop. |

## potionshards (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinEventHandlerPotionShards` | common | requires POTIONSHARDS | Original `onHarvest` calls `event.harvester.getHeldItem()` unconditionally per ore check -- NPEs when the block is harvested by something other than a player-with-a-held-item-check path (e.g. |

## ppap (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinPPAPEventHandler` | common | requires PPAPMOD | Original `onMobDrops` does `event.source.getEntity() instanceof EntityPlayer` (NPEs if `event.source` is null, e.g. |

## practicallogistics (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinEventRegistry` | client | requires PRACTICALLOGISTICS | Reduces TPS lag caused by EventRegistry from Practical Logistics; only injected client-side, since injecting on a dedicated server causes crashes. |

## ragdollcorpse (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinEventHandler_Ragdoll` | common | requires RAGDOLLCORPSE | *(no javadoc yet)* |

## remoteio (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinLocalizationUpdater` | common | requires REMOTEIO | Disables LocalizationUpdater from RemoteIO. |

## salutation (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinSalutationClientHandler` | client | requires SALUTATION | Original `onGuiOpen` runs its GUI-swap logic unconditionally on whichever side dispatches the event, which can stack-overflow when a dedicated/integrated server context reaches it (and conflicts with chunkpregen's own GUI handling). |

## sgstreasure (3)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinObsidianChestGenerator` | common | requires SGSTREASURE | Fixes some cascading worldgen caused by ObsidianChestGenerator class from SGS Treasure mod. |
| `MixinPlansProcessor` | common | requires SGSTREASURE | Fixes some cascading worldgen caused by PlansProcessor class from SGS Treasure mod. |
| `MixinWorldUtilSGSTREASURE` | common | requires SGSTREASURE | Fixes some cascading worldgen caused by WorldUtilSGSTREASURE class from SGS Treasure mod. |

## shincolle (3)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinEVENT_BUS_EventHandler` | common | requires SHINCOLLE | Original `onEntityConstructing` checks `player.getExtendedProperties("TeitokuExtProps") == null` once and then unconditionally registers -- re-entrant construction (the ShinColle/Custom Mob Spawner interaction) can re-enter this handler for the SAME player before the first registration completes, double-registering and stack-overflowing. |
| `MixinFixCascadingFromShinColleWorldGen` | common | requires SHINCOLLE | Fixes some cascading worldgen caused by worldgen from the ShinColle mod. |
| `MixinFixCascadingFromWorldGenPolyGravel` | common | requires SHINCOLLE | Fixes some cascading worldgen by disabling Poly Gravel from worldgen from ShinColle Mod. |

## shipwreck (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinFixCascadingFromShipwreckGen` | common | requires SHIPEWRECK | Fixes some cascading worldgen caused by ShipwreckGen from the Shipwrecks mod. |

## slimecarnage (3)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinFixCascadingFromWorldGenSlimeCarnage` | common | requires SLIMECARNAGE | Fixes some cascading worldgen caused by WorldGenSlimeCarnage from Slime Carnage Mod. |
| `MixinWorldGenMadLab` | common | requires SLIMECARNAGE | Fixes some cascading worldgen caused by WorldGenMadLab from Slime Carnage Mod. |
| `MixinWorldGenSewers` | common | requires SLIMECARNAGE | *(no javadoc yet)* |

## spiriteores (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinSpiritOres` | common | requires SPIRITEORES | *(no javadoc yet)* |
| `MixinSpiritOresGenerator` | common | requires SPIRITEORES | *(no javadoc yet)* |

## stealth (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinWorldRegister` | common | requires STEALTH | Cuts ~2/3 of StealthMod's worldgen cost — the single biggest IWorldGenerator on the pack. |

## steamcraft2 (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinFixCascadingFromWorldGenBrassTree` | common | requires STEAMCRAFT2 | Fixes some cascading worldgen caused by NetherWorldGen class from Gany's Nether mod. |

## structpro (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinUWorld` | common | requires STRUCTPRO | *(no javadoc yet)* |

## tconstruct (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinTinkerGears` | common | requires TCONSTRUCT | Fixes https://github.com/quentin452/privates-minecraft-modpack/issues/905 caused by Tinkersconstruct. |

## thaumcraft (15)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinBlockAiry` | common | requires THAUMCRAFT4 | Fixes ghost EntityItem generated by onEntityCollidedWithBlock from Aura Node from Thaumcraft to prevent lags. |
| `MixinEventHandlerEntity` | common | requires THAUMCRAFT4 | Optimizes EventHandlerEntity class from Thaumcraft. |
| `MixinFixCascadingWorldGenFromThaumcraftWorldGenerator` | common | requires THAUMCRAFT4 | Fixes some cascading worldgen from WorldGenSilverwoodTrees from Thaumcraft4 mod. |
| `MixinMappingThread` | common | requires THAUMCRAFT4 | Optimizes MappingThread class from Thaumcraft. |
| `MixinPatchBiomeGenMagicalForest` | common | requires THAUMCRAFT4 | Reduces TPS lags during generation of MagicalForest biome from Thaumcraft4. |
| `MixinPatchBlockMagicalLeavesPerformances` | common | requires THAUMCRAFT4 | Fixes TPS lags caused by Leaves from Thaumcraft4. |
| `MixinScanManager` | common | requires THAUMCRAFT4 | Fixes null crash from thaumcraft from ScanManager class. |
| `MixinThaumcraftApi` | common | requires THAUMCRAFT4 | *(no javadoc yet)* |
| `MixinThaumcraftCraftingManager` | common | requires THAUMCRAFT4 | Optimizes ThaumcraftCraftingManager from Thaumcraft to reduce loading time. |
| `MixinThaumcraftUtils` | common | requires THAUMCRAFT4 | Fixes some cascading worldgen from Utils class from Thaumcraft4 mod. |
| `MixinTileNode` | common | requires THAUMCRAFT4 | *(no javadoc yet)* |
| `MixinWorldGenCustomFlowers` | common | requires THAUMCRAFT4 | Fixes some cascading worldgen from WorldGenCustomFlowers from Thaumcraft4 mod. |
| `MixinWorldGenEldritchRing` | common | requires THAUMCRAFT4 | Fixes some cascading worldgen from WorldGenEldritchRing from Thaumcraft4 mod. |
| `MixinWorldGenGreatwoodTrees` | common | requires THAUMCRAFT4 | Fixes some cascading worldgen from WorldGenGreatwoodTrees from Thaumcraft4 mod. |
| `MixinWorldGenSilverwoodTrees` | common | requires THAUMCRAFT4 | Fixes some cascading worldgen from ThaumcraftWorldGenerator from Thaumcraft4 mod. |

## thaumcraftminusthaumcraft (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinUnthaumic` | common | requires THAUMCRAFT4 | Optimizes Unthaumic class from ThaumcraftMinusThaumcraft. |

## thaumicrevelation (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinKeyHandlerTHAUMREV` | common | requires THAUMICREVELEATION | Fixes null crash caused by KeyHandler from Thaumic Revelation. |
| `MixinWardenicChargeEvents` | common | requires THAUMICREVELEATION | Optimizes WardenicChargeEvents class from Thaumic Revelation. |

## thecampingmod (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinWorldGeneratorTheCamping` | common | requires THECAMPINGMOD | *(no javadoc yet)* |

## themistsofriov (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinWorldGenBalance` | common | requires THEMISTOFRIOV | *(no javadoc yet)* |

## thetitan (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinFixMinionIaTitan` | common | requires THETITANS | Reduces lag caused by minions' AI from the Titan mod. |
| `MixinWorldHandlerTitan` | common | requires THETITANS | Prevents the Titan mod from unexpectedly despawning mobs from other mods or vanilla. |

## traincraft (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinTierRecipeManager` | common | requires TRAINCRAFT | Optimizes TierRecipeManager class from TrainCraft/Traincraft RWC Edition. |

## unuquadium (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `Mixinmcreator_ununquadiumLand` | common | requires UNUNQUADIUM | Adds a config to change DimensionId from Ununquadium Land Mod. |

## weathercarpet (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinCloudChecking` | common | requires WEATHERCARPET | Disables the version check from the Weather Carpet mod. |

## witchery (2)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinGenericEventsWitchery` | common | always | Fixes a null crash when opening a manual from some mods if Witchery and Ars Magica are both present, by disabling a behavior in Witchery. |
| `MixinWorldProviderTorment` | common | always | *(no javadoc yet)* |

## xtracraft (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinXCEntityGod` | common | requires XTRACRAFT | Fixes Entity God from XTractCraft crashing servers, by disabling its boss bar. |

## zombieawareness (1)

| Mixin | Side | Enabled | What it does |
|---|---|---|---|
| `MixinZAUtil` | common | requires COROUTIL | Optimizes ZAUtil class from Zombie Awareness mod. |

