# jarvis early design v0.0 WIP
In this repo you will be seeing my progress concerning the development of my local ai agent JARVIS.
This summer I am planning to develop project “Iron Arm”, project in which the final product would be Iron Man’s arm (ending right before the elbow starts to avoid mobility complications), and with the functionality of that, given an order (in early prototypes we would try to make it via commands through the terminal making it evolve to voice commands via JARVIS according to my analysis) it would deploy a laser pointer (I still have to analyse and choose between a laser pointer that turns on once deployed or a laser pointer that stays on all the time, I think due to efficiency the 1st option is the best).

Now we all know that to get to the point of developing our hardware we have to go through some phases first, I count these:
JARVIS development, now I know it can seem like it isn’t that necessary but as of right now I have NO clue about hardware and I think it is easier and more productive to complete this task first, developing a local ai agent that does these things (with Natural Language but clear commands in early prototypes): Scheduling (calendar events), Device control (browser, file navigation and exec) and finally THE IRON ARM…
We will be using Python, even tho I already used it in a project I need to brush up on it (could take a course) and learn the next elements:
Lists, dictionaries, OOP, classes, inheritance, polymorphism and try/except as new concepts.
Libraries: 
OS:
os & shutil
subprocess
webbrowser
voice UI:
voice: pyttsx3
voice recognition: SpeechRecognition + pyaudio(mic)
Natural Language: Ollama (local), sending info to Ollama to get a response for JARVIS to catch. (I still don’t know how I will make it work tbh).

DAY 1 (15/06/2026)
Now we know that as anything we can’t just spam the final product so we are going to respect the Software development phases.

Planification. I plan for this project to be local, with the objective of it being useful via voice commands, scheduling manipulating exec… And I have till 02/27.
For further details read the previous paragraphs.

Requirements analysis. This local ai agent is going to have these functionalities for the final product: via Natural Language: Scheduling (calendar events), Device control (browser, file navigation and exec) and finally THE IRON ARM…
Also we will need to study efficiency to avoid great latency.
2 parts:
JARVIS (assistant)
Scheduling, maybe mails(?
Exec voice orders (in early models it will be via chat)
Maybe research (new)
Iron Arm
deployable laser pointer (connected to the arm in a way that only and only if the arm deploys it it will turn on)
Design.
Research and learning phases:
Python (brushing up on it), Python OOP
Data exchange JSON & HTTP (for Ollama)
Python subprocess module for OS commands execution via scripts
Programming languages & DataBase
Python (dictionaries, exception management try/except and json module)
DataBase SQLite

Class Diagram

Development. (commits)

Testing. …


Deployment. …


Maintenance. …
