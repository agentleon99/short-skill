---
name: code-video
description: Build the paste-ready production prompt for a narrated full-3D Short of a "Tam Won't Stay Gone" episode (or another story script) for the Higgsfield Code Video Pipeline V2 skill.
---

# Code-Video prompt

This skill writes one production prompt for one episode. The prompt is pasted into a code-capable session (such as Claude Code) that has Higgsfield connected and the Higgsfield Code Video Pipeline V2 skill attached. That pipeline makes a narrated film: one narrator's voice over animation built with code. Characters do not speak on screen, so there is no lip sync.

## What to do

1. Read the episode number from the request. If none is given, use Episode 1 and say so in one line.
2. Take that episode's row from "Episodes" below: title, story paragraph, cast, sets, the shot the camera must sell, music and narration.
3. Fill the template in "Prompt template". Replace every bracketed slot. Paste only the character descriptions for the cast of that episode.
4. Output the finished prompt in one code block, with one line above it naming the episode and the target length. Add nothing else.
5. Do not start generating video unless the user asks for that and the pipeline skill and Higgsfield tools are present in the session. If they are missing, say what needs setting up.

Rules that always hold:

- The narration is approved wording. Do not rewrite it. If the user attaches a newer script file, their file wins: rebuild the narration from it, quoting its dialogue lines word for word.
- Never promise views, virality or income.
- If the user asks for a different style (2D characters in a 3D world, or 8-bit), change only the format paragraph and the build paragraph.

## Prompt template

```
I'd like to make an original full-3D Short: Episode [N], "[TITLE]", of
"Tam Won't Stay Gone", a deadpan comedy retelling of a Vietnamese folk
tale. Use Higgsfield Code Video Pipeline V2 Skill for the workflow.

Aim for about 70 seconds, vertical 1080 x 1920. Make the characters,
creatures, objects and locations in 3D. Frame the film as a folk tale
played for comedy, with a small readable label at the start:
"Vietnamese Cinderella, but she keeps coming back".

[STORY PARAGRAPH]

Play everything straight, like a serious historical drama. Nobody on
screen laughs. Tam's face never changes: no smile, no shock, only her
eyes move. Build each magical or romantic moment big, with wind, slow
motion and a warm glow, then undercut it with something small and
cheap. Hold the shot still for a beat after every punchline. Never show
anyone being hurt, falling or in water: a tree trunk tips out of frame
and we only hear the splash.

The narration below is approved. Keep its wording and its order. The
lines in quotation marks are read by the narrator in the same dry
voice, not acted by the characters.

[NARRATION]

This is fiction, so there are no facts to check. Do keep the clothing,
buildings and objects recognisably traditional Vietnamese, not generic
East Asian, and use no modern objects. Don't add lines, characters or
plot that are not in the narration.

Generate the voice first through Higgsfield. Find Arthur in the
available ElevenLabs voices and use a dry, unhurried British delivery:
deadpan throughout, a short pause before each punchline, never laughing
at his own lines. If the voice or engine is unavailable, show me an
available alternative. Measure the actual audio before locking the
scene timing. If the take runs long, tell me which words you would trim
instead of speeding up the voice.

Build the animation with an available 3D code renderer. Use a stylised
look, like a hand-made puppet film: slightly large heads, simple
readable faces, real materials such as cotton, bamboo, clay and wood.
Warm natural light and an earthy palette of brown, indigo and moss
green. Only three things are brightly coloured: Cam's hot pink, the
Prince's gold, and anything magic, which glows soft gold.

Create these original characters and keep their appearance consistent.
Save the models and sets so later episodes reuse them.

[CHARACTER DESCRIPTIONS FOR THIS EPISODE'S CAST]

Sets for this episode: [SETS]. Use original assets and no real person's
likeness. Let the camera deliver the joke: [CAMERA SHOT]. Keep the
camera moving slowly, keep the lighting coherent, and give each scene a
visible action, not a slideshow.

Use licensed music and sound to support the comedy: [MUSIC]. Let
silence land after the punchlines. Keep the voice intelligible and the
captions clear on a phone. Render and inspect the complete MP4, then
return the video with its editable project, narration and captions.
Keep the ending intact and report any tool limitation honestly. Do not
publish it.

Read the Higgsfield Code Video Pipeline V2 Skill before starting:
https://d2ol7oe51mr4n9.cloudfront.net/user_3DiY2MbHSIvzM3FG2DOgC6Cf2MM/04bf7a4d-3474-48b6-b26c-cb2f3d5fe8c3.md
```

