---
layout: post
title: "The-LLM-Server"
date: 2026-05-22 10:00:00 -0600
categories: server
permalink: /posts/The-LLM-Server/
---

<span class="prompt">user@chris-pardue:~$ echo "the server..."

I work at a megacorp. You know them. They...make your switches.  
Kind of an anti-climax, I know.  

They gave us AI at work and I am adopting it at blazingly fast speed.  
I've been using it to vibe-code some gluey solutions to normal, everyday problems.  
Such as logging into a portal to upload notes.  
I simply cannot be bothered.  

Now I have a vibe-coding itch that needs scratching.  
So I built a home LLM server.  

Build List. 
```bash  
CPU:
  Used AMD ThreadRipper 1920x
  From Newegg
  Cost $130
Motherboard:
  Used Asus Rog Zenith Extreme Str4
  From Newegg
  Cost $240
RAM:
  Used Corsair 32gb + 16gb DDR4
  From Old PC
  Cost $0
GPU: (x4):
  New RTX 5060 Ti 16GB (64GB VRAM Total)
  From Newegg
  Cost $400 ea. ($2k total)
```
Other...
```bash
PSU: (x2)
  Roswell 1000W ATX
  EVGA 550W SF
Case:
  "DIY Computer Case PC Frame Stackable Rack Open Air Case"
CPU Cooler:
  Noctua U12S
```
So that's right, you head me,  
```bash
GPU: (x4):
  New RTX 5060 Ti 16GB (64GB VRAM Total)
```
I've got 64GB of VRAM.  
And with the power of power limiting, I am sipping a cool 1100W max out of my wall outlet.  

However, there are some downsides to this setup.  
Downside #1: I'm on Gen3 PCIE lanes.  
This is slower, like WAY slower, than the Gen5 my GPUs are capable of.  
Downside #2: I'm on 8x PCIE.  
This is also a bottleneck, if I want to vLLM it up.  
Downside #3: 64GB VRAM sounded like a lot until I started running models and calculating for Context and things like concurrent calls.  
64GB VRAM AIN'T S***.  

I'm going through a whole "which model, and how, and why" revolution over here.  
I might share my findings sequentially, or I might just share the final outcome.  
I'm not getting paid for this, and no one is reading it, so I suppose it doesn't really matter which I choose.  

<span class="prompt">user@chris-pardue:~$ _</span>
