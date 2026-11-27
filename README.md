# Hands in the browser

This copy includes the pinch solution. It is not the attendee repo. The attendee repo leaves `isPinch` as `return false`.

A beginner workshop. One HTML file runs the MediaPipe hand landmarker in the browser. Pointing up and pointing down scroll this page. In this copy, a finished pinch plays one beep.

This does not run on Wikipedia. The gestures move this page only.

## Open the page

Chrome blocks the camera on a file URL. Serve this folder, then open the local address.

```bash
python3 -m http.server 8080
```

Open http://localhost:8080/index.html. Click Start camera. Allow the camera.

Point your index finger up. This page scrolls up. Point it down. This page scrolls down. The camera card stays in place.

The first load downloads the hand model from Google. The camera picture stays in this browser.

## Pinch

[`isPinch` in gestures.js](gestures.js) is finished. Thumb tip is point 4. Index tip is point 8. The function returns true when that distance is under `PINCH_MAX_DISTANCE`.

`playPinchSound` in `index.html` is already written. When `isPinch` returns true, the page plays one beep.

`isPointingUp` and `isPointingDown` in [gestures.js](gestures.js) are complete. The same three functions are pasted inside `index.html`.

## Files

- [index.html](index.html) is the page. It opens the camera, draws the hand, and scrolls this page.
- [gestures.js](gestures.js) holds `isPointingUp`, `isPointingDown`, and `isPinch`.
- [run-of-show.md](run-of-show.md) is the facilitator script.
