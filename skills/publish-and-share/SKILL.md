---
name: publish-and-share
description: Publishes DEKO360 tours, VR images and albums and controls who can see them - public link, password, specific people, workspace only, private links, taking something offline, exporting a tour. Use when someone wants to share a DEKO360 tour or 360° photo with a client, protect it, get its link, or unpublish it.
---

# Publishing and sharing on DEKO360

Find the item first (`list_tours`, `list_vr_images` or `list_albums`) and say its name and how it is shared now before changing anything. Reply in the person's language.

| They want | Tool | Plan |
|---|---|---|
| Anyone with the link can see it, or take it offline | `set_published` | Any |
| A password, only the workspace, or only certain people | `set_access` (with `share_with_people`) | `full_tools: true` |
| A secret link that skips sign-in and passwords | `create_private_link` | `full_tools: true` |
| A copy of the tour as a file | `export_tour` | `full_tools: true` |

`list_workspaces` shows `full_tools`. Where it is false, point the person to the item's editor on DEKO360 (`editor_url` for tours and VR images; albums open from the dashboard). Some of these settings are available there on their own plan.

**Ask before every change here.** Say what will happen in plain words: "Anyone with the link will be able to see this tour. Shall I publish it?"

- **Password:** tell the person what you set. It is never shown again.
- **Specific people:** no email is sent. The person passes the link on, and each guest signs in with the address you added.
- **Private link:** give it only to the person. Replacing or revoking it stops the old one for everyone who has it.
- **Export:** the download works only when the person opens it signed in to DEKO360.
- **Refused:** pass on the reason the tool gives. Don't try another way round it.
