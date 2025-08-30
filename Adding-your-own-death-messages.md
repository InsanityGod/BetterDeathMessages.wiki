## DeathMessagePool

Death messages are generated/provided by the [`IDeathMessagePool`](https://github.com/InsanityGod/BetterDeathMessages/blob/master/BetterDeathMessages/Code/DeathMessageGeneration/IDeathMessagePool.cs) implementations registered in [`DeathMessagePool.Pools`](https://github.com/InsanityGod/BetterDeathMessages/blob/master/BetterDeathMessages/Code/DeathMessageGeneration/DeathMessagePool.API.cs#L13)

The default implementation of this interface ([`DeathMessagePool`](https://github.com/InsanityGod/BetterDeathMessages/blob/master/BetterDeathMessages/Code/DeathMessageGeneration/DeathMessagePool.cs)) comes with a set of filters that decide whether the pool can be used  naturally*
* `EnumDamageSource`
* `DamageTypeFilter`
* `CausedByEntityFilter`
* `ManualAssignmentOnly` (*If true, will never be naturally selected)

To add your own death messages, simple create your own pool and add it to the list (list is automatically reset during disposal)

## Manual override

In the event that the filters are not enough (because the base game also uses them) then you can manually specify which pool or language string code should be used for the next call of `Entity.ReceiveDamage` by using [extension methods](https://github.com/InsanityGod/BetterDeathMessages/blob/master/BetterDeathMessages/Code/Extensions.cs) (or just manually interacting with the [`DeathMessageProvider`](https://github.com/InsanityGod/BetterDeathMessages/blob/master/BetterDeathMessages/Code/Behaviors/DeathMessageProvider.cs) server side behavior on the player)