# Công viên Tượng đài Chiến thắng Long Khánh 3D

A walkable, third-person 3D model of the Victory Monument park in Long Khánh, Đồng Nai, Vietnam. It runs in the browser (three.js r128); open `index.html` through a web server or GitHub Pages.

This is a hand-built approximation made from reference photos. It is not a scan or a survey, and the surrounding shophouses, signs, food carts and people are fictional.

Created by **Mike Do X Claude**.

## Controls

- Move: WASD / arrow keys, or the joystick on phones. Camera: drag. Jump: **Space**, or the **Nhảy** button on the right on phones.
- ⚙ **Cài đặt** (in the lighting bar at the top) holds Nhiệm vụ, Noel, Đồ họa, Trợ giúp and FPS.
- Interact: **E** (or the yellow button). At a table with food in your bag, **F** or the blue button: *Ngồi ăn / Sit & Eat*. Press E again to stand.
- **J** or ⚙ → Nhiệm vụ: side-quest journal. 🎆: fireworks events (Start, Stop, Replay; sound off by default). 👁 or **H**: hide the HUD (E and Space still work).
- Esc closes the topmost dialog; every card has × and –.

## Graphics (Dec 2026)

- Every tier: surface normal and roughness maps baked in the browser from the paving, asphalt, stone, grass and bark textures plus fBm noise; world-space noise that breaks up tiling; a warm tropical colour grade inside tone mapping; light through leaves and a warm terminator on skin (approximate subsurface); dust in sunlight, falling leaves, fireflies at night and rain splashes.
- Tối đa only, each with its own switch under ⚙ Cài đặt: ambient occlusion, sun shafts and lamp light cones, a reflection on the plaza when it is wet (it dries slowly after rain), and motion blur (off by default, always off with reduced motion and when taking a photo).
- The HDRI skies and soft shadows were already in place.

## Gameplay additions

Traffic signals and the traffic officer at the Hùng Vương crossing, the fireworks shows, the side quests and their props, and the seating/eating system are game features, not features of the real park. See `RESEARCH.md` and `STOREFRONT_PLACEMENTS.json` for what is and isn't verified.

## Licences

The page code is by the repository owner. Third-party assets keep their own licences; see `models/CREDITS.txt`.

- Tank: based on a T-54 model by m_bergman, **CC BY-NC-SA 4.0**. Non-commercial use only, share-alike, attribution required. Because of this asset the project as a whole must not be used commercially.
- Scooters: Thomas Saint Pierre (s1pierro), Poly by Google, MiniPoly, CC BY 3.0.
- Dove: Poly by Google, CC BY 3.0.
- Cars: Kenney, CC0. Pedestrians, trees: see `models/`. Skies: Poly Haven, CC0.