## Characters

Paste only the ones in the episode's cast.

- **Tam**, 20, the heroine. Slim Vietnamese woman, oval face, calm dark eyes, long black hair tied low. Village look: faded brown halter bodice, patched dark skirt, black crow-beak headscarf, bare feet. Festival look: pale-gold silk dress, flat palm-leaf hat, golden slippers. Royal look: red and gold brocade robe, gold hairpin. One neutral expression, always.
- **Cam**, 18, her stepsister. Rounder and shorter, round face, big expressive eyes, too much red lipstick, a pink ribbon in a tight bun. Hot-pink bodice and bright green skirt. From Episode 5 she wears Tam's royal robe, crooked. From the end of Episode 6 she is a wreck: wild hair, smeared lipstick, one twitching eye.
- **Stepmother**, 50. Tall, sharp cheekbones, thin lips, one raised eyebrow, dark velvet turban, dark purple four-panel dress. Arms always crossed.
- **The Fairy**, looks 70. An old male spirit, not a winged fairy. Small and thin, white beard down to his belt, bald on top, patched white robe, bamboo staff taller than he is, a flat empty money pouch. Always arrives in far too much smoke, bent over and coughing.
- **The Prince**, 25. Tall and handsome, large shining eyes that fill with tears, black court hat, bright gold robe that always moves in a breeze. Poses when he is on screen.
- **The Guard**, 45. Very large, enormous black beard, kind small eyes, red cheeks, big hairy feet, dark leather armour, spear. Blushes easily.
- **Minor roles:** a thumb-sized goby fish that becomes pig-sized and bored; a scruffy brown hen with one wing held out; a flock of fat sparrows; a white pony no taller than Tam's hip; a small yellow bird with an unblinking stare; a tiny cheerful old lady of 80 with a big open cloth bag; a green frog with a lipstick smear and a pink ribbon.

## Episodes

### Episode 1: One Fish

- **Story paragraph:** Open on the theft: Cam tips Tam's shrimp into her own basket and runs. Tam cries, and the Fairy arrives in far too much smoke. He finds one tiny fish in the basket, shows his empty pouch, gives three instructions and vanishes. Tam drops the fish in the well and sings one note. End on the fish risen from the well, now the size of a pig, and Cam behind a tree with a frying pan.
- **Cast:** Tam, Cam, the Fairy, the fish.
- **Sets:** a lotus pond at dawn with thin mist, a banyan tree, a mossy stone well.
- **Camera shot:** hold on Tam's unmoving face while the pig-sized fish rises slowly into frame beside her, chewing.
- **Music:** a light bamboo flute, and a heavenly choir for the smoke that stops dead on the cough.

Narration:

> Tam's stepsister, Cam, just stole all her shrimp. Again.
>
> So Tam did the only sensible thing. She cried.
>
> And in this village, when a good girl cries, a fairy appears. In a great deal of smoke. Too much smoke, honestly.
>
> "Why are you crying, child?"
>
> "She took everything."
>
> The fairy checked her basket. "Not everything. You have one fish."
>
> One fish. That was the magic. The entire rescue package.
>
> "Magic," said the fairy, "has a budget."
>
> His instructions were simple. Love it. Feed it. Sing to it. Then he vanished. You could still hear him coughing.
>
> So Tam put the fish in the well and sang it one note. It was not a good note.
>
> By morning, the fish was the size of a pig.
>
> "I fed you twice," said Tam.
>
> The fish said nothing. It was chewing.
>
> And behind the banyan tree, Cam was watching. Holding a frying pan.

