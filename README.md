# Home workout

A mobile-first web app for training at home, built on the free exercise videos from
[namnq/workout-free-videos](https://github.com/namnq/workout-free-videos).

## What it does

- **Exercise library:** 143 looping exercise videos. Search, and filter by body region, equipment (at home, no equipment, any, gym), muscle, level, and joints to go easy on (knees, lower back, shoulders, wrists).
- **Exercise details:** the video, muscles worked, equipment, form cues, step-by-step instructions and tips.
- **Starter plans:** full body with no equipment, full body with dumbbells, and a mobility and recovery session.
- **Your own workouts:** pick exercises and set sets, reps or seconds, rest time and a note for each one.
- **Workout player:** follows your plan set by set, with a rest countdown, beeps, vibration and screen wake lock where the browser allows them.
- **History:** every finished workout, with a 7-day count.

Workouts and history are saved in your browser's local storage on each device.

## Run it

It is a static site with no build step. Open `index.html` through any web server, for example:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000. It also works on GitHub Pages.

## Files

```
index.html      the whole app (HTML, CSS and JavaScript)
data.json       exercise data (English fields) taken from the original repo
video/<slug>.mp4  exercise clips from the original repo, unchanged
thumbs/<slug>.jpg one still frame per clip, made with ffmpeg
```

## Credits

All exercise videos and exercise data (names, muscles, equipment, levels, form cues,
instructions and tips) come from **[Workout Free Videos](https://github.com/namnq/workout-free-videos)**
by [namnq](https://github.com/namnq), version 2.2.0. The original project released them into the
public domain under [CC0 1.0 Universal](https://github.com/namnq/workout-free-videos/blob/main/LICENSE).
Credit is not required by that license, but it is given here with thanks.

The video files are copied unchanged. `data.json` keeps only the English fields the app uses.
The thumbnails are still frames taken from those videos.

## Disclaimer

This app is for general fitness. Check with a doctor or physiotherapist before starting
if you have an injury or a health condition.
