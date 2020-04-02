# ABOUT
This page describes how to alter the look and behavior of modded weapons with Gunplay mod. The reader is assumed to have experience with XML Rimworld modding.

# Weapon modification defs
With Gunplay, you modify weapons by creating `Gunplay.GunPropDef` defs with the same defName as the weapon you are altering:
```xml
<Gunplay.GunPropDef>
    <defName>Gun_Minigun</defName>
</Gunplay.GunPropDef>
```

The game will ignore those defs if the user does not have the Gunplay mod, so you don't need to include any kind of logic to disable them.

## Spinning animation
Add the `<spinner>` tag to the def to add spinning animation to the weapon:
```xml
<Gunplay.GunPropDef>
    <defName>Gun_Minigun</defName>

	<spinner>
		<!-- this is a list of GraphicData frames of the spinning animation -->
		<frames>
			<li><texPath>Gunplay/Weapons/Minigun-0</texPath><graphicClass>Graphic_Single</graphicClass></li>
			<li><texPath>Gunplay/Weapons/Minigun-1</texPath><graphicClass>Graphic_Single</graphicClass></li>
			<li><texPath>Gunplay/Weapons/Minigun-2</texPath><graphicClass>Graphic_Single</graphicClass></li>
			<li><texPath>Gunplay/Weapons/Minigun-3</texPath><graphicClass>Graphic_Single</graphicClass></li>
			<li><texPath>Gunplay/Weapons/Minigun-4</texPath><graphicClass>Graphic_Single</graphicClass></li>
			<li><texPath>Gunplay/Weapons/Minigun-5</texPath><graphicClass>Graphic_Single</graphicClass></li>
		</frames>

		<!-- this is how fast barrels will spin when firing at full speed -->
		<rotationSpeed>1.2</rotationSpeed>
	</spinner>
</Gunplay.GunPropDef>
```

## Bow animation
Add the `<bow>` tag to the def to add bow draw/release animation to the weapon:
```xml
<Gunplay.GunPropDef>
	<defName>Bow_Great</defName>
	
	<bow>
		<!-- how much the texture will stretch horizontally when fully drawn -->
		<stretchHorizontal>0.45</stretchHorizontal>

		<!-- how much the texture will stretch verticallywhen fully drawn -->
		<stretchVertical>-0.25</stretchVertical>

		<!-- optional: replacement texture for the weapon -->
		<graphicData><texPath>Gunplay/Weapons/Greatbow-0</texPath><graphicClass>Graphic_Single</graphicClass></graphicData>
	</bow>
</Gunplay.GunPropDef>
```

## Generic animation
Add the `<primer>` tag to the def to add animation to the weapon. The animation will start when pawn starts aiming, and end when the weapon fires. After the weapon fires, the animation will play in reverse order to reach the first frame.
```xml
<Gunplay.GunPropDef>
	<defName>Bow_Great</defName>
	
	<primer>
		<!-- this is a list of GraphicData frames of the animation -->
		<frames>
			<li><texPath>MyMod/A-0</texPath><graphicClass>Graphic_Single</graphicClass></li>
			<li><texPath>MyMod/A-1</texPath><graphicClass>Graphic_Single</graphicClass></li>
			<li><texPath>MyMod/A-2</texPath><graphicClass>Graphic_Single</graphicClass></li>
			<li><texPath>MyMod/A-3</texPath><graphicClass>Graphic_Single</graphicClass></li>
			<li><texPath>MyMod/A-4</texPath><graphicClass>Graphic_Single</graphicClass></li>
			<li><texPath>MyMod/A-5</texPath><graphicClass>Graphic_Single</graphicClass></li>
		</frames>
		
		<!-- this is how many ticks it will take for reverse animation to finish; set to 0 disable reverse animation -->
		<ticksToIdle>5</ticksToIdle>
	</primer>
</Gunplay.GunPropDef>
```

## Others
Some properties that could be XML patched, can also be specified in those defs, for convenience.
```xml
<Gunplay.GunPropDef>
	<defName>Gun_IncendiaryLauncher</defName>
	
	<!-- how large the weapon should look; 1.0 = vanilla size -->
	<drawScale>1.6</drawScale>
	
	<!-- sound to play when the pawn starts aiming: useful for minigun spinning and bow drawing -->
	<soundAiming>GunplayGreatbowDraw</soundAiming>

	<!-- sound to play when the pawn shoots the weapon -->
	<soundCast>GunplayGreatbowRelease</soundCast>

        <!-- a <Gunplay.ProjectileImpactSoundDef> def that specifies which sounds to play when the projectile hits, depending on the type of surface that was hit -->
        <projectileImpactSound>arrow</projectileImpactSound>

        <!-- a <Gunplay.ProjectileImpactEffectDef> def that specifies which effects to play when the projectile hits, depending on the type of surface that was hit -->
        <projectileImpactEffect>arrow</projectileImpactEffect>

       <!-- if true, do not alter speed of the projectile -->
        <preserveSpeed>true</preserveSpeed>
</Gunplay.GunPropDef>
```
