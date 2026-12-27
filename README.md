# Si Pitung

[Play on itch.io](https://jagung-production.itch.io/si-pitung) · [Trailer](https://youtu.be/dYQZaItXdZg) · [Portfolio](https://afriza-jein.vercel.app/en/)

[![Si Pitung gameplay](https://afriza-jein.vercel.app/media/fight.webp)](https://youtu.be/dYQZaItXdZg)

## From input to impact

I programmed the side-scrolling gameplay in Unity and C# for this action game inspired by a Betawi folk hero.

| System | Responsibility |
| --- | --- |
| Movement | Read directional input and track ground contact so jumps start on the ground. |
| Attack | Trigger the attack animation and check a circular area around the attack point. |
| Hit response | Identify enemies within reach, apply damage and play impact audio. |

## Separating an attack from a successful hit

A swing should still animate when the player misses. The attack animation starts on input. A separate 2D physics check filters nearby colliders by enemy layer and applies damage to valid targets. The attack point and radius control reach independently of the sprite artwork.

**Try it:** Attack from outside an opponent’s reach, then step closer and repeat. Compare the swing animation with the sound of a successful hit.

[Muhammad Afriza Jein](https://github.com/jajajagung) · [Independent C# demo](https://github.com/jajajagung/unity-gameplay-showcase)
