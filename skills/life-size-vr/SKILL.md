---
name: life-size-vr
description: Makes a DEKO360 VR image (one 360° photo) look life-size in a VR headset, with flat walls and real distances. Use when someone says a VR image looks too big, too small, curved, bent or distorted in a headset or in VR, or asks to make a 360° photo life-size, real size or true to scale, or to mark one as outdoors. To upload a photo, use vr-images-and-albums.
---

# Life-size VR images on DEKO360

A photo has no distances, so DEKO360 shows every VR image as the same ordinary room until someone says what the photo really shows. You look at the photo, find the room's corners, check them, and save. Reply in the person's language.

It works on every plan. Two tools do everything; no code is needed.

## 1. Look

Find the image with `list_vr_images` (ask if several fit), then call `preview_vr_image_room` with only its id. You get the photo with degrees marked along its edges. To read a position from its pixels: yaw = (x ÷ width − 0.5) × 360, pitch = (0.5 − y ÷ height) × 180.

**Outdoors**, with nothing but open air around the camera: `set_vr_image_room` with kind `outdoor`, and go to step 5. A balcony, veranda or courtyard with walls close by is a room. If it could be either, ask.

## 2. Ask for the camera height

Ask once how high the camera stood, in metres or feet. It sets the size of the whole room. If they don't know, use 1.5 m and tell them it is a guess.

## 3. Find the corners

Go round the room once, to the right, and list every place where two walls meet. For each, read off:

- `yaw`;
- `floor_pitch`, where the corner meets the floor: the bottom of the skirting board, not its top;
- `ceiling_pitch`, where it meets the main ceiling. Give both when you can see both: the ceiling height comes from them. Leave it out where a beam, an arch or a different ceiling meets the corner. If you know the ceiling height, or the worked-out one is off, give `ceiling_height`.

**Read them from close-ups.** Note roughly where each corner is, then call `preview_vr_image_room` again with `close_ups` at those spots, floor ends and ceiling ends, six at a time. Each shows 20° with a mark every degree. One degree wrong can move a far corner 30 cm, and corners placed by their ceiling end move with the ceiling height, so take that from the corner you can read best at both ends.

Watch out for:

- **Corners that stick out into the room** (the end of a wall, a chimney). They count too. A wall seen on both sides of one bends towards you there.
- **Corners behind furniture.** Give only `ceiling_pitch`. Never use the edge of a cupboard, rug or shadow as the floor. If the floor is hidden there but visible close by on the same wall, follow that line to the corner, a few degrees at most: it curves. For a corner hidden at both ends, give its `distance` in metres.
- **Fitted shelves or wardrobes covering a wall.** Their front is the wall, also where a door sits deeper between them.
- **Openings into another area.** If you can see the area's walls and floor well, as in an alcove behind an arch, include it even if its ceiling is different. Otherwise close the room with a straight wall across the opening.
- **Stairs.** Over stairs going down a clear edge lower down is not this room's floor: use the ceiling there.
- **Walls near the left or right edge of the picture** carry on at the other side.
- **Small steps in a wall**, under about 20 cm: leave them out.
- **Straight walls look curved** in this picture. A curve is not a corner; a kink is.

An ordinary room has 4 corners, an L-shaped one 6.

## 4. Check, correct, save

Call `preview_vr_image_room` with the corners and camera height, and compare its lines with the photo:

- red lines stand on the real wall corners;
- green follows the bottom of the walls, all along and not only at the corners;
- blue follows the top of the walls;
- the dashed line, 2 m above the floor, passes close to the tops of ordinary doors.

The lines fit when they are within about 2° of the real edges (9 pixels in the whole picture). Judge only edges you can see: ignore green behind furniture and over stairs, and blue under an arch or a different ceiling. If not:

| What you see | What to change |
|---|---|
| Green or blue leaves one wall halfway along | A corner of that wall is missing or misplaced |
| Green is too low all round | The room is too small: move the corners out (floor pitches nearer 0) |
| Green is too high all round | The room is too big: the other way |
| Green fits, blue is too high or too low all round | Change `ceiling_height` |
| Green and blue fit, doors are clearly off 2 m (15 cm is about 3°, or 15 pixels, at 2.5 m away) | The camera height is wrong. Change it in proportion (doors come out 1.8 m: multiply by 2 ÷ 1.8), unless the person measured it, and scale `ceiling_height` and any `distance` the same way |

The corners you get back can differ a little from yours, because nearly right angles are made exact. If that moves a line off an edge you had right, or the room really isn't square, set `square_up` to false.

Correct and preview again, with close-ups of the corners you changed, up to about four times (looking at close-ups first doesn't count).

Save with `set_vr_image_room`, kind `room`, only when the lines fit. **If they don't, don't save.** Say which part doesn't fit. The ordinary room is better than a wrong one.

## 5. Tell them

- The link to open on the headset, then Enter VR: `public_url` from `get_vr_image`. For a draft, `https://deko360.com/vr/<slug>?preview=1`, signed in to DEKO360 on the headset; don't publish without asking.
- If it still looks the same, wait a minute and reload twice.
- The camera height you used, and that everything scales with it.
- What still looks flat: furniture, plants and stairs are part of the photo, so they stretch if you lean or step sideways.

**Undo:** send back `previous` from the save with `square_up` false, or kind `clear` if it was null. For several images, do one at a time; each photo has its own room.
