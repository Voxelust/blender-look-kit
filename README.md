Look Kit

A Blender add-on that speeds up the slow part of a render: making it look finished. It handles the lens and film finish, skin and eyes, lighting, ink outlines, the camera, the background and the final render, all driven by Looks you can tweak and save.

It works on characters and on objects (a logo, a product, a prop), for single images and for animations.

Add a screenshot or a before/after image here (use work you made yourself).

Latest version: 2.6.0 · Blender 5.2 LTS and newer · Download · What's new

Testers wanted

Look Kit is made by one artist and is still young. I want to hear from everyone: beginners and pros, stylized and realistic, SFW and NSFW artists.

Please try to break it. Use it on your own characters and scenes, try strange setups, and tell me:

what broke, or gave an ugly result
what confused you, or what you expected a button to do
what took too long
what you wanted that isn't there

Open an issue with your Blender version, your render engine (EEVEE or Cycles), what you clicked, and the message at the bottom of Blender or in the system console (Window > Toggle System Console). A screenshot helps a lot.

Features
Subjects
Mark each Character or Object once. Each gets its own skin, eyes, outline and lighting, and every tool works on the subject picked in the list. No selecting needed.
Works with one character, several, or characters inside a full environment.
Objects can be meshes, text and curves in separate pieces, even a logo a few centimetres across.
With no subjects added, the tools use the selection.
Looks
Built-in looks: Neutral, Glossy Cinematic, Phone Snapshot, Low-Key Studio, Sunlit Haze, Gritty Detail, Inked 3D.
Tweak any look and save it as your own. Looks are small .json files you can export and share.
Lens & Film Finish (compositor)
Bloom, halation, soft-lens diffusion, colour fringe, lens distortion, vignette, sharpen, clarity, lens dirt, streaks, split-tone grade, lifted blacks and film grain.
Live sliders and a Before/After toggle. Your own compositor nodes are never deleted.
Skin
Upgrades your existing skin materials instead of replacing them: subsurface glow, oil sheen, pores, freckles, wet skin and edge depth.
Paintable sweat and flush areas.
Remove puts the material back exactly as it was.
Eyes
Wet eyes, and a catchlight that shows only as a reflection in the eyes.
Depth of field locked to the eye, following it through animation.
Eyes that look at the camera or at a target you move.
Eye Life: one click adds natural blinks and eye darts as keyframes.
Lighting
Ten styles that follow your subject: Studio, Classic, Soft Beauty, Dramatic Rim, Low Key, Neon, Sunlit, Rembrandt, One Sun, Product.
Live sliders, real colour temperature in Kelvin, and lights you tweak by hand keep your changes.
Gobos: light through blinds, a window, leaves or a lattice.
Ink
Ink 2.0: comic-style outer, inner and overlap lines with an optional white edge line, drawn from the render. Hair-safe, EEVEE and Cycles. Never inks physics or rig helper meshes.
Hull outlines as a classic alternative.
Camera
Lens presets (portrait, hero low angle, phone selfie and more) and one-click framing, from full body to face close-up.
Frame Whole Object and Focus on Subject for logos and products.
Composition guides, handheld shake and camera moves.
Match Photo: line the camera up with a reference photo by dragging pins.
Environment
Studio backdrop, gradient, solid or HDRI background, shadow-catching floor and haze, all sized to your subject.
Environment Balance darkens, mutes or softens everything except your subjects.
Rendering
Final Render: shape and size presets, quality tiers, a pre-render check with one-click fixes, a quick test render, your signature on the image, and an automatic MP4 for animations.
Exposure Check with a blown-out warning, and a Look-Dev Check (grey, white, black and chrome balls plus a colour chart, never rendered).
Batch Render: every camera × look × lighting style × outfit, as stills or animations, into tidy folders.
Requirements
Blender 5.2 LTS or newer. Developed and tested on Blender 5.3 and 5.2 LTS (Windows).
For Blender 4.2 to 5.1, use look_kit.py from the 1.x version in this repository.
Install
Download look_kit-2.6.0.zip from Releases. Don't unzip it.
Drag the zip into Blender, or go to Edit > Preferences > Get Extensions, open the drop-down menu (top right), choose Install from Disk, pick the zip, and enable Look Kit.
Upgrading from 1.x
Edit > Preferences > Add-ons: find the old Look Kit, disable it and click Remove.
Install 2.6.0 as above.

