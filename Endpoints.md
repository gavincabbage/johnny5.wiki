# Core

```
POST /move/{direction}
```
Move in the given direction - forward, back, left, right or stop.

```
POST /look/{direction}
```
Look in the given direction - up, down, left, right or center.

```
POST, DELETE /leds/{color}
```
Turn on (POST) or turn off (DELETE) the given led - *colors TBD*

# Feed

```
GET /feed
```
Used to render camera feed in an `<img>` tag.

# Web

*TBD*