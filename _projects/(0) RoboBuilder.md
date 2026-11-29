---
name: "RoboBuilder: Agentic Robot Co-Design"
tools: [Robot Co-Design, AI Agents, Sim-to-Real, Benchmark]
image: "/assets/robobuilder/hero-bridge-l3-opus.jpg"
description: AI agents design robots in simulation, then the robots are built and improved with real-world video feedback
section: graduate-research
---

## RoboBuilder: Agentic Robot Co-Design with Real-world Video Feedback in the Loop
##### Ghadi Nehme, **<u>Dahyun Nam</u>**, Akshay Govind Srinivasan, Faez Ahmed · MIT DeCoDE Lab

[Project Page](https://ghadinehme.com/robobuilder.github.io/) · [arXiv](https://arxiv.org/abs/2611.23855) · [Dataset (Hugging Face)](https://huggingface.co/datasets/DeCoDELab/RoboBuilder) · [Code](https://github.com/ghadinehme/RoboBuilder)

###### ㅤ
**Can AI agents design robots that work in the real world?**

In RoboBuilder, AI coding agents design a robot (both its body and its motor program) from a bin of building parts, so it can cross an obstacle course in simulation. Every robot that passes in simulation is then built by hand and tested on the real course. When a real robot fails, a video of the failure goes back to the agent, which fixes the simulator or the design and tries again.

<style>
  .rb-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 10px; margin: 16px 0; }
  .rb-grid video, .rb-wide { width: 100%; border-radius: 8px; display: block; }
</style>

<div class="rb-grid">
  <video src="/assets/robobuilder/hero-bumps-l3-opus.mp4" poster="/assets/robobuilder/hero-bumps-l3-opus.jpg" autoplay muted loop playsinline></video>
  <video src="/assets/robobuilder/hero-bridge-l3-opus.mp4" poster="/assets/robobuilder/hero-bridge-l3-opus.jpg" autoplay muted loop playsinline></video>
  <video src="/assets/robobuilder/hero-rope-l2-astra.mp4" poster="/assets/robobuilder/hero-rope-l2-astra.jpg" autoplay muted loop playsinline></video>
  <video src="/assets/robobuilder/hero-seesaw-l2-sol.mp4" poster="/assets/robobuilder/hero-seesaw-l2-sol.jpg" autoplay muted loop playsinline></video>
  <video src="/assets/robobuilder/hero-gapdrop-l1-sonnet.mp4" poster="/assets/robobuilder/hero-gapdrop-l1-sonnet.jpg" autoplay muted loop playsinline></video>
  <video src="/assets/robobuilder/hero-uturn-l2-sol.mp4" poster="/assets/robobuilder/hero-uturn-l2-sol.jpg" autoplay muted loop playsinline></video>
</div>
<p style="text-align:center; font-size:.9rem; opacity:.75;">Agent-designed robots crossing their real courses, with the simulation shown as an inset.</p>

###### ㅤ
### **Benchmark**
The benchmark has ten obstacles (ramp, gap, bridge, rope, steps, bumps, seesaw, gap-drop, wall and U-turn), each at three difficulty levels. The agent picks from 132 part types, motors included, and may also write one custom part as CAD code, which is 3D-printed. To pass, the robot must reach the goal in time and stay upright for 5 seconds.

### **Real-world Video Feedback Loop**
With public part data alone, no early simulated passes worked in reality. So the agent became an experimenter: it asked for simple bench tests on the real parts (friction, stud holding force, joint friction and motor speed) and replaced its guesses with the measured values. It then tuned the simulator to match filmed runs.

<video class="rb-wide" src="/assets/robobuilder/cal2.mp4" poster="/assets/robobuilder/cal2.jpg" autoplay muted loop playsinline></video>
<p style="text-align:center; font-size:.9rem; opacity:.75;">Real run (left) next to the matched simulation (right).</p>

### **Results**
- **16,427** simulations and **12,774** robots designed by agents
- **135** robots built by hand and tested on the real course
- **66%** of simulated passes also succeed in the real world
- **72%** of level-1/2 real failures fixed after the agent watches its failure video and redesigns
- **98%** of level-1 tasks solved by agents, while search baselines solve 0%

We release the simulator, courses, designs, simulations and 461 paired real/simulated videos on [Hugging Face](https://huggingface.co/datasets/DeCoDELab/RoboBuilder).

<p style="font-size:.8rem; opacity:.6;">Videos from the <a href="https://ghadinehme.com/robobuilder.github.io/">RoboBuilder project page</a>, licensed under <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>.</p>