### Episode 2: Fish Soup

- **Story paragraph:** Open on two huge smiles over a lidded, steaming pot. Tam runs to the well: one bubble, then one fish bone. The Fairy arrives and they cry side by side on the well. He tells her to bury the bones in four jars. A hen blocks her path with one wing out and will not help until it is paid a whole bag of rice. End on Stepmother at the gate and the earth glowing over the buried jars.
- **Cast:** Tam, Stepmother, Cam, the Fairy, the hen.
- **Sets:** the farmhouse interior by lamp light, the well at dusk, a red brick courtyard at noon, a garden corner under a starfruit tree.
- **Camera shot:** Tam and the Fairy sitting side by side on the well, both facing the camera, crying in silence.
- **Music:** tense plucked strings over the dinner, a sad solo fiddle at the well, silence for the hen.

Narration:

> Tam came home to something frightening. Her stepmother was smiling.
>
> "Sit. Eat. We made soup."
>
> Tam looked at the pot. Then at the smiles. "What kind of soup?"
>
> Nobody answered. Cam burped.
>
> Tam ran to the well and sang her one note. One bubble came up. Then one fish bone.
>
> So she cried. And right on time, the smoke arrived, with the fairy somewhere inside it.
>
> "Why are you crying, child?"
>
> "They ate my fish."
>
> The fairy went very quiet. "That was my only fish."
>
> They sat and cried together for a while. Then he had a plan.
>
> "Put the bones in four jars. Bury them."
>
> "Is that magic or cleaning?"
>
> "Both."
>
> One problem. No bones. Only a chicken, holding out one wing.
>
> "Rice first."
>
> "You can talk?"
>
> "Rice. First."
>
> It cost her the whole bag. The chicken scratched the ground once. Bones.
>
> At the gate, her stepmother had news. "The Prince wants a wife. Not you."
>
> Tam said nothing. Under her feet, the ground had started to glow.

### Episode 3: The Budget Horse

- **Story paragraph:** Open on a basket of rice and husks dumped at Tam's feet. She shouts at the sky and the Fairy arrives late, holding noodles. Sparrows sort the rice and eat half of it. The buried jars give her a dress, golden slippers and a horse the size of a dog. She rides it to the festival with her feet dragging and loses a slipper in the stream. End on the Prince holding the wet slipper up to the sunset, crying.
- **Cast:** Tam, Stepmother, Cam, the Fairy, the sparrows, the pony, the Prince, the Guard.
- **Sets:** the brick courtyard at noon, the garden corner, a wooden footbridge over a stream at sunset.
- **Camera shot:** a heroic slow-motion ride across the bridge, wide enough to show both of Tam's feet dragging on the planks.
- **Music:** distant festival drums, an epic orchestral build for the last jar that cuts to silence, then a full heroic theme on the bridge.

Narration:

> The Prince was choosing a wife, and Tam was not invited. To make sure, her stepmother poured rice and husks all over the yard.
>
> "Sort it all. Then you may come."
>
> Tam didn't bother crying this time. She just told the sky. "Hello? I'm crying!"
>
> Nothing. Then a very small puff of smoke, and the fairy, holding noodles.
>
> "I was at lunch."
>
> He sent sparrows. They sorted the rice in seconds. They also ate half of it.
>
> "They're eating it."
>
> "They charge a fee."
>
> Then they dug up the jars. One held a dress. One held golden shoes. The last one shook, glowed, and delivered her ride to the festival.
>
> "That's a pony."
>
> "It's a horse. Emotionally."
>
> So Tam rode to the festival, slowly, with both feet dragging on the ground. On the bridge, one shoe fell in the river.
>
> "My shoe! Stop!"
>
> It didn't stop. It was that kind of horse.
>
> Downstream, a prince picked up a wet shoe, and started to cry. "Find her."

### Episode 4: The Shoe Test

