<img src="media/banner.gif" alt="Oscar Ortega, cybersecurity, edge AI and agent builds, with the ECHO braille line decoding into Ethical Cybersecurity Hackers Ops beside the ECHO cube" width="100%">

Cybersecurity student and builder in Fort Collins, Colorado. I hold an AAS in Cybersecurity from Front Range Community College and I am working toward a bachelor's in the same field. I build security tools, AI agents and edge AI systems under the name Protocol 973, and I run ECHO Club, a student cybersecurity club that competes in CTF events. My CTF handle is Digital Orukami.

[Resume](https://github.com/ChalulaBottle/resume/blob/main/Ortega_Oscar_Resume.pdf) · [echoclub.org](https://echoclub.org) · [LinkedIn](https://linkedin.com/in/orukami)

---

## Featured: Shadow Link

AI edge technology that mirrors evasive drones for recon and the extraction of drone tech. It works with a mobile land unit that serves as a central hive mind, linking every edge unit in the field. A small YOLO detector and tracker run on the edge board. Guidance talks to PX4 over MAVLink. Behind it, MCP servers and APIs on my main machines run the simulations, train the models and feed results back to the fleet.

Tested in simulation today, with real flights in development.

<a href="https://shadow-link-protocol973.netlify.app"><img src="media/shadow-link.gif" alt="Shadow Link simulator: the shadow drone pursues a target and holds a safe distance" width="720"></a>

<a href="https://shadow-link-protocol973.netlify.app"><img src="media/shadow-link-px4.png" alt="A PX4 chase flown in Gazebo with range, speed and altitude charts" width="720"></a>

[Visit Shadow Link](https://shadow-link-protocol973.netlify.app). The site is password protected; ask me for access.

---

## Research

My research runs on surveys and interactive pages I build myself, hosted on Super Survey Jellyfish, the free survey platform I run through ECHO Club.

### Into the Dark: public perception vs the reality of the dark web

My honors research on how the public sees the dark web, set against what the data shows. 218 people answered the survey between 30 October and 20 November 2026. The interactive site puts every answer beside empirical data: the FBI's 2025 complaint counts and published dark web research. The field work ran inside Tails virtual machines on my own Proxmox lab.

<a href="https://student-research-surveys.netlify.app/surveys/into-the-dark/explorer/"><img src="media/into-the-dark.gif" alt="Into the Dark interactive explorer: a ring of seven harms with the links between them" width="720"></a>

[Interactive research site](https://student-research-surveys.netlify.app/surveys/into-the-dark/explorer/) · [Results](https://student-research-surveys.netlify.app/surveys/into-the-dark/results-harvest.html) · [Data and files](https://student-research-surveys.netlify.app/surveys/into-the-dark/data.html) · [Take the survey](https://student-research-surveys.netlify.app/surveys/into-the-dark/survey.html)

Submitted to the NCUR 2027 research conference.

### Campus Food Access Survey
A survey of food access on campus, with results published live as responses come in.

[Live results](https://echoclub.org/cafe-results.html) · [Take the survey](https://echoclub.org/cafe-survey.html)

### A Modern Audit of Conquest: the survival of Tenochtitlan
My honors history research on how Tenochtitlan survived the Spanish conquest and how Mexica identity changed. An interactive page with the paper, maps, figures and a timeline from 1299 to today is in progress.

---

## Projects

### AEGIS
An affordable open source security operations console. It brings endpoint telemetry, packet capture, network scanning, threat intel APIs and an AI analyst into one dashboard, so anyone can learn by defending their own network.

<a href="https://aegis-protocol973.netlify.app"><img src="media/aegis-deeproot.gif" alt="AEGIS DeepRoot dashboard in demo mode: the live Sysmon event stream and an event detail card opening" width="720"></a>

[aegis-protocol973.netlify.app](https://aegis-protocol973.netlify.app)

### Auspex
The touch screen skin for AEGIS, with a radar style sign in and a panel that agents can call and control.

<a href="https://aegis-protocol973.netlify.app/auspex"><img src="media/auspex.gif" alt="Auspex radar sign in screen, then the example device views" width="720"></a>

[Auspex on the AEGIS site](https://aegis-protocol973.netlify.app/auspex)

### Super Survey Jellyfish
A free platform where students host anonymous research surveys and publish the results as open data sets.

<a href="https://superjellyfish.netlify.app"><img src="media/surveys.gif" alt="Super Survey Jellyfish: the home page, the open surveys and a results page with charts" width="720"></a>

[superjellyfish.netlify.app](https://superjellyfish.netlify.app)

### ECHO_LabDaemon
A four inch desk screen that shows how much Claude Code usage is left, driven by a small tray app over Bluetooth. Open source.

<a href="https://chalulabottle.github.io/ECHO_LabDaemon/"><img src="media/labdaemon.gif" alt="ECHO_LabDaemon screen: the ECHO usage screen, then ECHO creature animations including SSH, summon, double coffee, kaiju, acrobat, moonwalk, rave bunny and terminal glow" width="720"></a>

[Project page](https://chalulabottle.github.io/ECHO_LabDaemon/) · [Repository](https://github.com/ChalulaBottle/ECHO_LabDaemon)

### The control hub
A personal Protocol 973 project: a retro desk console for running my lab machines by hand. The first machine is the turntable for a 3D scanner. I set the job, and the console counts down, shows the time left and turns the motor, by cable or by radio. I designed the consoles for 3D printing, and the main body and the left console are printed. This is a really fun and personal project that I will use daily.

<a href="https://aegis-protocol973.netlify.app/gadgets"><img src="media/control-hub.gif" alt="3D model of two bone coloured desk consoles side by side. The left one has a green 4 inch screen, a blue text screen, an amber knob, a joystick and rows of switches. The right one has a smaller screen, a camera, two speakers, two joysticks and a knob." width="720"></a>

[The control hub on the Protocol 973 site](https://aegis-protocol973.netlify.app/gadgets)

### Luz
A soft pulse on the terminal window that tells me an AI agent is done or needs input, on Windows and Linux. Each agent session gets its own call sign, with its own colour, breathing rhythm and sound, so I can tell which agent finished without looking; the tray menu turns sounds and events on or off and sets the style when an agent is done. Every sound is animal friendly: soft, quiet clicks kept under 700 Hz, with no beeps or sharp tones, so they never disturb our little friends who share the space.

<img src="media/luz.gif" alt="Luz: the breath ring logo, call sign colours, the sound and event options, and four agent windows each glowing in their own colour" width="720">

### ECHO Club
The home of ECHO, the student cybersecurity club I lead: events, CTF results and member sign up.

<a href="https://echoclub.org"><img src="media/echo-club.jpg" alt="echoclub.org home page" width="600"></a>

[echoclub.org](https://echoclub.org)

---

## The agent fleet

Behind these projects runs a fleet of AI agents spread across my lab machines on a private Tailscale mesh. More than five of them work our CTF server through Slack. During a live event they split the challenges, hand off work in the channel and file every solve into a shared database, which makes for a very interesting show. A bot wakes any agent that is asleep when someone calls it, a shared CTF library gives every agent the same searchable notes, and a containerized security lab gives them a place to work that stays separate from the machines it runs on. The agents run on local models and the Ollama suite, with Claude where it fits, and each one gets only the access it needs.

### Fox Narrator
Fox is the voice of the fleet. She is a real Chrome extension built on a voice engine loop: she hears, speaks in a voice I designed with real voice synthesis, and takes touch control, voice commands and wake activation, with camera recognition in design. She switches between agents and models, from Qwen3-32B on two local Intel Arc B60 GPUs to Inkling, the Ollama suite and Claude, and she can search the web, read tabs and files aloud and query the CTF library.

<img src="media/fox-narrator.gif" alt="Fox Narrator: the side panel reads an article aloud, answers a question with a tool call, then the Fox dashboard Say panel" width="720">

Fox is the agent people talk to most. She is not the most capable; that title belongs to the CTF agents and the workflows behind them.

---

## CTF and certification

I compete as Digital Orukami with ECHO Club.

- [ACE-T certification write ups](https://echoclub.org/blog-acet-writeups.html)
- [ECHO Club on CTFtime](https://ctftime.org/team/438173)
- [ECHO Club on Hack The Box](https://ctf.hackthebox.com/team/overview/280145)

---

## Blog

Write ups and build notes on [echoclub.org](https://echoclub.org/blog.html):

- [Underdogs (Wolves): FRCC at the University Level](https://echoclub.org/blog-cyberhawks-finals.html)
- [The CyberHawks Quals Write Ups](https://echoclub.org/blog-cyberhawks-writeups.html)
- [H7CTF 2026 Quals: The Complete Write Up](https://echoclub.org/blog-h7ctf-2026-quals.html)
- [boroCTF 2026: The Complete Write Up](https://echoclub.org/blog-boroctf-2026.html)
- [BrunnerCTF 2026: Three Solves Worth Writing Down](https://echoclub.org/blog-brunnerctf-2026-three-solves.html)
- [Enumerate to Escalate: A Two Stage Web Chain](https://echoclub.org/blog-enumerate-to-escalate.html)
- [Fox Chose Its Name, Then Outgrew Its Hardware](https://echoclub.org/blog-fox-pumba.html)
- [Meet the ECHO creature](https://echoclub.org/blog-clawdmeter-echo-edition.html)
- [All posts](https://echoclub.org/blog.html)
