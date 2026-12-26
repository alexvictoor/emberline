# Emberline

An original behind-the-ship arcade shooter for the browser, inspired by late-1980s home computer flyers.
Race a courier glider through four worlds, follow the embers, and break the Warden at the end of each one.

**Play:** https://alexvictoor.github.io/emberline/

It works on computers and phones, and can be installed to play offline.

## Controls

| Action | Computer | Phone |
|---|---|---|
| Steer | Mouse, arrows or WASD | Tilt the phone, or drag |
| Fire | Space or click | Automatic |
| Boost | Shift | Boost button |
| Roll through shots | E | Roll button |
| Nova | F | Nova button |
| Pause | P | Pause button |

Gamepads work too. To install on Android, tap Install in the menu. On iPhone, open the page in Safari, tap Share, then Add to Home Screen.

## Development

There is no build step. Serve the folder and open it:

```sh
python3 -m http.server
```

The game is in `index.html`. Tilt and offline play need HTTPS or `localhost`.
When you change any file, increase `VERSION` in `sw.js` so installed copies update.

## Third-party files

- [three.js](https://threejs.org) 0.187.0, MIT, in `vendor/three`
- Barlow and Big Shoulders Display fonts, licences in `fonts`
