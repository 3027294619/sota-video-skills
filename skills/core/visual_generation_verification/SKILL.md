# Verify and Deliver Generated Visuals

## Turn the brief into checkable items

- Write the brief as a short list of items you can count or see, such as the number of objects, the visible text, the colours, the camera angle and the shot length.

- Name the reference image as the standard for likeness and modelling, and list the exact features that must match it.

- Lock the reference to the library original, record its exact file path in the brief, and never substitute a generated copy or a self made three view for it, because each copy drifts a little further from the original.

- Write ordered actions as an ordered list in the brief, such as dragons first wrap around the body and then rush out toward the enemy, and recheck that order after every revision.

- Write the clean skin phrase into the first generation prompt for a photorealistic person, using the words 皮肤干净无暇、没有雀斑痣, and never fix spots afterwards, because post-generation spot removal re-draws the face and changes it.

- State the native aspect ratio in the first prompt, such as native 9:16 vertical, and do not crop a landscape shot to make a vertical one.

- Split one shot that holds several effects or actions into one shot per effect, so a failure in one effect does not spoil the others.

- Record what to avoid in the same list, such as face close-ups when likeness keeps failing, on-screen text, subtitles, watermarks, narration and music.

## Generate and recover from a failed call

- Generate through the generation route that is connected in the session, and use the Runway connector when Runway is connected, and do not treat Runway as the only route when it is not connected.

- Wait for the generation task to report its status before you describe the result.

- Check the task status or recent work through the connected generation route after a failure or a timeout, and do not repeat the generation call until you know whether the first call completed.

- Treat a repeated failure at the same step as a signal to simplify the shot or change the approach, and tell the user what you changed.

- When a video looks stiff because only the camera moves, rebuild that shot as a pure text video prompt or as single-move shots, so the subject itself moves.

- Record a refused edit as a tool limit after one clear retry, such as a bust size edit refused by the image tool, and do not keep retrying the same edit with new phrasing.

## Check every version before calling it done

- Inspect the finished image directly, and extract and inspect frames from a finished video, before you claim the version is done.

- Count each countable item on cropped and enlarged frames, compare the likeness and modelling against the reference, and read any text in the image and check that every letter is legible.

- Check likeness and modelling at the size the user will actually view it, as well as on cropped and enlarged frames, because a detail that passes enlarged can read wrong at viewing size, such as glossy silk reading as armour.

- Derive a later keyframe directly from the approved first keyframe image, change only the action, and compare the faces side by side on cropped and enlarged frames before you claim the two images show the same person.

- Place each extracted frame beside the locked reference and beside the matching frame from the next shot, and judge likeness and modelling only from that side by side view, never from a single frame or from a written description.

- Re-anchor every short shot from the locked three view and the approved keyframe, and never chain a shot from the previous shot last frame, because chaining carries each small drift into the next shot.

- Hold a version that shows a modelling flaw in the frame check, regenerate the drifted shot, and do not deliver the flawed version with the flaw listed as a known flaw.

- State how the video was built before you deliver it, naming whether it is one generated take or several separately generated shots spliced together, so the user does not discover the construction after delivery.

- Show the side by side comparison to the user and report only what you can see in it, and do not certify that a frame matches the standard yourself, because the user judges likeness and modelling at a glance and your own call has been wrong before.

- Compare each revision against the last approved version as well as the brief, so a fix to one item does not silently break another item that was already right.

- Check that the camera framing stays as briefed through the whole shot, check each splice join frame by frame, and use a freeze tail on the last good wide frame when the tail zooms or drifts.

- Name the trade-off in plain words when two requirements conflict, and ask the user to choose which one wins before you generate another version.

- Correct an earlier claim at once when a later check shows it was wrong, and hold the next step until the faulty version is replaced or its fallback is agreed.

- Use a simple fallback for text that keeps degrading, such as a plain glow with no character, and keep the meaning the same.

## Deliver a version the user can open

- Save a JPG copy of each finished image and deliver the original video file with no light copy, and name the Library path for each file in your reply.

- Keep originals only and do not create a mini copy, a light copy or a 480p copy of any video, because the user ordered all such copies deleted on 2026-11-26 and keeps them in recoverable trash only until 2026-12-26.

- Clean up raw generation outputs and superseded versions right after a build, so the original is the only copy left.

- Rename finished videos with clear Chinese names, so the user can pick a video by name without opening it.

- List the finished videos in a video directory page with their names visible, because the Library grid shows only thumbnails with no name on hover.

- Send the original file only in chat, and do not attach a second lighter version beside it.

- In chat, send one video per message bubble, with its name, resolution and size as the label text directly above the attachment, because chat attachments show no filename, and a message carrying two videos shows two identical thumbnails with nothing to tell them apart.

- Treat a grey box, a spinning loader or a not found message as a delivery problem, not proof of a format problem, and try the JPG copy and the Library path before you blame one format.

- Ask what the user sees when a delivery still fails, such as a grey box or a spinner, and offer the next route instead of sending the same file again.

## Available connectors

- [Runway](/opt/hatch/connectors/runway_mcp/CONNECTOR.md) for generating and editing video and images, and for checking a generation task.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer back and side views with no face close-up when a face keeps diverging from the reference, and keep the verified armour and weapon details in frame.

- Offer a still keyframe first when a moving shot keeps losing countable details, and generate the video only after the keyframe passes the check.

- Offer a shorter or simpler shot when a long shot keeps dropping effects, and keep the story and the ending hook unchanged.