Files made with 1.x keep working. The old "Set Up Compositor Grade" is replaced by the Lens & Film Finish: delete the old grade nodes, or keep them and add the finish on top.

Quick start
Pose your characters and set the active camera.
Press N in the 3D viewport and open the Look Kit tab.
Subjects: select a character's armature (or its meshes) and click +. For a logo, product or prop, select its objects and click +: it's added as an Object.
Look: pick a look and click Apply Look.
Skin: click Apply Skin. If your skin materials aren't named like skin, body or face, change "Apply To".
Eyes: click Set Up Eyes.
Lighting: pick a style, click Build Lights, then use the sliders.
Camera: pick a lens and a framing.
Environment: pick a background and click Apply Background.
Final Render: fix anything the check lists, then click Render Final Image or Render Final Animation.

Clicking a button again updates its result instead of stacking a new one, and every X button cleanly undoes its section.

Tips
Blinks need a shape key with "blink" or "eyes closed" in its name, for example Blink, EyeBlink_L or eyesClosed.
Subsurface Depth is in metres. About 0.01 to 0.03 suits a human-sized character at real scale.
Name lashes, brows and makeup cards with "lash", "brow" or "makeup" so the ink skips them. Hair meshes named like hair are skipped too.
Outline thickness is in world units: try about 0.002 for close-ups and 0.004 for full-body shots.
Match Photo: spread 5 to 8 pins over the body (head, both hands, both feet, hips). Pins bunched in one spot can fit the wrong camera.
Known limitations
Eye aim needs eye bones or separate eye objects. Without them, everything except aim still works.
Skin needs a Principled BSDF connected straight to the material output. Materials built from node groups are skipped and listed.
Ink 2.0 needs the Normal, Z and Cryptomatte Object passes. Look Kit turns them on, so leave them on.
Depth of field focuses on one subject at a time.
A collection instance can't be a subject yet. Select the real objects, or use Object > Apply > Make Instances Real.
Credits

Created by Voxelust, with code and technical help from Claude, an AI assistant made by Anthropic. The idea, art direction, testing in Blender and publishing are by the creator.

License

GPL-3.0-or-later. See LICENSE.

For developers

Pull requests are welcome. The automated tests run headless with a bpy module matching the Blender version: Look Kit

A Blender add-on that speeds up the slow part of a render: making it look finished. It handles the lens and film finish, skin and eyes, lighting, ink outlines, the camera, the background and the final render, all driven by Looks you can tweak and save.

It works on characters and on objects (a logo, a product, a prop), for single images and for animations.

Add a screenshot or a before/after image here (use work you made yourself).

Latest version: 2.6.0 · Blender 5.2 LTS and newer · Download · What's new

Testers wanted

Look Kit is made by one artist and is still young. I want to hear from everyone: beginners and pros, stylized and realistic, SFW and NSFW artists.

Please try to break it. Use it on your own characters and scenes, try strange setups, and tell me:

what broke, or gave an ugly result
what confused you, or what you expected a button to do
what took too long
what you wanted that isn't there

Open an issue with your Blender version, your render engine (EEVEE or Cycles), what you clicked, and the message at the bottom of Blender or in the system console (Window > Toggle System Console). A screenshot helps a lot.

