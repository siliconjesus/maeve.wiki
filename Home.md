## What is Maeve?

Maeve, is named after one of the main characters in the Series, Westworld.  My idea, was to make an automation system that was constantly (like Maeve) trying to make itself smarter.  Unfortunately, I'm neither Robert Ford or Arnold Weber.

### Why would you make another home automation program?

Its a very fair question.  Up until this point, my coding has been limited to mostly bash, which I abused in horrible, unspeakable ways.  I have admired python from afar, doing very small jobs in it, but since its syntax was so very different than what I was used to (I learned to code in C/C++) I never really got into it.  This is an opportunity for me to go into zones that I'm not comfortable in.

I don't want to replace Alexa, Google Home or any of the other commercial products out there, and as such, I'm not really looking to them as my initial needs.  Right now, I have one smart light, a handful of Raspberry Pi systems, a whole bunch of servers and a single LIFX smart lightbulb.

I've done a bunch of comparisons of different voice modules, for now I'm primarily focused on using Google for voice recognition and AWS Polly for text-to-speech.  I'm using Weather Underground for pulling weather.  Ideally, I'd have an API for different providers and the configuration script will setup the connectivity so you can use whoever you want.

### AI?

The long term plan is to make a meta-interface in intents.  I'm still a LONG way from that, but I played around on api.ai before deciding to do this all in python.  I guess I'm a sadist.  For right now, I'm happy to have some collaborators and get good ideas.

### Design Goals