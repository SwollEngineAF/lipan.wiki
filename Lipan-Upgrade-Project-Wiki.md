<html>
<body>
<!--StartFragment--><h2 data-start="248" data-end="281" class=""> Lipan Upgrade Project Wiki</h2>
<hr data-start="283" data-end="286" class="">
<h3 data-start="288" data-end="303" class="">📌 Overview</h3>
<p data-start="305" data-end="573" class="">The <strong data-start="309" data-end="326">Lipan Upgrade</strong> is a robotics enhancement project focused on enabling a manipulator arm to autonomously detect and move in front of Fresh Fruit Bunches (FFBs) using RGB-D vision and hydraulic control. The robot is designed for field use in oil palm environments.</p>
<hr data-start="575" data-end="578" class="">
<h3 data-start="580" data-end="597" class="">🎯 Objectives</h3>
<ul data-start="599" data-end="956">
<li data-start="599" data-end="662" class="">
<p data-start="601" data-end="662" class="">Enable autonomous targeting and motion of the manipulator arm</p>
</li>
<li data-start="663" data-end="716" class="">
<p data-start="665" data-end="716" class="">Use <strong data-start="669" data-end="678">OAK-D</strong> stereo RGB-D camera for FFB detection</p>
</li>
<li data-start="717" data-end="783" class="">
<p data-start="719" data-end="783" class="">Run perception and logic using <strong data-start="750" data-end="783">Raspberry Pi 4 + ROS 2 Humble</strong></p>
</li>
<li data-start="784" data-end="834" class="">
<p data-start="786" data-end="834" class="">Interface with hydraulic systems via <strong data-start="823" data-end="834">Arduino</strong></p>
</li>
<li data-start="835" data-end="886" class="">
<p data-start="837" data-end="886" class="">Support <strong data-start="845" data-end="862">teleoperation</strong> as fallback/manual mode</p>
</li>
<li data-start="887" data-end="956" class="">
<p data-start="889" data-end="956" class="">Simulate and validate in <strong data-start="914" data-end="932">Gazebo + RViz2</strong> before field deployment</p>
</li>
</ul>
<hr data-start="958" data-end="961" class="">
<h3 data-start="963" data-end="989" class="">🧱 System Architecture</h3>
<pre class="overflow-visible!" data-start="991" data-end="1159"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">mathematica</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-variable">OAK</span></span><span><span class="hljs-operator">-</span></span><span><span class="hljs-built_in">D</span></span><span> </span><span><span class="hljs-variable">Camera</span></span><span>
     ↓
</span><span><span class="hljs-variable">Raspberry</span></span><span> </span><span><span class="hljs-built_in">Pi</span></span><span> </span><span><span class="hljs-number">4</span></span><span> </span><span><span class="hljs-punctuation">(</span></span><span><span class="hljs-variable">ROS</span></span><span> </span><span><span class="hljs-number">2</span></span><span> </span><span><span class="hljs-variable">Perception</span></span><span> </span><span><span class="hljs-operator">+</span></span><span> </span><span><span class="hljs-built_in">Control</span></span><span><span class="hljs-punctuation">)</span></span><span>
     ↓ </span><span><span class="hljs-variable">Serial</span></span><span>
</span><span><span class="hljs-variable">Arduino</span></span><span> </span><span><span class="hljs-punctuation">(</span></span><span><span class="hljs-variable">PWM</span></span><span> </span><span><span class="hljs-operator">/</span></span><span> </span><span><span class="hljs-variable">digital</span></span><span> </span><span><span class="hljs-variable">signals</span></span><span><span class="hljs-punctuation">)</span></span><span>
     ↓
</span><span><span class="hljs-variable">Hydraulic</span></span><span> </span><span><span class="hljs-variable">Actuator</span></span><span> </span><span><span class="hljs-variable">System</span></span><span> </span><span><span class="hljs-punctuation">(</span></span><span><span class="hljs-built_in">Manipulator</span></span><span> </span><span><span class="hljs-variable">Arm</span></span><span><span class="hljs-punctuation">)</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1161" data-end="1164" class="">
<h3 data-start="1166" data-end="1186" class="">🧪 Tools &amp; Stack</h3>
<div class="pointer-events-none relative left-[50%] flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
Component | Details
-- | --
Main Computer | Raspberry Pi 4 (64-bit OS)
Camera | Luxonis OAK-D (RGB + depth + IMU)
MCU | Arduino Uno / Nano for PWM output
Middleware | ROS 2 Humble (on Pi and dev machine)
Simulation | Gazebo Harmonic + RViz2
Vision | OpenCV + DepthAI + depthai-ros
Control Interface | Teleop (keyboard) + auto mode