Features
Subjects
Mark each Character or Object once. Each gets its own skin, eyes, outline and lighting, and every tool works on the subject picked in the list. No selecting needed.
Works with one character, several, or characters inside a full environment.
Objects can be meshes, text and curves in separate pieces, even a logo a few centimetres across.
With no subjects added, the tools use the selection.
Looks
Built-in looks: Neutral, Glossy Cinematic, Phone Snapshot, Low-Key Studio, Sunlit Haze, Gritty Detail, Inked 3D.
Tweak any look and save it as your own. Looks are small .json files you can export and share.
Lens & Film Finish (compositor)
Bloom, halation, soft-lens diffusion, colour fringe, lens distortion, vignette, sharpen, clarity, lens dirt, streaks, split-tone grade, lifted blacks and film grain.
Live sliders and a Before/After toggle. Your own compositor nodes are never deleted.
Skin
Upgrades your existing skin materials instead of replacing them: subsurface glow, oil sheen, pores, freckles, wet skin and edge depth.
Paintable sweat and flush areas.
Remove puts the material back exactly as it was.
Eyes
Wet eyes, and a catchlight that shows only as a reflection in the eyes.
Depth of field locked to the eye, following it through animation.
Eyes that look at the camera or at a target you move.
Eye Life: one click adds natural blinks and eye darts as keyframes.
Lighting
Ten styles that follow your subject: Studio, Classic, Soft Beauty, Dramatic Rim, Low Key, Neon, Sunlit, Rembrandt, One Sun, Product.
Live sliders, real colour temperature in Kelvin, and lights you tweak by hand keep your changes.
Gobos: light through blinds, a window, leaves or a lattice.
Ink
Ink 2.0: comic-style outer, inner and overlap lines with an optional white edge line, drawn from the render. Hair-safe, EEVEE and Cycles. Never inks physics or rig helper meshes.
Hull outlines as a classic alternative.
Camera
Lens presets (portrait, hero low angle, phone selfie and more) and one-click framing, from full body to face close-up.
Frame Whole Object and Focus on Subject for logos and products.
Composition guides, handheld shake and camera moves.
Match Photo: line the camera up with a reference photo by dragging pins.
Environment
Studio backdrop, gradient, solid or HDRI background, shadow-catching floor and haze, all sized to your subject.
Environment Balance darkens, mutes or softens everything except your subjects.
Rendering
Final Render: shape and size presets, quality tiers, a pre-render check with one-click fixes, a quick test render, your signature on the image, and an automatic MP4 for animations.
Exposure Check with a blown-out warning, and a Look-Dev Check (grey, white, black and chrome balls plus a colour chart, never rendered).
Batch Render: every camera × look × lighting style × outfit, as stills or animations, into tidy folders.
Requirements
Blender 5.2 LTS or newer. Developed and tested on Blender 5.3 and 5.2 LTS (Windows).
For Blender 4.2 to 5.1, use look_kit.py from the 1.x version in this repository.
Install
Download look_kit-2.6.0.zip from Releases. Don't unzip it.
Drag the zip into Blender, or go to Edit > Preferences > Get Extensions, open the drop-down menu (top right), choose Install from Disk, pick the zip, and enable Look Kit.
Upgrading from 1.x
Edit > Preferences > Add-ons: find the old Look Kit, disable it and click Remove.
Install 2.6.0 as above.

Files made with 1.x keep working. The old "Set Up Compositor Grade" is replaced by the Lens & Film Finish: delete the old grade nodes, or keep them and add the finish on top.

Quick start
Pose your characters and set the active camera.
Press N in the 3D viewport and open the Look Kit tab.
Subjects: select a character's armature (or its meshes) and click +. For a logo, product or prop, select its objects and click +: it's added as an Object.
Look: pick a look and click Apply Look.
Skin: click Apply Skin. If your skin materials aren't named like skin, body or face, change "Apply To".
Eyes: click Set Up Eyes.
Lighting: pick a style, click Build Lights, then use the sliders.
Camera: pick a lens and a framing.
Environment: pick a background and click Apply Background.
Final Render: fix anything the check lists, then click Render Final Image or Render Final Animation.

Clicking a button again updates its result instead of stacking a new one, and every X button cleanly undoes its section.