- **Story paragraph:** Open on the Prince holding the slipper high and vowing to marry whoever fits it. It fits his own bearded Guard perfectly. Cam's family forces her foot at it and the slipper ends up hanging from her big toe. Tam walks in, it fits and glows, and the Prince proposes on his knees. She only wants her shoe back, until he mentions free food. End on the wedding procession leaving, the Guard's quiet offer and Cam crushing a rice cake.
- **Cast:** the Prince, the Guard, Cam, Stepmother, Tam, a ring of silent villagers.
- **Sets:** a village square at midday with a low stage, a red carpet, a red cushion and festival flags.
- **Camera shot:** a close shot of the Guard's big hairy foot in the small golden slipper, sparkling, then one frozen second on everyone's faces.
- **Music:** heroic brass for the vow, cut to silence when the shoe fits the Guard. Romantic strings for Tam that stop on "I just want my shoe". Wedding drums at the end.

Narration:

> The Prince had one wet shoe and one very bad idea.
>
> "Whoever fits this shoe will be my wife!"
>
> The crowd gasped. The shoe was placed on a cushion. And the first foot it fitted belonged to his own guard. The large one. With the beard.
>
> Nobody spoke. The guard went pink. "I do."
>
> "New rule. Women only."
>
> Next came Cam, with her mother pushing from behind. They got the shoe as far as one toe.
>
> "It fits!"
>
> "That's only your big toe."
>
> "It fits emotionally."
>
> Then Tam walked in. Petals fell. The shoe slid on and began to glow. The Prince dropped to his knees and wept.
>
> "It's you. Marry me."
>
> "I just want my shoe."
>
> He thought fast, for him. "The palace has free food."
>
> Tam considered this for one long second. "Deal."
>
> So there was a wedding. The guard watched them go. "My offer still stands."
>
> And Cam crushed a rice cake in one hand. "This is not over."

### Episode 5: She's a Bird Now

- **Story paragraph:** Open on Tam at the top of a tall palm while Stepmother saws through the trunk. The trunk leaves the frame, there is a splash, and a small yellow bird climbs out of the pond. Cam goes to the palace in Tam's robe and the Prince accepts her. The bird lands beside Cam and criticises how she hangs the laundry, in Tam's voice. End on the bird staring at Cam from the Prince's hand while Cam picks up a cooking pot.
- **Cast:** Tam, Stepmother, Cam, the Prince, the yellow bird.
- **Sets:** a garden with a tall thin palm leaning over a green pond, a palace courtyard with red pillars and golden roof tiles, a laundry yard with a bamboo fence.
- **Camera shot:** stay low on Stepmother while the trunk tips out of frame behind her. The fall is never shown, only the splash is heard.
- **Music:** only the sound of sawing at first, then royal court music, then a single slow drum under the bird's stare.

Narration:

> Tam was a princess now. So when she came home to visit, her stepmother sent her up a very tall tree, and fetched a saw.
>
> "Why is the tree shaking?"
>
> "Ants. I'm scaring the ants."
>
> The tree left. There was a splash. Then silence.
>
> And then a small yellow bird climbed out of the pond, shook itself dry, and looked extremely unimpressed.
>
> Meanwhile, at the palace, Cam put on Tam's dress and hoped for the best.
>
> "You look... different."
>
> "I'm Tam. Emotionally."
>
> The Prince thought about it. "Good enough."
>
> It went well for almost a day. Then she hung his shirt on a fence, and a bird landed next to her.
>
> "Not the fence. You'll rip his shirt."
>
> "Who said that?"
>
> "Use the pole. Amateur."
>
> She ran to the Prince. "The bird is judging me!"
>
> He was feeding it from his hand. "I love this bird."
>
> The bird looked at her. She looked at the bird. Then she looked at a cooking pot.

### Episode 6: Still Back

