# Scene-Locked: The Milo Animation Formula

[![u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d.svg)](https://make.fun/bounty/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d)

[![rank](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/P0hyujs/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/rank.svg)](https://make.fun/bounty/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/leaderboard)

[![reward](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/P0hyujs/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/reward.svg)](https://make.fun/bounty/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/leaderboard)

A scene-locked formula for short Milo animations, built for the
[make.fun Milo Animation Formula bounty](https://make.fun/bounty/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d).

> PROMPT = [MILO LOCK] + [scene beat] + [camera]. MILO LOCK (verbatim every prompt): 'Milo, round orange tabby, cream muzzle+belly, 3 forehead stripes, big amber eyes, teal scarf, 2.5-head proportions, soft 3D fur, wet sheen'; neg: 'extra limbs, collar, drift'. SOUND LOCK: rain-loop bed -18dB; lantern hum 220Hz sine+glass tick; felt-piano motif D major 72bpm, made once, reused; no dialogue, meows only. TOOLS: Midjourney v6 --cref [Milo sheet] --cw 100 --sref [style frame] --ar 16:9; Kling image-to-video 5s, motion 3, seed 42, camera locked; DaVinci teal-amber LUT. WORKFLOW: 1) 4-view sheet, pick hero frame 2) storyboard stills, approve 3) animate stills only, never text-to-video 4) chain last→next first frame 5) grade+mix. SCENES: 1 rainy street, Milo enters left 2 shakes off under awning 3 hears hum, follows glow 4 finds lantern in alley 5 paw on glass, light warms, rain eases 6 asleep in glow. LOOK: wet cobblestone shine, lantern sole warm source, 35mm, shallow DOF, rim light.

## Run

```
node main.ts
# writes entry.txt to $MAKEFUN_OUTPUT_DIR (default: ./out)
```

## License

MIT — see [LICENSE](LICENSE).
