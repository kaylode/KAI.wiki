Perform Text-to-Speech from Google API. When speaking options are turned on, the bot will join the user's voice channel and reply everything with Google voice.

## Usage

- Install library
```
pip install gTTS
```

- Example use
```python
import discord
from gtts import gTTS

# Saving the converted audio in a mp3 file
speech = gTTS(text=text, lang=lang, slow=False)

# Save to cache folder
speech.save(filename)

# Convert to Discord's audio file
response = discord.PCMVolumeTransformer(discord.FFmpegPCMAudio(filename))
```
- For more details, please see the [original repo](https://github.com/pndurette/gTTS)
