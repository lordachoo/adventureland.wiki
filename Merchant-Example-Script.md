# Merchant Example Code Description

- Stuff

## Goblin Guy (Ron)

- Location: Wizards Crib -- Left of Main map , Main Area
- Donate: 1M Gold == 3.2M Exp (3.2 gold/exp)

## Code

### Merchant booth auto open/close

- You get merchant exp for having booth open periodically so this lets you leave it open but still run around.
- Must be in an interval check so it keeps checking / triggering

```js
// Every second example
setInterval(function(){
    if (character.ctype === "merchant" && is_moving(character) && character.stand) close_stand();
    if (character.ctype === "merchant" && !is_moving(character) && !character.stand) open_stand();
},1000);
```

### Exp Tracker

```js
setTimeout(
    function () {
        setInterval(
            function () {
                for (var id in players) {
                    var player = players[id];
                    if (player.type == "merchant" && player.p.stand) {
                        var xp = 1000;
                        if (player.level <= 40) {
                            xp = G.levels[player.level] / 100;
                        } else if (player.level <= 60) {
                            xp = G.levels[player.level] / 200;
                        } else if (player.level <= 70) {
                            xp = G.levels[player.level] / 400;
                        } else {
                            xp = G.levels[70] / 400;
                        }
                        xp = parseInt(Math.round(xp));
                        player.xp += xp;
                        player.socket.emit("game_log", "Gained " + to_pretty_num(xp) + " marketing XP");
                        player.socket.emit("disappearing_text", {
                            message: "+" + xp,
                            x: player.x,
                            y: player.y - 32,
                            args: { color: "gray", size: "large" },
                        });
                        resend(player, "reopen+u+cid");
                    }
                }
            },
            3 * 60 * 60 * 1000,
        ); //3
    },
    1 * 60 * 60 * 1000,
); //1
```

