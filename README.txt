BACKROOM HUNT VR
================
A multiplayer monster-hunt game for VR headsets (and normal screens) that runs in a web browser.

Files
  index.html            the whole game
  vendor/three.module.min.js   3D engine (three.js, MIT licence, see THREE-LICENSE.txt)
  vendor/peerjs.min.js         online play (PeerJS, MIT licence, see PEERJS-LICENSE.txt)

How online play works
  One player presses "Make a room" and gets a 4-letter code. Everyone else types the code and presses Join.
  Players connect straight to the host through PeerJS's free public matchmaking server, so no game server is needed.
  The host runs the rounds and the bots, so if the host leaves, the room ends.

Running it
  On this PC:  open the "backroom-hunt" preview, or run in this folder:  python -m http.server 8793
  then visit http://localhost:8793
  For a VR headset or friends, the folder has to be on an https:// web host (for example GitHub Pages),
  because headsets only allow VR on https pages.

How the monster kills (VR)
  Grab: squeeze GRIP while a claw touches someone. They dangle from your claw.
  Bite: bring the one you're holding up to your mouth.
  Slash: swipe someone fast with a free claw. Four slashes kill.
  Throw: let go of grip mid-swing. They die when they smash into a wall or the floor.
  On screen: click to grab, click again to bite, F to throw.
  Every kill turns the screen black and white with blood splattered over it (the victim's for 4s, the monster's for 1.6s),
  leaves a torn-up body in a pool of blood, and the victim comes back as a cyan ghost.

Testing shortcut
  index.html#auto=solo   jumps straight into a solo round as the monster.
