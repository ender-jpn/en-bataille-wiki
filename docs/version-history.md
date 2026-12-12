# Version History

What changed, version by version, as announced in the game itself. The current public version is **0.7.1**.

## 0.7.1 – 2026-12-12

- Lines advancing under orders now halt to fire when under fire, step forward and fire again [Advancing by fire]
- Pan the 2D view with WASD or the arrow keys (Shift for faster). 2D order shortcuts removed (Esc, Space and H remain)
- Fixed corpses standing up again in 3D after switching between 2D and 3D or restarting
- Four styles of commanders per army in 3D

## 0.7.0 – 2026-12-11

- Battle fixes: halt to fire, a safety valve and tags for battalions silent under fire, divisional guns keep their posts and fall back, squares fire only from the face toward cavalry, the second line fills gaps, broken men run then walk back
- Cavalry reworked: order attacks by area with [Attack], infantry form square by themselves as cavalry closes, a final volley at 50m can stop the charge
- Tutorial v2: three basic stages plus four advanced practices in any order. The opening plays only the first time
- Regimental colours: zoom-aware flags in 2D; in 3D, flags that stream in the wind with colour-bearers (French eagles, British King's and Regimental colours). 3D also adds bands, drummers, generals, dirty uniforms and hedgerows
- 3D is prepared in the background while you play in 2D and its images are saved, so it opens faster next time. Soldier view stands you on the ground and lets you walk. No orders while in 3D

## 0.6.13 – 2026-12-09

- The 3D view now follows the time of day and the weather: sky, fog, ground, soldiers and trees change brightness and colour with the sun, and shadows change direction and length (warm light and long shadows in the morning and evening)
- 3D rain: everything turns darker and greyer, the distance fades into mist, and muddy ground looks a little darker

## 0.6.12 – 2026-12-09

- 3D: the smoke haze no longer disappears when viewed from far away (depth precision was too low on phones)
- 3D: battalions in square now hold their pose, front rank kneeling and rear ranks ready to fire. Each cavalryman varies slightly in size, gait, spacing and facing
- 3D: fallen soldiers no longer appear to stand up when you re-enter 3D, and small stray fragments above soldiers are fixed

## 0.6.11 – 2026-12-08

- 3D deaths: soldiers now crumple when shot or are knocked down by cannon fire, with blood spray when seen up close (fallen soldiers no longer appear to stand up again when you return from 2D)
- 3D trees remade: four shaded kinds (oak, beech, poplar, young tree), each one slightly different in colour and shape. Distant trees and shadows are thinned to keep it light
- The 3D smoke haze is drawn at half resolution to save work. Other > Diagnostics now shows GPU time

## 0.6.10 – 2026-12-07

- The 3D view is lighter: soldier positions are worked out over several frames and blended smoothly on the GPU (no more skipping under load), and far less data is sent each frame
- 3D ground: the coarse terrain no longer pokes through the detailed terrain at low viewpoints, and nearby ground now shows fine detail (grass, furrows in fields, leaf litter, soil)

## 0.6.9 – 2026-12-07

- [Pause] now opens a menu (Resume, Settings, Restart, To title). Actions that would lose the battle ask for confirmation first. The game pauses itself when you leave the tab
- The victory rules (retreat advised at 30% losses, collapse at 50%, the sunset decision) are shown on the deployment screen, in the menu and in the controls list
- Settings now open in their own window, with UI size (0.6x to 1.2x) and three volume sliders (All, Battlefield, Band). There is also a button to go back to the title screen
- The 3D view has tidier buttons and less text. Buttons are easier to tap (at least 36px in both 2D and 3D)
- Esc closes open windows one at a time

## 0.6.8 – 2026-12-06

- Tutorial stage 5: when the battle starts you are shown [View in 3D], the 3D controls, Cinematic mode and [Back to 2D]; once the firing begins you are shown the Aide-de-camp view and the Soldier's view (3D is for watching; orders are given on the 2D map). Each step can be skipped with [Next]
- The tutorial panel and the pointing hand are now visible over the 3D view (and the panel no longer jumps up and down)
- The controls list [?] now has rows for "View in 3D (watching only)" and "Aide-de-camp view · Soldier's view"

## 0.6.7 – 2026-12-06

- Aide-de-camp view (3D): ride across the battlefield as an aide to the Commander-in-Chief. WASD (on phones, the stick at the lower left) moves you the way you are looking; Shift to hurry. You see your horse's neck and an orderly, and can use the telescope and a small 2D map in the corner. Soldier's view shows the battle through the eyes of a front-rank soldier (neither affects the outcome)
- 3D controls: WASD, arrow keys and dragging now work in Cinematic mode. Fixed controls going wrong on phones after lifting a finger, and the whole screen turning blue (selected) on a long press. [Cinematic mode] only appears when it can be used. Allied coats are now red
- English: the 3D screen, the command panel's decision log and the saved event log are now in English
- Saving results: outside claude.ai (itch.io and others) files are saved with the browser's download
- New version numbering: R6.6 = 0.6.6. From here on it is 0.6.7 and so on (the finished game will be 1.0.0)

## R6.6 – 2026-12-02

- 3D view: use [View in 3D] at the top (or [3D] in the Graphics row of Settings) to watch the battle with soldiers in 3D. Display bugs such as distant soldiers vanishing on phones and the picture appearing at double size are fixed.
- Soldiers in 3D: jitter and bouncing are calmed; infantry side-step when moving sideways, and cavalry face the way they are riding.
- Turning and sideways moves: when a line wheels, its outer end never moves faster than marching speed, and sideways movement is limited to half the forward speed.
- Glow: the glow of muzzle flashes in the smoke is softer and looks the same for both sides.
- You can now [Skip ▸] while the opening is still preparing. After skipping, even on your first visit you go straight to the title screen (the "what kind of game" screen is gone).

## R6.5 – 2026-12-02

- UI toggle: hide the interface with the [UI] button or the H key and watch the battle like a film (Esc or the small [UI] at the lower right brings it back). Smoke grows thicker while it is hidden, and the UI returns by itself for a retreat advice or a pursuit.
- Seen through the smoke: unit frames are drawn above the smoke and stay visible at every zoom. Up close, enemy muzzle flashes glow dimly through the smoke.
- On your first visit, just pick [日本語] or [English] on the title screen to begin.
- The Hold area order is now on the D key (H hides the UI).

## R6.4 – 2026-12-01

- Cavalry and melee rebuilt: cavalry wheel with weight, hang back before steady squares, attack in waves, tire their horses and can be cut down if they pursue too far. Routs scatter by company, take prisoners and rally at a set point.
- Area orders: select a unit, press [Attack], [Hold] or [Bombard] and draw a circle on the map; commanders pick their own targets inside it.
- Opening and tutorial: new terrain and a grand-battery salvo. Practice battles use the new terrain and teach cavalry hesitation and area orders.
- Highlanders: some Allied regiments are Scottish Highland regiments, with their names and the pipes playing "Highland Laddie". 13 new historical notes on terrain and Highlanders.
- Command signals: bugle and drum calls for square, cavalry charge, retreat and more, based on period bugle calls.

## R6.3 – 2026-11-30

- Terrain: Western European countryside with fields, villages, farms and a road network; crops change with the season. Choose a Terrain Type on the deployment screen (Open Farmland / Wooded Hills / River Lowlands / Random).
- Relief: long, low ridges where troops can hide on the reverse slope. Lighter contour lines and shading.
- Village fighting: garrisons occupy villages and farms and fire from the buildings. Tap a village for Hold / Leave to wing / Abandon. Troops inside are hard to hit and cannot be charged by cavalry; storm, bombard or burn them out.
- Fire: shells and arson set villages alight; fire spreads to neighbouring blocks and leaves ruins. Rain slows it.
- Hedges and sunken lanes: hedges along field borders around villages; lanes on slopes are sunken (good cover, and they break cavalry charges).

## R6.2 – 2026-11-27

- New layout: a single top bar (clock, troop counts, Speed ▾) and one thin bar at the bottom when a unit is selected. Only the orders you can use now are shown (the rest under More ▸). On PC, orders also have keys (F Volley, Q Square, R Assault, etc.)
- Dispatches: all notices in one place at the top centre, reported by your aide. Important ones pause the game automatically (adjustable in Settings). Tap to jump there; past dispatches are in Command → Dispatch log
- Order feedback: units flash when they receive an order, with drum and bugle calls. Refused orders show a red ✕
- Readability: enemy outlines are dashed and enemy colours swallow-tailed. Settings now include Colour-blind Friendly colours and Large / Extra Large text. Settings are split into Common and Advanced ▸
- Names and English made consistent (General Reserve, Deselect, Cancel Orders, Step Forward/Back 10m, Fall Back & Re-form). Developer items moved to their own window

## R6.1 – 2026-11-26

- Tutorial: five practice lessons guided by your aide-de-camp (movement and facing, firefight and morale, terrain and troop quality, cavalry and squares, commanding the army), with a pointer demonstration and wording for PC or phone
- [?] Controls: every control on one sheet, available at any time
- Historical notes: short stories from the Napoleonic Wars when an event first happens in battle and on the results screen, collected in the Archive (can be turned off in Settings)

## R6.0 – 2026-11-26

- Opening scene: a battle of a hundred thousand men, with the camera sweeping across the field. New title screen and "What is this game?" screen.
- Wing Commanders: commanders for the left, centre and right wings, with wing reserves and requests for reserves. Assign divisions (cavalry included) to wings in bulk on the deployment screen.
- Weather: rain and mud affect musketry, artillery and movement; the AI may wait for the ground to dry. Rain sounds.
- Forces: uniform/mixed quality (the Guard is never mixed), editable enemy forces, and a reset button. Militia and conscripts gain steadiness as the battle goes on.
- AI: better at meeting enemy attacks. Reserve artillery stays put once placed.
- Graphics: faster drawing with GPU support. Melee detail, blood, muzzle flash, smoke detail and lingering smoke (toggle in Settings).

## R5.0 – 2026-11-21

- Cavalry reworked: divisions move in mass and deploy into two lines before charging; they sweep past steady infantry and break into wavering ranks
- Cavalry divisions and reserve artillery are now bought from the same budget as infantry
- Ammunition: units that keep firing run out, are relieved by the second line and resupply in the rear
- Squares hold well against cavalry, but can break when shaken or battered by artillery
- Cavalry can pass slowly through woods; routed men scatter as they flee

## R4.0 – 2026-11-15

- English version added (choose your language at first launch, or in Settings)
- Skirmishers: part of each battalion now screens the line; decisive firefights happen where the attack is pressed
- Fire fatigue: units that keep firing lose firepower and recover with rest; first and second lines relieve each other
- Status card for the selected unit (strength, kills, casualties and stragglers, morale)
- Controls changed: tap the ground to deselect; move by press-and-drag (sets facing) or long-press line

## R3.0 – 2026-11-12

- Artillery: round shot, canister and shell, grand batteries of reserve artillery, guns can be captured
- Commanders: a movable Commander-in-Chief, division commanders and regimental colours; losing a commander shakes the troops
- The AI now fights in phases (pin and probe, wearing down, general assault) and commits its reserve before retreating
- Battles run from morning to sunset with a clock; bands and drummers are heard, carried by the wind
- Engagement ranges revised (75 / 100 / 125 m by troop quality); the side winning the firefight closes in

## R2.0 – 2026-11-06

- Title changed to EN BATAILLE !
- Deployment screen: deploy along a drawn line, set reserves and division depth; enemy troop quality is hidden until engaged
- Orders reworked: line orders, advance / fall back 10 m, assault, volley, square
- Open order in woods; fine terrain detail when zoomed in
- New screen layout (bar, or ring beside the unit)

## R1 – 2026-10-24

- First public release: a Napoleonic battle where every soldier is one pixel
