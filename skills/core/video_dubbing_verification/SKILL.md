# Dub and Verify Video Dialogue

## Lock the script and voices before you dub

- Write each dubbed line as one entry with the speaker, the exact words and the start and end times in seconds from the approved script.

- Lock one voice to each character and record the voice name and voice id beside the character name, and use that voice for every line by that character.

- Check which text to speech route is connected in the session with `muse.connector_search` before you generate, and use the connected route.

- Test a text to speech route that has never run with one short line before you use it for a scene.

- Generate the dub only after the script and the voices are approved, and generate the approved lines without asking again for each line.

- Report a voice safety refusal at once and ask the user which approved voice to use instead, and never work around the refusal with new wording.

## Strip the original audio, re-time the video and dub in that order

- Remove the original generator audio track from the video completely before you mix any dub, because layering the dub over the original track leaves two voices speaking at once.

- Check the finished video against the script times first, and re-time the video in editing when an action lands late, because the generator stretches actions such as a wake up no matter how the prompt is worded.

- Place each dubbed line at its script time after the video is re-timed, and never move a line to match a late action in the video.

- Generate one line in one call, so a bad line can be retried on its own, and trim a generated clip that repeats the line before you mix it.

- Give one emotion in one call when the route supports emotion, and split a passage that holds several emotions into one call per sentence.

## Verify the dub with word timestamps before you deliver

- Transcribe the finished dubbed video with a transcription route that returns word timestamps, and read the start and end time of every word.

- Compare each word time against the script window for that line, and compare the speaker of each line against the script, before you call the version done.

- Treat a volume check as proof that sound exists only, and never treat it as proof of the words spoken or the speaker.

- Report only the measured word times and the speaker for each line, and let the user judge whether the dub is right, because your own call that a dub matches has been wrong before.

- Fix a line that lands outside its window or belongs to the wrong speaker by re-timing the video or regenerating that line, and verify the fix with a fresh transcription before you deliver it again.

## Available connectors

- [ElevenLabs](/opt/hatch/connectors/elevenlabs/CONNECTOR.md) for generating dubbed lines with a locked voice.

- [Doubao TTS](~/workspace/custom-connectors/custom.doubao-tts/CONNECTOR.md) for generating Chinese dubbed lines with per sentence emotion control.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer to re-time the video first when the dub keeps landing late, instead of shifting the script times to fit the video.

- Offer a fresh transcription of the whole dubbed video when one line is wrong, instead of trusting a spot check of that line alone.

- Offer to keep the generator audio out entirely when a scene has no dubbed lines, instead of leaving a stray voice in the mix.
