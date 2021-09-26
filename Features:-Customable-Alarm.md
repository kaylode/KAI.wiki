- A alarm clock feature for Discord. This feature sends pre-defined message to the channel at a specific time.
- Alarm is a background task that checks time every x seconds. 

- Example usage
```python

channel_ids = [ # list of all text-channel ids]

@tasks.loop(seconds=Alarm.loop_second) # task runs every x seconds
async def time_check_async(self):
   for channel_id in channel_ids:
       channel = get_channel(channel_id) # channel ID goes here
       response = alarm.time_check() # Check current time, return response
       if channel is not None and response is not None:
           await channel.send(response)
           print(chr(27) + "[2J") # Clear console logs

```