# Merchant Example Code Description

- Stuff

## Code

```js
    //Opens the merchant-stand when standing. Closes it when moving.
    if (character.ctype === "merchant" && is_moving(character) && character.stand) close_stand();
    if (character.ctype === "merchant" && !is_moving(character) && !character.stand) open_stand();
```

