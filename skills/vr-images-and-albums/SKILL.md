---
name: vr-images-and-albums
description: Puts single 360° photos on DEKO360 as VR images with their own link, and groups them into albums. Use when someone wants to upload, host or share one 360° photo or panorama, see it in a VR headset, or make, reorder or change an album of 360° photos. For a walkthrough where photos link to each other, use virtual-tour.
---

# VR images and albums on DEKO360

A **VR image** is one 360° photo at its own link. An **album** shows several VR images in order. Reply in the person's language.

1. **Account.** `whoami`, then `list_workspaces`; ask which workspace if there are several.
2. **Upload.** Photos must be full 360° images (twice as wide as high), JPEG, PNG or WebP, up to 100 MB.
   - You can read the file and run commands: `upload_vr_image` with its type and exact size, send it with `curl -X PUT` and exactly the headers given, then `complete_upload`.
   - It is at a public https link: `upload_vr_image` with `source_url`.
   - Otherwise: give the person the `request_upload_link` address. They open it signed in to the same DEKO360 account.
3. **Check.** `get_upload_status` until it is ready. `update_title_description` sets the name.
4. **Share.** It stays a draft until `set_published`. Ask first, then give the link.

**World Feed** is DEKO360's public feed of 360° photos. Turn it on only when the person asks for it by name.

**Albums** need `full_tools: true` in `list_workspaces` (Creator and Agency). There: `create_album`, `add_album_items`, then `reorder_album_items` and `set_album_cover`. Taking an image out of an album keeps the image. Otherwise, upload the images and tell the person they can make the album themselves from the Create button on their dashboard.

Show the summary a delete returns, and get a clear yes, before confirming it.
