# Blood Runners: pre-alpha test build

A 3D chase for 1 to 8 players. Runners on hoverboards try to stay alive until the vampires starve. Vampires climb,
leap and glide after them, and every kill refills the killer's blood. Computer players fill the empty places, so you
can play alone, with one friend, or with a full group.

**This is an early test version.** Expect bugs, rough edges and big changes from one build to the next.

## Download and start

1. Open [**Releases**](https://github.com/UlrikOverland/BloodRunners_PreAlpha_TestBuild/releases) and download the newest
   `BloodRunners-…-windows.zip`.
2. Unpack the whole zip into a folder of its own. The game needs all the files next to it.
3. Run `BloodRunners.exe`.

Windows may warn that the publisher is unknown, because test builds are not signed. Choose *More info*, then
*Run anyway*, if you trust where you got it.

You need 64-bit Windows and a graphics card with Vulkan support.

## Playing with friends

One player hosts, and the match runs on that player's computer. Everyone needs the **same version** of the game.

**With Steam** (easiest)

1. Everyone starts Steam first, then the game. You need to be friends on Steam.
2. The host picks *Host a game*.
3. The others pick *Join a friend* and choose the host from the list, or accept an invitation while the game is open.

Steam shows the game as "Spacewar". That is Steam's test name and is expected for now.

**Without Steam**

Pick *Join a friend*, then *Join by address*, and type the host's network address. Over the internet the host must forward UDP port 7777.

If you join in the middle of a match, you watch it and play in the next one.

## Controls

| | Keyboard and mouse | Controller |
|---|---|---|
| Move, steer | WASD | Left stick |
| Look | Mouse | Right stick |
| Jump, double jump and tricks, glide | Space | A / Cross |
| Drift (runner) | Shift | LB / L1 |
| Shoot (runner), slash (vampire) | Left mouse | RT / R2 |
| Look around, aim (runner) | Right mouse | LT / L2 |
| Menu | Esc | Menu / Options |

You can change them under *Options*, *Controls*.

## Quick tips

- **Runners:** hoops, ramps, rails, tricks and pipes give speed. Six *different* stunts in a row start Overdrive.
- **Runners:** a yellow light beam marks a stun charge for your arm. It holds one shot.
- **Vampires:** climb something tall, jump off and hold jump to glide. Red hoops make you fast.
- **Vampires:** stay close to a runner to lock on, then strike. Your blood bar at the top never stops falling.

## Reporting a problem

Open an [issue](https://github.com/UlrikOverland/BloodRunners_PreAlpha_TestBuild/issues) and tell us:

- the version (it is in the name of the zip)
- the map, and whether you were a runner or a vampire
- what you did, what happened, and what you expected
- if it crashed: the newest file in `%APPDATA%\Godot\app_userdata\Blood Runners\logs`

The logs can contain your Windows user name in file paths. Remove it before you post if you mind.
