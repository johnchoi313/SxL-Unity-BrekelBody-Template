# Brekel Body v3 live skeletons

**Spatial Experience Design Lab** · Unity template

Stream one to six body slots into the MM127 lab scene over TCP. Each rig exposes individual joint transforms, so you can attach a visual effect to a hand without writing a network client.

## First run with one participant

1. Start Brekel Body v3 with your capture device. Confirm that a skeleton moves in Brekel and enable its TCP live stream on port **8844**.
2. Add this repository's root to Unity Hub with Unity **6000.3.11f1** and open [Spatial Experience Lab 1-Player](Assets/Scenes/Spatial%20Experience%20Lab%201-Player.unity).
3. Select **[Brekel_Body_v3_TCP] Players**. Leave Host at `localhost` if Brekel runs on the same machine. Otherwise enter the Brekel computer's address. Match the port to the sender.
4. Press Play and look for `[BrekelReceiver] Connected` in the Console. Raise one hand. The corresponding joint on **Brekel Body Default P1** should follow.

## Choose a scene

Each [lab scene](Assets/Scenes/) has a fixed number of rig slots. Start small and add participants once the first rig responds. The number of rigs does not guarantee the sensor can track that many people.

| Participants | Scene | Body IDs |
| --- | --- | --- |
| 1 | [1-Player](Assets/Scenes/Spatial%20Experience%20Lab%201-Player.unity) | 0 |
| 2 | [2-Player](Assets/Scenes/Spatial%20Experience%20Lab%202-Player.unity) | 0–1 |
| 3 | [3-Player](Assets/Scenes/Spatial%20Experience%20Lab%203-Player.unity) | 0–2 |
| 4 | [4-Player](Assets/Scenes/Spatial%20Experience%20Lab%204-Player.unity) | 0–3 |
| 5 | [5-Player](Assets/Scenes/Spatial%20Experience%20Lab%205-Player.unity) | 0–4 |
| 6 | [6-Player](Assets/Scenes/Spatial%20Experience%20Lab%206-Player.unity) | 0–5 |

**Before building**, replace the missing SampleScene entry in the build scene list with the player-count scene you intend to run.

## Follow the data

The [receiver](Assets/Brekel%20Body%20v3%20Live%20Stream/Scripts/Brekel_Body_v3_Receiver.cs) connects to Brekel. Each [default mapper](Assets/Brekel%20Body%20v3%20Live%20Stream/Scripts/Brekel_Body_v3_DefaultMapper.cs) reads a zero-based `body_ID` and applies poses to its assigned joints.

- **No connection message.** Check the sender is streaming before entering Play, verify the host and TCP port, then restart Play.
- **Connected but a rig is still.** Confirm the corresponding slot has a body in Brekel and the mapper references the receiver and joint transforms.
- **Motion jitters or lags.** Compare Position Smoothing and Rotation Smoothing independently. Zero applies poses directly. For positive values, higher speeds follow the target more quickly.

## Try a duet

Open the two-player scene and attach different colored trails to each rig's right hand. Ask participants to cross paths, then have one leave and return. Watch which rig each person controls before relying on a slot as a persistent identity.