Tips
Blinks need a shape key with "blink" or "eyes closed" in its name, for example Blink, EyeBlink_L or eyesClosed.
Subsurface Depth is in metres. About 0.01 to 0.03 suits a human-sized character at real scale.
Name lashes, brows and makeup cards with "lash", "brow" or "makeup" so the ink skips them. Hair meshes named like hair are skipped too.
Outline thickness is in world units: try about 0.002 for close-ups and 0.004 for full-body shots.
Match Photo: spread 5 to 8 pins over the body (head, both hands, both feet, hips). Pins bunched in one spot can fit the wrong camera.
Known limitations
Eye aim needs eye bones or separate eye objects. Without them, everything except aim still works.
Skin needs a Principled BSDF connected straight to the material output. Materials built from node groups are skipped and listed.
Ink 2.0 needs the Normal, Z and Cryptomatte Object passes. Look Kit turns them on, so leave them on.
Depth of field focuses on one subject at a time.
A collection instance can't be a subject yet. Select the real objects, or use Object > Apply > Make Instances Real.
Credits

Created by Voxelust, with code and technical help from Claude, an AI assistant made by Anthropic. The idea, art direction, testing in Blender and publishing are by the creator.

License

GPL-3.0-or-later. See LICENSE.

For developers

Pull requests are welcome. The automated tests run headless with a bpy module matching the Blender version:Look Kit

A Blender add-on that speeds up the slow part of a render: making it look finished. It handles the lens and film finish, skin and eyes, lighting, ink outlines, the camera, the background and the final render, all driven by Looks you can tweak and save.

It works on characters and on objects (a logo, a product, a prop), for single images and for animations.

Add a screenshot or a before/after image here (use work you made yourself).

Latest version: 2.6.0 · Blender 5.2 LTS and newer · Download · What's new

Testers wanted

Look Kit is made by one artist and is still young. I want to hear from everyone: beginners and pros, stylized and realistic, SFW and NSFW artists.

Please try to break it. Use it on your own characters and scenes, try strange setups, and tell me:

what broke, or gave an ugly result
what confused you, or what you expected a button to do
what took too long
what you wanted that isn't there

Open an issue with your Blender version, your render engine (EEVEE or Cycles), what you clicked, and the message at the bottom of Blender or in the system console (Window > Toggle System Console). A screenshot helps a lot.

