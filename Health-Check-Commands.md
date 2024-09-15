It's common for any system to have ways to verify it's online status, just as a way to interact with a system and see if it can respond to simple user interactions in the event that other commands are being problematic and a person can see if the entire system is having issues or just those particular bits of code.

The two health checks we implemented is [`/ping`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/health_checks.py#L55-L66) and [`/echo`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/health_checks.py#L68-L79)

You can play around with them to see how they work, very simple.