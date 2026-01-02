# Player

## camera_effects

Made everything "0.0". 
I'm not a fan of most (probabbly all?) camera effects like this, so I just disabled them all.

## camera_shake_on_hit

I am also not a fan of things that make the camera shake around, as they make me feel sick.
So I just disabled all these also.

## player_hunger_config

Slashed every cost in half.

## player_variables

This is where the bulk of the changes took place.

Far too much was changed to note here, but some things to point out are:

1. "BaseAttackStaminaUsage" set to "0" from "1".
2. "HealthRegenerationOnHit" set to "16" from "0". Ideally I would like to parameterize this based on % of player health, but I don't think that's possible?
3. "CameraDefaultFOV" set to "60" from "57".
4. "HealthRegenerationEnabled" and "HealthAutoHealEnabled" have both been set to "false" from "true".
5. "MoveBackwardMaxSpeed" and "MoveStrafeMaxSpeed" have been set to "3.5" to make movement consistant along all directions.
6. "CroushBackwardMaxSpeed" and "CrouchStrafeMaxSpeed" have been set to "2.0" to make crouch movement consistant along all directions.
7. "RangeMeleeMul" set to "1.3" from "1.1".
8. "BlockStaminaRegenFactor" set to "0.0" from "-0.75".
9. "BlockLightAttackStaminaCost" set to "3.0" from "0.5".
10. "RecoilOnHitBlock" set to "-0.2" from "-0.4".
11. "CanBlockProjectiles" and "CanBlockThrowables" both set to "true" from "false".
12. "MaxDodgesInSequence" set to "4" from "99".
13. "AutoActiveLandings" set to "true" from "false".
14. "HungerPointsDecreaseSpeed" set to "0.3" from "0.67".
15. "PerfectDodgeStaminaCost" set to "0.5" from "0.0".
