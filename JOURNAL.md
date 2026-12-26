# Journal

## Week One ~8 hours
spent most of this past week back from break recovering and researching my part list. 
lots of notion planning and learning about the importance of certain features on each part of the build.

my plan for this first week was to create a vision and then buy parts that wouldnt end up becoming the bottlenecks in the end
as of now, heres my vision: 3 inch ducted drone that can be armed by a button on the drone and then thrown, reorient on its own and then do whatever the program says to do; this could either be following a person which will be my first goal or just flying to a nearby object. later down the line i want to expiriment with audio input following the button press such as "ill throw you towards thing XYZ, follow it".

# goal breakdown
i will use my knowledge from being in A&M's vertical design team to take everything step by step

1) build and tune the PID loop with all the sensors attached. Challenge here would be to make everything be balanced well and reduce EMI2
2) Use ardupilot's pre-made throw mode and test it. If it is too sloppy, figure a way to tune it so that it stabilizes ASAP
3) bench test camera and arduino uno q to do some YOLO based recognition
4) start implementing basic camera follow features/basic autonomy such as go toward the object in front of it
5) person following??


## December 17th - 3 hours
  all parts ordered as of yesterday. Today I set up this github which took about an hour and a half. I will need to build a custom board to act as a media interface between the arduino uno q and the MIPI-CSI camera ribbon cable I have. the premade one is relatively cheap at 20$ on the arduino website but weighs a whopping 48 grams. That is why I am going to build my own to fit onto my build as good as possible while keeping weight to an absolute minimum. this is my first experience doing this. update: got home late; didn't complete
## December 19th - 6 hours
  same goal here today, try to learn how to use KiCad so that I can start the build. step one in my pcb design journey is knowing how the already existing arduino media carrier board transmits data and after talking with chatgpt for a bit...this project as the first intro to pcb is looking a little ambitious, but itll get done. I'm using chatgpt to help me conceptualize the full scope of this media carrier board and give me the necessary steps needed to actually undertake it, rather than just going in blind and wasting time. Now that im nearing the end of the day heres a recap of the stretch from 6pm-12am: lots of youtube and discussion with AI about concepts like differential pairing and the I2C protocol. I was doing that to better understand the main goal of tonight which was to decipher the arduino carrier board schematics. I now better understand how im going to connect everything and what certain things do. The goal for the next coming days pre-pcb build is to make a basic pcb on KiCad and then reverse engineer as much of the original arduino carrier board as i can to understsand at a more fundamental level what each piece is doing.
## December 22th - 5 hours
  little "break" was taken to do some REU applications but im back and the main things done today were building the frame, a lot of final build sizing and conceptualizing in a real world context now that i have most of the components in front of me and i can put them into context on the actual frame. I made a couple changes based on the time frame I have. I will be buying a rasberry pi zero 2 for about $15 dollars because by the time i actually am ready to construct and troubleshoot the media carrier, the parts would end up taking up to 2-3 weeks to arrive. by then I would be done with my break and into the time sucking pit of college classes. I will end up getting the arduino working and build the pcb, but for now, ill just get the best learning experience out of milking all 500mb of ram that are on that pi zero 2 W. 
## December 23-25 - ~12 hours
  After getting the raspberry pi, I configured its OS and got it on. I learned how to talk to the raspberry pi over wifi through my terminal. One of the most pertinent tasks was checking the camera and unfortunately thats when I came across the first issue with this build: the camera I already had was not talking back to my pi. I cleaned up the ribbon cable and tried again but still no connection. I then got out the nvidia jetson nano that I had and tried testing the connection on there but unfortunately I had to provide that with an OS and combined with me not having a proper 5V dc barrel connector. I know engineering projects are never a perfect straight line but so far im amazed with how many little things are causing this project to go on longer than it is. I also spent a lot of time over the coming days using AI to help really ingrain in me how to do the whole raspberry pi set up as well as educating me on different image processing models like the YOLO nano models and certain tensor flow programs that exist. Im still not fully decided on a model for the basic people tracking that the raspberry pi version of this drone will do but I will get there soon. I really hope things start going smoother so I can focus on the bigger picture tasks. Learning is good though.
## December 26th - X hours
  
  
  
