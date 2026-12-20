---
name: virtual-tour
description: Builds and edits DEKO360 virtual tours from 360° photos - uploading scenes, naming rooms, arranging floors and spaces, linking scenes with hotspots, the floor plan and 3D dollhouse view, viewer settings and branding. Use when someone wants a virtual tour or 360 walkthrough of a property or place, has a set of 360° photos or panoramas to turn into one, or wants an existing DEKO360 tour changed. For one 360° photo on its own, or an album of them, use vr-images-and-albums. For who can see a tour, use publish-and-share.
---

# Virtual tours on DEKO360

Reply in the person's language.

## 1. What this account can do

Call `whoami`, then `list_workspaces`. If there are several workspaces, ask which one. Look at `full_tools` for it:

| | `full_tools: true` (Creator, Agency) | `full_tools: false` (Free, Individual) |
|---|---|---|
| Create a tour, upload photos, name it, publish it | You do it | You do it |
| Floors, spaces, links between scenes, floor plan, settings, branding, deleting | You do it | The person does it in the tour's editor |

Without full tools, say once, before starting, what you will do and what they will finish in the editor. Don't call tools that will be refused, and don't push an upgrade; mention it only if they ask how to have you do the rest.

## 2. Ask what isn't clear

Indoor or outdoor; house or apartment; how many floors; which rooms are on which floor. Suggest file names in walking order, with the same name for several photos of one room: `1 Entrance`, `2 Living room`, `3 Bedroom`, `4 Bedroom`. Titles come from file names.

Photos must be full 360° images (twice as wide as high), JPEG, PNG or WebP, up to 100 MB each. If you can read the files, check their size before uploading.

## 3. Get the photos in

Use the first that fits:

1. **You can read the files and run commands:** `create_tour_from_images` with each file's type and exact size in bytes. Send each file with `curl -X PUT` and exactly the headers given, then `complete_upload` for each.
2. **The photos are at public https links:** give them as `source_url` in `create_tour_from_images` (10 at most).
3. **Otherwise** (most chat apps): `create_tour`, then give the person the `request_upload_link` address. They open it signed in to the same DEKO360 account. It lasts 30 minutes.

If an upload is blocked, switch to 3 in the same tour; don't create a second one. `get_upload_status` shows when each photo is ready, or why it failed.

## 4. Without full tools, finish here

Check the titles with `get_tour`. Give the person `editor_url` and the list of links you suggest, as "Entrance → Living room", so they can place them quickly. A tour without links still opens, but visitors can't walk between rooms, so say that before publishing.

## 5. With full tools, arrange it

1. **Look.** Open each scene's `image_url` from `get_tour`. Something at pixel x is at `(x / width − 0.5) × 360` degrees. If you can't open images, work from the names and ask.
2. **Propose.** Show the floors, the rooms, which photo goes where, and every link with its direction. Wait for an OK. Always ask about links between photos in one open-plan space: those are the ones that go wrong.
3. **Apply.** Floors and spaces, then `update_scene`, then `create_hotspot` in both directions.
4. **Hand over** the `editor_url` for a last look.

**Floor plan and dollhouse:** never invent a dimension. Use sizes the person gives you, or a plan drawing saved with `set_floor_plan_image` and lined up with `align_floor_plan_image` on a room they drew in the editor.

## Ask first, every time

Publishing, deleting (show the summary it returns before confirming), and changing image quality, which prepares every photo again.