</div></div>
<hr data-start="3954" data-end="3957" class="">
<h3 data-start="3959" data-end="3971" class="">🔁 Modes</h3>
<ul data-start="3973" data-end="4203">
<li data-start="3973" data-end="4075" class="">
<p data-start="3975" data-end="3995" class=""><strong data-start="3975" data-end="3994">Autonomous Mode</strong>:</p>
<ul data-start="3998" data-end="4075">
<li data-start="3998" data-end="4018" class="">
<p data-start="4000" data-end="4018" class="">Enabled by default</p>
</li>
<li data-start="4021" data-end="4075" class="">
<p data-start="4023" data-end="4075" class="">Perception pipeline runs and sends movement commands</p>
</li>
</ul>
</li>
<li data-start="4077" data-end="4203" class="">
<p data-start="4079" data-end="4095" class=""><strong data-start="4079" data-end="4094">Teleop Mode</strong>:</p>
<ul data-start="4098" data-end="4203">
<li data-start="4098" data-end="4153" class="">
<p data-start="4100" data-end="4153" class="">Controlled via keyboard input (<code data-start="4131" data-end="4152">teleop_control_node</code>)</p>
</li>
<li data-start="4156" data-end="4203" class="">
<p data-start="4158" data-end="4203" class="">Useful for testing hydraulics or fallback use</p>
</li>
</ul>
</li>
</ul>
<p data-start="4205" data-end="4272" class="">Switching can be done via a ROS 2 parameter, config file, or topic.</p>
<hr data-start="4274" data-end="4277" class="">
<h3 data-start="4279" data-end="4311" class="">🔍 Testing and Visualization</h3>
<ul data-start="4313" data-end="4539">
<li data-start="4313" data-end="4435" class="">
<p data-start="4315" data-end="4342" class="">Use <strong data-start="4319" data-end="4328">RViz2</strong> to visualize:</p>
<ul data-start="4345" data-end="4435">
<li data-start="4345" data-end="4359" class="">
<p data-start="4347" data-end="4359" class="">Camera feeds</p>
</li>
<li data-start="4362" data-end="4371" class="">
<p data-start="4364" data-end="4371" class="">TF tree</p>
</li>
<li data-start="4374" data-end="4399" class="">
<p data-start="4376" data-end="4399" class="">Joint states and motion</p>
</li>
<li data-start="4402" data-end="4435" class="">
<p data-start="4404" data-end="4435" class="">Target markers and point clouds</p>
</li>
</ul>
</li>
<li data-start="4437" data-end="4539" class="">
<p data-start="4439" data-end="4466" class="">Use <strong data-start="4443" data-end="4453">Gazebo</strong> to simulate:</p>
<ul data-start="4469" data-end="4539">
<li data-start="4469" data-end="4502" class="">
<p data-start="4471" data-end="4502" class="">Camera and manipulator behavior</p>
</li>
<li data-start="4505" data-end="4539" class="">
<p data-start="4507" data-end="4539" class="">FFB layout and world interaction</p>
</li>
</ul>
</li>
</ul>
<hr data-start="4541" data-end="4544" class="">
<h3 data-start="4546" data-end="4572" class="">📥 Future Enhancements</h3>
<ul data-start="4574" data-end="4845">
<li data-start="4574" data-end="4611" class="">
<p data-start="4576" data-end="4611" class="">Add joystick control via <code data-start="4601" data-end="4606">joy</code> node</p>
</li>
<li data-start="4612" data-end="4670" class="">
<p data-start="4614" data-end="4670" class="">Deploy on NVIDIA Jetson for better real-time performance</p>
</li>
<li data-start="4671" data-end="4724" class="">
<p data-start="4673" data-end="4724" class="">Real fruit bunch segmentation with machine learning</p>
</li>
<li data-start="4725" data-end="4778" class="">
<p data-start="4727" data-end="4778" class="">Advanced trajectory planning and safety constraints</p>
</li>
<li data-start="4779" data-end="4845" class="">
<p data-start="4781" data-end="4845" class="">CAN or Modbus communication with industrial hydraulic controller</p>
</li>
</ul>
<hr data-start="4847" data-end="4850" class="">
<h3 data-start="4852" data-end="4873" class="">📁 Repo Structure</h3>
<pre class="overflow-visible!" data-start="4875" data-end="5155"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]"></div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>lipan_upgrade/
├── launch/
│   ├── sim_launch.py
│   └── real_launch.py
├── scripts/
│   ├── ffb_detector_node.py
│   ├── pose_to_serial_node.py
│   └── teleop_control_node.py
├── urdf/
│   └── lipan_robot.urdf.xacro
├── worlds/
│   └── palm_test_world.world
└── README.md</span></span></code></div></div></pre><!--EndFragment-->
</body>
</html>