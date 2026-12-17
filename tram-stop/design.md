> 这是设计完成时的原稿，只改了模型和图片的文件名。文中提到的 `instructions/`、`stickers.pdf` 没有收进这个文件夹。

# 人民路有轨电车站 · Renmin Rd Tram Stop

A LEGO City street scene: a yellow tram stopped at a raised platform, a street with a zebra crossing, and a snack kiosk across the road. The scene sits on two dark bluish grey baseplates: 3811 (32 × 32) plus 3857 (16 × 32), which together make exactly **48 × 32 studs** (38.4 × 25.6 cm, about 13.7 cm tall).

## What is on it (front to back)

| Strip | What is there |
|---|---|
| **Pavement** (front, light grey tiles) | Red **snack kiosk 小吃亭**: a serving window with a white counter, a red-and-white striped awning and a "小吃 SNACKS" sign. Also two street trees, a **flower bed** (green bed, flowers and a bush), two **street lamps** and a **traffic light** at the crossing. |
| **Road** (dark grey tiles) | White **zebra crossing 斑马线** and a dashed centre line. |
| **Tram track** | Three straight track pieces (53401), edge to edge. |
| **Platform 站台** | 12 plates high, with masonry sides and a yellow safety strip along the edge. It has a **canopy 雨棚** (five posts, a glass back wall and a tiled roof), **two benches 长椅**, a **ticket machine 售票机**, a **station sign 站牌** ("人民路站 / Renmin Rd 8"), two lamps and steps at the left end. A second traffic light stands by the steps. |

**The tram 有轨电车** is a separate submodel built on a 6 × 28 train base (4093c):
- **6 studs wide and 28 studs long.** It runs on four 9V wheel sets, two at each end.
- Yellow body with a white window band and roof.
- It drives from either end. Each end has a cab with a 1 × 6 × 3 windscreen, headlights (front) or tail lights (back), and a destination sign sticker: "8 火车站" at the front, "8 人民广场" at the back.
- **4 doors**, two on each side (door frame 60596 + door 60623), and 10 train windows.
- On the roof: two equipment boxes and a **single-arm pantograph 受电弓** (hinge plate 4276b, two hinge bars 2923, pantograph shoe 2922a).
- Inside there are **5 minifig seats** (4079): a driver's seat in each cab, a pair facing forward, and one centre seat. The driver and one passenger sit in them.

**9 minifigures, each doing something:**
1. The tram driver, at the controls in the front cab.
2. A passenger sitting in the tram.
3. A woman waiting on the platform bench.
4. A man with a briefcase waiting at the platform edge.
5. A woman buying a ticket at the machine; her hand is on the screen.
6. The kiosk cook (chef's hat), behind the counter.
7. A customer buying a snack at the kiosk window.
8. A cyclist with a helmet riding along the road.
9. A pedestrian walking over the zebra crossing.

## How it works

- **Taking the tram off the track.** The tram is not clipped to anything. Its wheel flanges sit between the rails. Lift it **straight up** to take it off, and set it back the same way. This was checked with `take_out`, which answered "comes out: up". Because the tram is its own submodel, the driver and the passenger come off with it.
- **Doors.** The two **street-side doors open outward**, from shut to about 139°.
  - The two **platform-side doors open inward**, from shut to about 108°, where they meet a seat.
  - The platform edge is 1 stud from the tram and slightly higher than the tram floor, so a door opening outward would hit it after about 20°. That is why those two are mounted to open inward.
  - These ranges were measured with `travel`.
- **Pantograph.** The pantograph arms swing on finger hinges, which are stiff enough to hold the shoe where you set it. Driving the lower arm lifts or lowers the shoe.
- **Seats.** The seats are ordinary minifig seats on the tram floor. The doors open fully and the cabs have room, so figures can be put in and taken out.

## Part count

**979 LEGO parts** in 174 lots, including the tram (148 parts with its two figures) and all 9 minifigures. That is inside the requested 900–1500.

There are also 9 printed stickers (6 designs; `instructions/stickers.pdf` is the sheet to print):
- the two tram destination signs;
- the station sign, front and back;
- the kiosk signs;
- the ticket machine label.

- Every part exists in the colour used. The colour check (`bom`) reports nothing in a colour it was never made in.
- The checks reported no collisions, and the scene is one piece. The only loose items are marked as meant to be loose: the tram, and the cyclist with the bike.
- The model stands. `assembly_check` confirms it can be built in the order of the instructions.

## Building instructions

The instructions are in `instructions/` (`index.html` and `instructions.pdf`), 101 steps in all.
1. The tram is built first, in its own 13 steps. The driver and passenger go in while the cab is still open.
2. The scene follows in 88 steps of up to 12 parts: baseplates and track, platform, steps, canopy (the benches and the seated woman go in before its roof), ticket machine, sign, lamps and signals, kiosk (the cook goes in before its walls), flower bed and trees, paving, figures.
3. Last, the tram is placed on the rails.

`assembly_check` confirms the steps can be built in exactly this order.

On three pages the booklet flags parts that its camera cannot see:
- A sticker on the far face of the tram front, and the back of the station sign. These are drawn in a corner box.
- The tram itself on the last page. This is a false alarm: the page clearly shows it.

## Things to know / not fully met

- **Track ends.** Each straight track piece is 16 studs long, but its two connector tongues stick out 9 LDU. The baseplates are exactly 48 × 32, but the tongues of the two outer track pieces stick out **0.45 stud (3.6 mm)** past the left and right edges, so the overall length including the tongues is 48.9 studs. I kept full-width track so that the line runs edge to edge and more track can be clipped on. The other option was a 32-stud track that would stop in the middle of the street.
- **Platform height.** The platform surface is 10 LDU (about 1 plate) above the tram floor, so passengers step down slightly into the tram. With LEGO train wheels, the tram floor is about 11 plates above the ground.
- **Pantograph.** It is a hinged display piece, not a spring-loaded linkage. It stays where it is set because the finger hinges are stiff.
- **Tiles.** Road, pavement and platform are tiled, so tiles make up about 46 % of the parts. That is more than an official modular building uses, but right for a street with a road surface.
- **Kiosk.** I built a snack kiosk (小吃亭) rather than a newspaper kiosk.
