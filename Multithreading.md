# **Multithreaded features**

## Important

* numberofcpus (Choose the number of your cpus)
* batchsize (Try highering or lowering this value if you experiment tps/fps lag)

## Features (Seem to be stable and work in game)

- aiming on FPS optimizations

* enableMixinBlockCHunkUpdate
* enableMixinChunkPopulating
* enableMixinMultithreadedSkyLightning
* enableMixinParticle
* enableMixinTileEntities

* enableMixinWorldgen

# aiming on TPS optimizations

* enableMixinLeafDecay
* enableMixinWorldTick
* enableMixinliquidTick
* enableMixinTileEntitiesTick
* enableMixinEntitiesTick
* enableMixinEntityAITask
* enableMixinEntitySpawning
* enableMixinEntityUpdate
* enableMixinFireTick
* enableMixinGrowthSpreading

## Experimental (not finished, or not properly tested)

# aiming on FPS optimizations

* enableMixinEntitiesRendering
* enableMixinGUIHUD
* enableMixinHUDCaching
* enableMixinLiquidRendering

# aiming on TPS optimizations

* enableMixinEntityLightningBolt
* enableMixinExplosions
* enableMixinFallBlocksTick

# NOTE : 

* thread pool in parallel. This can improve server performance on systems with multiple cores.