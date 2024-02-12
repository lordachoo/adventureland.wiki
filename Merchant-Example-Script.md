# Merchant Example Code Description

- Stuff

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

