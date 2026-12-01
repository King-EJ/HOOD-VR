# HOOD-VR
VR mod for HOOD (tested solo)

<img width="1839" height="855" alt="hood1" src="https://github.com/user-attachments/assets/26959b31-51c0-48d6-9663-74a4b33658be" />



HOOD VR - v0.1.6  (made with [UGVR](https://github.com/teddybear082/UGVR), the Universal Godot VR injector by teddybear082)
==============================================================================
HOOD runs on Godot 4.7.2. UGVR is loaded by Godot itself through override.cfg - no other tools needed.

INSTALL
-
extract HOOD_VR.zip into game folder add --rendering-driver d3d12 to a Steam launch option or shortcut if game lags or crashes

## Launch_VR_or_Flat.bat
  It asks you to pick: V: turns the VR mod on and starts the game in VR. F: turns the VR mod off and starts the game normally on your monitor. Q: quits without starting.
## Toggle_VR_Mod.bat
  to just toggle VR or normal it change the override.cfg = VR to override.cfg.bak = no VR]

WHAT THE MOD DOES IN HOOD
  - The headset shows the game world. (HOOD draws its world in a small low-res viewport of its own; the mod gives
    that world to the headset, and stops drawing the flat-screen copy so VR runs faster.)
  - 1st person: your body / walking direction turns with your head.
  - Shooting, hitting and interacting go where your RIGHT controller points - a small white dot shows the spot.
  - Guns, fists and held items sit in your right hand (the right palm goes onto your controller), the phone in
    your left hand. The arms come out of your shoulders: with fists each hand follows its own controller, with a
    gun the hands stay on the gun and the elbows bend to reach.
  - The HUD and menus hang in front of you on one screen, laid out like on a monitor (16:9).
  - Head bob, camera shake and recoil kick no longer move your view.
  - Your real height is taken off a few seconds after start, so your eyes are at the character's eyes.
  - In vehicles, seats, billiards, skateboard, inventory / crafting views and 3rd person the game camera is left
    alone (UGVR just follows it).

CONTROLS (UGVR turns your controllers into a gamepad; HOOD's gamepad layout)
-
## RIGHT controller                         LEFT controller
    Trigger      = use / shoot               Trigger      = alt use / aim
    Grip         = next hotbar item          Grip         = previous hotbar item
    A            = jump                      X            = crouch (car: flip)
    B            = interact / reload         Y            = inventory
    Stick L / R  = snap turn                 Stick        = move
    Stick click  = 1st / 3rd person          Stick click  = sprint (car: horn)
##  Hold the LEFT GRIP then:
    + push the LEFT stick       = d-pad: up ping / radio, down holster, left drop item, right drag body / build
    + LEFT stick click          = pause menu
    + LEFT Y                    = phone
    + LEFT X                    = map (added by this mod)
  A quick tap of the left grip on its own is still "previous hotbar item". The switch only turns on if the left
  stick is centred when you grab, so grabbing while you walk is just "previous hotbar item" and never stops you.
  Menus, inventory, phone: point at the floating screen with the laser, trigger = click. The gamepad works in
  menus too (left stick moves the highlight, A = select, B = back).
  UGVR gestures (hand held above your head):
    + trigger  = UGVR settings menu / laser on-off
    + B or Y   = set your height again 

hood_vr.cfg SETTINGS
-
[view]

- body_follows_head = true: your character turns to face where you look.
- no_head_bob = true: stops the game bobbing the camera while you walk, which can make you sick in VR.
- skip_flat_screen_render = true: stops drawing the game a second time for the monitor, which makes it run faster.
- auto_set_height = true: measures your height 3 seconds after starting so your eyes match the character's.

[aim]

- aim_with_right_controller = true: shooting and interacting go where your right controller points. If false, they go where you look.
- show_dot = true: shows the white aim dot while you play.
- show_laser = false: draws a thin blue line from your gun to the aim dot.
- max_distance = 80.0: how far, in metres, the aim reaches to find what you point at.
- show_pointer_line = false: shows UGVR's white laser line on menus. If false, you only get the dot.

[hands]

- items_on_controllers = true: guns, items and the phone follow your controllers. If false, they stay where the game puts them.
- phone_in_left_hand = true: the phone sits in your left hand. If false, it goes in your right hand.
- hide_game_arms = false: hides the game's own arms and leaves only the gun or item.
- arms_from_shoulders = true: the arms come out of your shoulders and bend to reach your hands. If false, the whole arm set is stuck to the controller.
- shoulder_offset = Vector3(0.18, -0.22, 0.06): where your right shoulder is from your eyes (the left is mirrored). Change it if the elbows look too high, low or wide.
- weapon_offset = Vector3(0, 0, 0): moves the gun from your right controller.
- weapon_rotation_degrees = Vector3(0, 0, 0): tilts the gun, in degrees. The first number tilts it up and down, the second turns it left and right, the third rolls it.
- phone_offset = Vector3(0, 0, 0): moves the phone from your left controller. All zeros uses the built-in spot of 0, 0.07, -0.04.
- phone_rotation_degrees = Vector3(0, 0, 0): tilts the phone, in degrees.
- show_ugvr_hands = false: shows UGVR's blue see-through hands.

[hud]

- distance = 1.5: how far in front of you the HUD and menu screen hangs, in metres. Smaller is closer.
- width = 1.8: the screen width in metres. Bigger makes the HUD bigger, and the height follows.
- up_down = -0.2: moves the screen up or down. Negative is lower.
- game_layout = true: lays out the HUD like on a monitor. If false, you get Godot's tiny VR layout.
- world_markers = true: shows quest and map markers in the world with name and distance. If false, there are no markers at all.
- marker_beams = false: adds the tall light beam to each marker.

[vehicle]

- view = "chase": the camera for the car and skateboard.
"chase": behind you, turning with the game camera. The right stick turns it.
"seat": the driver's seat, with blacked-out windows.
"game": plain UGVR, with the old spinning problem.
- car_eye_offset = Vector3(0, 0.72, -0.05): only used with "seat". It's your eye position from the driver's seat, and here the order is left, up, forward.
- skate_eye_height = 1.55: only used with "seat". It's your eye height above the board.

[controls]

- combo_switch = "left_grip: what you hold for the extra buttons. While holding it, the left stick is the d-pad, the left stick click is pause, Y is the phone and X is the map.
"left_grip": left grip.
"left_grip": the left grip only.
auto_sprint = true: you run whenever you push the stick. If false, you walk, and clicking the left stick sprints.

[cheats]

- unlimited_ammo = true: guns never run out and never need reloading.
- move_speed_multiplier = 1.0: walking and running speed. 1.3 is 30% faster, 0.8 is slower.



CREDITS
https://github.com/teddybear082/UGVR#credits
