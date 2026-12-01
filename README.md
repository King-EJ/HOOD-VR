# HOOD-VR
VR mod for HOOD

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
##  Hold the LEFT GRIP (or rest your thumb on the right thumbrest, if your headset/runtime sends it), then:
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

SETTINGS
-
XRConfigs\hood_vr.cfg (next to HOOD.exe, made on the first start) - edit with Notepad, restart the game:
* [view]  body_follows_head, no_head_bob, skip_flat_screen_render, auto_set_height
* [aim]   aim_with_right_controller, show_dot, show_laser, max_distance
* [hands] items_on_controllers, phone_in_left_hand, hide_game_arms,
            weapon_offset / weapon_rotation_degrees (Vector3: metres / degrees, from your right controller),
            phone_offset / phone_rotation_degrees (from your left controller)
            arms_from_shoulders (true/false), shoulder_offset (Vector3: your right shoulder from your eyes, metres)
* [hud]   distance (metres in front of you, default 1.5), width (metres, default 1.8 - the height follows),
            up_down (metres, negative = lower, default -0.2), game_layout (true = HUD laid out like on a monitor)
            world_markers (true = quest / map markers shown as light beams in the world)
            Tip: the game's own Settings > UI Scale also makes the HUD text bigger.
* [controls] combo_switch = "left_grip_or_thumbrest" (or "left_grip", "thumbrest_touch", or "primary_touch" =
               touch the right stick, as in UGVR)
  XRConfigs\hood_xr_game_options.cfg etc. are UGVR's own settings (turning type / speed, world scale, hands...).

The game-specific code is all in xr_injector\custom_scripts\custom_game_script.gd (search for "HOOD VR").


CREDITS
https://github.com/teddybear082/UGVR#credits
