Communication between server and implants is managed via the communication channels. In order to communicate successfully with your implants you will need to define the desired channel in the implant template, and then set up a listen which matches the profile.

## Implant template configuration
FudgeC2 currently supports two communication profiles, HTTP and HTTPS. The FudgeC2 implant allows numerous communication channels to be embedded into a single implant.

Implants with more than one communication channel will randomly select which channel to use each time it beacons home. Defenders will have to identify both channels in order to monitor communication - if they only monitor or block a single channel Fudge will continue to communicate with the server.

When setting up the implant template you must select the communication channel, port to communicate on, and the callback URL (or IP).

### Catching implant beacons
Once you have created an implant template you will need to set up matching Listeners. Listener configuration can be accessed from the top bar, and requires admin access to alter.

You can set up as many listener as you want, each listener must be given a port number and listener type. If the autorun checkbox is ticked the implant will start automatically if Fudge is rebooted. 

Take care when configuring implants and listeners to not create a listener conflict, if you have 2 implants calling back to the same port, one of HTTP, and the other HTTPS, you will only be able to catch communication from one implant.
