I managed to get few playtesters to playtest my game and this is how it went. (for privacy purpose the names of the playtesters will be anonymous)

On my first playtest, they really loved the atmosphere and it was clear that there was a bug with one of the jumpscares.

![](https://cdn.discordapp.com/attachments/442793155310518272/839993892295409684/unknown.png)

I went and tested it myself and it was indeed a problem so I went back into the code and modified it where the collider will only happen once so the audio file won't happen again which it worked.

![](https://cdn.discordapp.com/attachments/442793155310518272/839994741222408242/unknown.png)

They skipped the first lamp but when they saw the text while looking at the key they figured out that you can move the Lamp with the mouse.

![](https://cdn.discordapp.com/attachments/442793155310518272/839995498731798578/unknown.png)

The Lamps are a little bit too dark so I made them a little bit brighter but not too bright or the game will lose the intense horror element.


ON my second playtest, they also loved the atmosphere however there are some minor issues that can be easily tweaked. 

![](https://cdn.discordapp.com/attachments/442793155310518272/839996517620121600/unknown.png)

This was a very valuable information because if they player quickly picks up the key they might never know that they can pick the Lamp up so I made another UI and a box collider for the Lamp saying "Hold left click to move the Lamp" so that when they picked up the key there would still be a text there.

![](https://cdn.discordapp.com/attachments/442793155310518272/839997394133057536/unknown.png)

The Lamps are still too dim so I decided to make a whole new code for the brightness of the light, where the light will randomly go brighter and dimmer which makes a realistic lamp feel.

![](https://cdn.discordapp.com/attachments/442793155310518272/839997959378042920/unknown.png)

There was also an issue with the Lamp going out of the house which I spent hours trying to figure out how to make it have a rigidbody while being moved at the same time but it was out of my coding capability.


