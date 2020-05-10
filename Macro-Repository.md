
# Macro Repository
* [Apply Bleed Condition to Target](#apply-bleed-condition)

## Apply Bleed Condition
This macro needs to be placed in the Successful attack field for a weapon. Upon a successful attack, it will check if the AP of the struck location is <= 1, if so, it applies a bleed condition.
```javascript
let data = JSON.parse(args[0])
let target = canvas.tokens.get(data.speakerDefend.token);
let hitloc = data.hitloc.value;
let armor = game.actors.get(data.speakerDefend.actor).prepareItems().AP;

if (armor[hitloc].value <= 1) {
  let numBleeds = 0;
  let bleedArr = []
  target.data.effects.forEach(effect => {
    if (typeof(effect) == 'string' && effect.includes('bleeding')) {
      let str = effect.slice(32)
      numBleeds += parseInt(str.replace(/^\D+/g, ''))
    } else {
      bleedArr.push(effect)
    }
  })
  numBleeds += 1;
  let bleedAmt = numBleeds
  console.log("Num Bleeds " + bleedAmt)
  if (numBleeds < 5) {
  	console.log('Less than 5')
    bleedArr.push(`systems/wfrp4e/icons/conditions/bleeding${numBleeds}.png`)
  } else {
    let avail = [4, 3, 2, 1]
    while (numBleeds > 4 && avail.length > 0) {
    	console.log(avail[0])
      numBleeds -= avail[0]
      bleedArr.push(`systems/wfrp4e/icons/conditions/bleeding${avail[0]}.png`)
      console.log(bleedArr)
      avail.shift()
    }
    bleedArr.push(`systems/wfrp4e/icons/conditions/bleeding${numBleeds}.png`)
  }
  console.log(bleedArr)
  let chatData = {
    user: game.user._id,
    speaker: ChatMessage.getSpeaker(),
    content: `Hit Location has <= 1 AP, applying Bleed condition. <br> ${bleedAmt - 1} -> ${bleedAmt}`
  };

  ChatMessage.create(chatData, {});
  await target.update({
    effects: []
  });
  for (let bleed of bleedArr) {
    await target.toggleEffect(bleed)
  }
}

```

***