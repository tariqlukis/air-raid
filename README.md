# Tariq Lukis · Game development

[Portfolio](https://tariqlukis.github.io/air-raid/) · [Play Air Raid](https://tariqlukis.github.io/air-raid/play/)

## Air Raid

An arcade passing game I designed and programmed for a school project in Unity 6 and C#. Play in a desktop browser with WebGL 2 and a keyboard.

Click **Start**. Move with **←** and **→** and press **Space** to throw. A regular catch scores 100 points. The larger bonus receiver is worth 250. Three interceptions end the round.

### Gameplay systems

- The quarterback moves within a fixed range and launches each football from a point on the throwing hand.
- A coroutine spawns a randomized mix of receivers and defenders. Multiple entries in the spawn list control how often each player type appears.
- Trigger collisions determine the outcome of a pass. Catch animations, sound effects, particles and the scoreboard respond to the same event.
- The game manager tracks round state, score and remaining lives. Restart reloads the scene.

### Credits

Game design, gameplay programming and integration by Tariq Lukis. The project uses third-party art and audio from the Unity Asset Store.

- [Pro Football Field](https://assetstore.unity.com/packages/3d/props/pro-football-field-193646)
- [Free Sport Balls](https://assetstore.unity.com/packages/3d/props/free-sport-balls-293937)
- [American Football Player Pack](https://assetstore.unity.com/packages/3d/characters/american-football-player-pack-83603)
- [Free Sound Effects Pack](https://assetstore.unity.com/packages/audio/sound-fx/free-sound-effects-pack-155776)
- [Comic Explosion Effect](https://assetstore.unity.com/packages/vfx/particles/fire-explosions/comic-explosion-effect-317348)
- [Free Crowd Cheering Sounds](https://assetstore.unity.com/packages/audio/sound-fx/free-crowd-cheering-sounds-225494)

### Repository

This repository hosts the portfolio, a gameplay preview and the compiled browser game. The Unity project and editable asset packs are kept separately. To preview the site locally, run `python -m http.server 8000` in this directory and open [localhost](http://localhost:8000/).