- **Story paragraph:** Open on Cam brushing yellow feathers off her hands while a full-grown tree shoots up behind her. The Prince loves the tree and sleeps in a hammock under it. Cam has it made into a loom, and the loom speaks to her in Tam's voice. She burns it, and a new tree grows from the ashes with one golden fruit. She jumps for the fruit and it drops into a passing old lady's bag. End on Cam face down in the dirt and the fruit glowing in the bag as the old lady walks away.
- **Cast:** Cam, the Prince, Stepmother, the old lady. The loom has no face: its voice is the narrator's.
- **Sets:** the palace courtyard with a tree and a red hammock, a dim weaving room with a wooden loom, a dusty roadside with a tree and one golden fruit.
- **Camera shot:** Cam facing the camera, smug, while the tree rises behind her and her smile slowly dies without her turning round.
- **Music:** a smug little march that breaks when the tree appears, creaking wood only in the weaving room, fast drums for the burning, silence for the face in the dirt.

Narration:

> "No more bird," said Cam. She was very pleased with herself. For about one second.
>
> Then a tree grew behind her. A whole tree. Instantly.
>
> The Prince adored it. "I love this tree." He slept under it. He hugged it.
>
> So she had it chopped down and turned into a loom. A nice, quiet loom.
>
> It was not quiet.
>
> "You stole my husband."
>
> "No. No, no, no."
>
> "Also, your weaving is ugly."
>
> She burned the loom. She threw the ashes by the road, a long way away. And from the ashes grew another tree, with one golden fruit.
>
> She went to her mother. "Mother. She's a fruit now."
>
> Her mother did not look up. "Then eat the fruit."
>
> So she jumped for it. And the fruit fell, all by itself, into the bag of an old lady walking past.
>
> "I won't eat it. Just smelling."
>
> The old lady walked on. Cam stayed where she had landed. "I hate this family."
>
> And in the bag, the fruit was glowing.

### Episode 7: The Leaf

- **Story paragraph:** Open on the old lady opening her door and screaming at a stranger with a broom: Tam, in a spotless hut, with the golden fruit glowing on the shelf. The Prince stops at the tea stall, recognises a folded betel leaf and is reunited with Tam. At the palace, Cam asks how Tam keeps coming back and takes notes. She climbs a palm and tells her mother to cut. A splash, then a frog with a lipstick smear and a pink ribbon. The Fairy arrives with no budget. End on the Guard gently lifting the frog and the frog looking into the camera.
- **Cast:** the old lady, Tam, the Prince, Cam, Stepmother, the frog, the Fairy, the Guard.
- **Sets:** a tiny thatched hut with a tea stall in front, the palace courtyard, the garden with an old palm stump and a second palm beside it.
- **Camera shot:** the frog on the stump with its lipstick smear and pink ribbon clearly visible, so everyone knows who it is.
- **Music:** a warm flute in the hut, swelling romance at the tea stall that stops on "a very good leaf", silence before the frog, and the heavenly choir one last time for the Fairy.

Narration:

> An old lady came home and found a stranger sweeping her floor.
>
> "A ghost!"
>
> "A tenant. I cook, you don't scream."
>
> The old lady looked at the dinner. "Deal."
>
> So Tam lived in a fruit, on a shelf, and made tea for travellers. One of them was a prince, who was sad, and not very observant. He picked up a folded leaf and gasped.
>
> "Only my wife folds a leaf like this!"
>
> "You missed my whole face changing. But you know a leaf."
>
> "It's a very good leaf."
>
> Back at the palace, Cam had one question. "How do you keep coming back?"
>
> "Easy. Fall off a tree. Become a bird."
>
> "Tree. Bird. Got it."
>
> She climbed the tallest palm she could find. "Mother. Cut."
>
> There was a splash. Then a frog.
>
> "Ribbit."
>
> Right on time, the smoke arrived. "Why are you crying, child?" The fairy checked his pouch. "Sorry. No budget."
>
> But the guard knelt down and picked the frog up, very gently. "My offer still stands."

## Using it for another story

If the user gives a different script, keep the template's order and write each part from their script: what to make and with which workflow, the format and label, the story told in order, the tone rules, the approved narration, what must not be invented, the voice, the look and characters, the sets and the one shot the camera must sell, the sound, then the check of the real MP4 and the honest report. Write narration of roughly 150 to 180 words that opens inside the conflict, quotes the script's dialogue word for word, and ends on the episode's last beat. Show the narration with the prompt so the user can change it before running anything.