Features
Subjects
Mark each Character or Object once. Each gets its own skin, eyes, outline and lighting, and every tool works on the subject picked in the list. No selecting needed.
Works with one character, several, or characters inside a full environment.
Objects can be meshes, text and curves in separate pieces, even a logo a few centimetres across.
With no subjects added, the tools use the selection.
Looks
Built-in looks: Neutral, Glossy Cinematic, Phone Snapshot, Low-Key Studio, Sunlit Haze, Gritty Detail, Inked 3D.
Tweak any look and save it as your own. Looks are small .json files you can export and share.
Lens & Film Finish (compositor)
Bloom, halation, soft-lens diffusion, colour fringe, lens distortion, vignette, sharpen, clarity, lens dirt, streaks, split-tone grade, lifted blacks and film grain.
Live sliders and a Before/After toggle. Your own compositor nodes are never deleted.
Skin
Upgrades your existing skin materials instead of replacing them: subsurface glow, oil sheen, pores, freckles, wet skin and edge depth.
Paintable sweat and flush areas.
Remove puts the material back exactly as it was.
Eyes
Wet eyes, and a catchlight that shows only as a reflection in the eyes.
Depth of field locked to the eye, following it through animation.
Eyes that look at the camera or at a target you move.
Eye Life: one click adds natural blinks and eye darts as keyframes.
Lighting
Ten styles that follow your subject: Studio, Classic, Soft Beauty, Dramatic Rim, Low Key, Neon, Sunlit, Rembrandt, One Sun, Product.
Live sliders, real colour temperature in Kelvin, and lights you tweak by hand keep your changes.
Gobos: light through blinds, a window, leaves or a lattice.
Ink
Ink 2.0: comic-style outer, inner and overlap lines with an optional white edge line, drawn from the render. Hair-safe, EEVEE and Cycles. Never inks physics or rig helper meshes.
Hull outlines as a classic alternative.
Camera
Lens presets (portrait, hero low angle, phone selfie and more) and one-click framing, from full body to face close-up.
Frame Whole Object and Focus on Subject for logos and products.
Composition guides, handheld shake and camera moves.
Match Photo: line the camera up with a reference photo by dragging pins.
Environment
Studio backdrop, gradient, solid or HDRI background, shadow-catching floor and haze, all sized to your subject.
Environment Balance darkens, mutes or softens everything except your subjects.
Rendering
Final Render: shape and size presets, quality tiers, a pre-render check with one-click fixes, a quick test render, your signature on the image, and an automatic MP4 for animations.
Exposure Check with a blown-out warning, and a Look-Dev Check (grey, white, black and chrome balls plus a colour chart, never rendered).
Batch Render: every camera × look × lighting style × outfit, as stills or animations, into tidy folders.
Requirements
Blender 5.2 LTS or newer. Developed and tested on Blender 5.3 and 5.2 LTS (Windows).
For Blender 4.2 to 5.1, use look_kit.py from the 1.x version in this repository.
Install
Download look_kit-2.6.0.zip from Releases. Don't unzip it.
Drag the zip into Blender, or go to Edit > Preferences > Get Extensions, open the drop-down menu (top right), choose Install from Disk, pick the zip, and enable Look Kit.
Upgrading from 1.x
Edit > Preferences > Add-ons: find the old Look Kit, disable it and click Remove.
Install 2.6.0 as above.

Files made with 1.x keep working. The old "Set Up Compositor Grade" is replaced by the Lens & Film Finish: delete the old grade nodes, or keep them and add the finish on top.

Quick start
Pose your characters and set the active camera.
Press N in the 3D viewport and open the Look Kit tab.
Subjects: select a character's armature (or its meshes) and click +. For a logo, product or prop, select its objects and click +: it's added as an Object.
Look: pick a look and click Apply Look.
Skin: click Apply Skin. If your skin materials aren't named like skin, body or face, change "Apply To".
Eyes: click Set Up Eyes.
Lighting: pick a style, click Build Lights, then use the sliders.
Camera: pick a lens and a framing.
Environment: pick a background and click Apply Background.
Final Render: fix anything the check lists, then click Render Final Image or Render Final Animation.

Clicking a button again updates its result instead of stacking a new one, and every X button cleanly undoes its section.

Tips
Blinks need a shape key with "blink" or "eyes closed" in its name, for example Blink, EyeBlink_L or eyesClosed.
Subsurface Depth is in metres. About 0.01 to 0.03 suits a human-sized character at real scale.
Name lashes, brows and makeup cards with "lash", "brow" or "makeup" so the ink skips them. Hair meshes named like hair are skipped too.
Outline thickness is in world units: try about 0.002 for close-ups and 0.004 for full-body shots.
Match Photo: spread 5 to 8 pins over the body (head, both hands, both feet, hips). Pins bunched in one spot can fit the wrong camera.
Known limitations
Eye aim needs eye bones or separate eye objects. Without them, everything except aim still works.
Skin needs a Principled BSDF connected straight to the material output. Materials built from node groups are skipped and listed.
Ink 2.0 needs the Normal, Z and Cryptomatte Object passes. Look Kit turns them on, so leave them on.
Depth of field focuses on one subject at a time.
A collection instance can't be a subject yet. Select the real objects, or use Object > Apply > Make Instances Real.
Credits

Created by Voxelust, with code and technical help from Claude, an AI assistant made by Anthropic. The idea, art direction, testing in Blender and publishing are by the creator.

License

GPL-3.0-or-later. See LICENSE.

For developers

Pull requests are welcome. The automated tests run headless with a bpy module matching the Blender version:
