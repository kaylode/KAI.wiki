Listen to voice channel, do speech recognition and transcribe sound into text. This features only works using Discord.js.

Discord.py does not officially support voice recognition when I do this project, so I came up with an idea to use another bot written in JavaScript, I named it K.A.I Listener (Kai-el for short). It will join into the voice channel and listen to user's talking. If trigger words are spoken, Kai-el will send that command message to the text channel that will trigger K.A.I.

At the time, I have found a super-cool JS library by [Rei-x](https://github.com/Rei-x/discord-speech-recognition) that do speech recognition, and the results are very promising.

## Usage:

- Install libraries
```
npm i discord-speech-recognition
npm i @discordjs/opus
```

- The library support multiple languages. Even Vietnamese
```js
const { Client } = require('discord.js');
const { DiscordSR, resolveSpeechWithGoogleSpeechV2 } = require('discord-speech-recognition');

var client = new Client();
var discordSR = new DiscordSR(client, {
  lang: "vi-VN",
  speechRecognition: resolveSpeechWithGoogleSpeechV2,
});`
```

- It will detect if user's voice state changes
```js
client.on('speech', message=> {
    message.channel.send(message.content);
})
```

## Results:
