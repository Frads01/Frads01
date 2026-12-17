# Featured Projects

A selection of projects I built during my studies at PoliTO, both independently and in teams. Select a title to expand it.

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="imgs/titles/cognitive-state-analysis-in-xr-via-bcis-master-s-thesis-dark.svg"><img src="imgs/titles/cognitive-state-analysis-in-xr-via-bcis-master-s-thesis-light.svg" alt="Cognitive State Analysis in XR via BCIs — Master&#x27;s Thesis" align="absmiddle"></picture>&nbsp; <a href="https://webthesis.biblio.polito.it/43576/"><img src="https://img.shields.io/badge/-4285F4?logo=Google+Docs&logoColor=white" alt="Polito Thesis Page"></a></summary>
<br>

<p>
  <img src="https://img.shields.io/badge/Unity-000000?logo=unity&logoColor=white" alt="Unity">
  <img src="https://img.shields.io/badge/C%23-239120?logo=dotnet&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
</p>

For my Master's thesis, I designed and developed a system to study users' cognitive states in Extended Reality (XR) using commercial EEG-based Brain-Computer Interface (BCI) devices.

After reviewing EEG/BCI technologies and relevant neurophysiological markers, I built an immersive application that brings together two complementary BCI paradigms. The EEG recordings support cognitive-state analysis and help explore future applications in adaptive interfaces, training, and human-computer interaction.

- **Active BCI (NextMind):** Lets users interact directly with the XR experience.
- **Passive BCI (Emotiv MN8):** Records EEG signals during interaction without changing the experience, for offline analysis.

<p align="center">
  <img src="imgs/emopro.png" alt="Thesis Setup" width="100%" style="border-radius: 8px;" />
</p>
</details>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="imgs/titles/geometric-and-neural-facial-verification-dark.svg"><img src="imgs/titles/geometric-and-neural-facial-verification-light.svg" alt="Geometric and Neural Facial Verification" align="absmiddle"></picture>&nbsp; <a href="https://github.com/SalvatoreGiugliano98/FaceVerification"><img src="https://img.shields.io/badge/-181717?logo=github&logoColor=white" alt="GitHub"></a></summary>
<br>

<p>
  <img src="https://img.shields.io/badge/Unity-000000?logo=unity&logoColor=white" alt="Unity">
  <img src="https://img.shields.io/badge/C%23-239120?logo=dotnet&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/AR_Foundation-000000?logo=apple&logoColor=white" alt="AR Foundation">
</p>

We built an iOS app with Unity, C#, and AR Foundation to compare two facial verification approaches: **3D geometry** and **2D neural recognition**.

- **3D approach:** Uses ARKit TrueDepth point clouds to measure normalized Euclidean distances across 17 facial landmarks selected from 1,220 tracked points.
- **2D approach:** Runs ArcFace (ResNet-100) with Unity Barracuda and compares 512-dimensional RGB-image embeddings using cosine similarity.

The app includes real-time face detection, a 3D facial viewer, side-by-side testing, measurement logs, and CSV export. Across 100+ tests, the 3D method reached **97.12% accuracy** and **100% recall**, while ArcFace reached **100% precision**.

<p align="center">
  <img src="imgs/sg3d.bmp" alt="Facial Verification Preview" width="100%" style="border-radius: 8px;" />
</p>

</details>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="imgs/titles/driveacademyvr-a-vr-driving-school-simulator-dark.svg"><img src="imgs/titles/driveacademyvr-a-vr-driving-school-simulator-light.svg" alt="DriveAcademyVR: A VR Driving School Simulator" align="absmiddle"></picture>&nbsp; <a href="https://github.com/SalvatoreGiugliano98/DriveAcademyVR"><img src="https://img.shields.io/badge/-181717?logo=github&logoColor=white" alt="GitHub"></a> <a href="https://frads01.itch.io/drive-academy"><img src="https://img.shields.io/badge/-FA5C5C?logo=itch.io&logoColor=white" alt="itch.io"></a></summary>
<br>

<p>
  <img src="https://img.shields.io/badge/Unity-000000?logo=unity&logoColor=white" alt="Unity">
  <img src="https://img.shields.io/badge/C%23-239120?logo=dotnet&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/Meta_Quest_3-0081FB?logo=meta&logoColor=white" alt="Meta Quest 3">
</p>

We developed **Drive Academy VR**, a driving-school simulator for **Meta Quest 3**. It gives learners a safe, immersive space to practice driving and traffic rules, with real-time voice guidance from a virtual instructor.

We paired realistic vehicle physics with an interactive cockpit where users operate the steering wheel, gear shift, indicators, handbrake, and seatbelt. An interface built into the dashboard supports the driver. In a city with traffic and pedestrians, the app tracks performance and gives visual, audio, and haptic feedback. An introductory tutorial helps new drivers get started.

<p align="center">
  <img src="imgs/driveacademy_examp.png" alt="DriveAcademyVR Preview 1" width="49%" style="border-radius: 6px;" />
  <img src="imgs/driveacademy_examp3.png" alt="DriveAcademyVR Preview 2" width="49%" style="border-radius: 6px;" />
</p>

</details>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="imgs/titles/song-noise-reduction-without-clean-training-data-dark.svg"><img src="imgs/titles/song-noise-reduction-without-clean-training-data-light.svg" alt="Song Noise Reduction Without Clean Training Data" align="absmiddle"></picture>&nbsp; <a href="https://github.com/Frads01/mlvm-noise-remover"><img src="https://img.shields.io/badge/-181717?logo=github&logoColor=white" alt="GitHub"></a></summary>
<br>

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch">
</p>

We built a deep-learning pipeline for denoising music without clean training targets, using a 20-layer Deep Complex U-Net (**DCUNet-20**).

Following the **Noise2Noise** approach, we trained the network on pairs of noisy signals created by mixing MUSDB18 tracks with environmental and Gaussian sounds from UrbanSound8K. Processing complex-valued Short-Time Fourier Transform (STFT) spectrograms preserves both magnitude and phase.

- **Technical highlights:** Complex convolutions and batch normalization, Rayleigh-based complex weight initialization, and optimization with Weighted Signal-to-Distortion Ratio (WSDR) loss.
- **Result:** An average Signal-to-Noise Ratio (SNR) improvement of **+7.54 dB**, outperforming speech-oriented baseline models on musical signals.

<p align="center">
  <img src="imgs/dcunet20.png" alt="Noise Reduction Spectrogram" width="100%" style="border-radius: 8px;" />
</p>

</details>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="imgs/titles/canoe-slalom-video-analytics-dark.svg"><img src="imgs/titles/canoe-slalom-video-analytics-light.svg" alt="Canoe Slalom Video Analytics" align="absmiddle"></picture>&nbsp; <a href="https://github.com/Frads01/ipcv-canoa"><img src="https://img.shields.io/badge/-181717?logo=github&logoColor=white" alt="GitHub"></a></summary>
<br>

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white" alt="OpenCV">
</p>

For the Image Processing and Computer Vision course at Politecnico di Torino, we built a Python and OpenCV system to analyze canoe slalom footage. It tracks the canoe and detects gates even in challenging footage, such as scenes with water reflections and camera movement.

- **What it does:** Detects and segments gates, tracks the athlete and boat, and automatically evaluates gate touches and misses.
- **Techniques:** Morphological operations, contour detection, and optical flow, with attention to efficient frame processing.

<p align="center">
  <img src="imgs/CanoaSlalom.png" alt="Canoe Slalom Preview" width="100%" style="border-radius: 8px;" />
</p>

</details>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="imgs/titles/3d-computer-animation-with-blender-dark.svg"><img src="imgs/titles/3d-computer-animation-with-blender-light.svg" alt="3D Computer Animation with Blender" align="absmiddle"></picture>&nbsp; <a href="https://youtu.be/uH2S92eg6BA"><img src="https://img.shields.io/badge/-FF0000?logo=youtube&logoColor=white" alt="YouTube"></a></summary>
<br>

<p>
  <img src="https://img.shields.io/badge/Blender-E87D0D?logo=blender&logoColor=white" alt="Blender">
</p>

We created a 3D character animation in Blender, inspired by the crane-worker sequence in the [McVitie's "Sweeter Together" TV advert](https://www.youtube.com/watch?v=mSGbiOETgxA).

We adapted the choreography into a stylized, rhythmic performance set on an industrial crane. The animation features a custom skeletal rig with inverse kinematics (IK) for precise footwork, expressive weight shifts and secondary motion, reactive props, and warm sunset lighting.

<p align="center">
  <img src="imgs/clip1.gif" alt="Clip 1" width="32%" style="border-radius: 8px;" />
  <img src="imgs/clip2.gif" alt="Clip 2" width="32%" style="border-radius: 8px;" />
  <img src="imgs/clip3.gif" alt="Clip 3" width="32%" style="border-radius: 8px;" />
</p>

</details>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="imgs/titles/my-museum-adventure-a-gamified-museum-guide-dark.svg"><img src="imgs/titles/my-museum-adventure-a-gamified-museum-guide-light.svg" alt="My Museum Adventure: A Gamified Museum Guide" align="absmiddle"></picture>&nbsp; <a href="https://github.com/SalvatoreGiugliano98/my-museum-adventure-main"><img src="https://img.shields.io/badge/-181717?logo=github&logoColor=white" alt="GitHub"></a></summary>
<br>

<p>
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin">
  <img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=android&logoColor=white" alt="Jetpack Compose">
</p>

For the Human-Computer Interaction course at Politecnico di Torino, we created **My Museum Adventure**, an Android app that turns museum visits into interactive, themed quests.

Visitors choose an Adventure, Fantasy, or Sci-Fi storyline, then solve riddles to discover artworks and earn medals.

- **Features:** Camera-based artwork recognition, collaborative interactive maps, detailed artwork descriptions, and multilingual audio guides.
- **Tech stack:** Kotlin, Jetpack Compose, Room, CameraX, OkHttp, and Jetpack Navigation.

<p align="center">
  <img src="imgs/MyMuseumAdventure.png" alt="My Museum Adventure Preview" width="100%" style="border-radius: 8px;" />
</p>

</details>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="imgs/titles/3d-modeling-and-interactive-graphics-application-dark.svg"><img src="imgs/titles/3d-modeling-and-interactive-graphics-application-light.svg" alt="3D Modeling and Interactive Graphics Application" align="absmiddle"></picture>&nbsp; <a href="https://github.com/SalvatoreGiugliano98/Computer-Graphics"><img src="https://img.shields.io/badge/-181717?logo=github&logoColor=white" alt="GitHub"></a> <a href="https://www.youtube.com/watch?v=jf31dyR1mW0"><img src="https://img.shields.io/badge/-FF0000?logo=youtube&logoColor=white" alt="YouTube"></a></summary>
<br>

<p>
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/OpenGL-5586A4?logo=opengl&logoColor=white" alt="OpenGL">
  <img src="https://img.shields.io/badge/Blender-E87D0D?logo=blender&logoColor=white" alt="Blender">
</p>

For the Computer Graphics course, we explored 3D rendering, modeling, and interactive visual computing through two complementary works.

The project pairs a real-time OpenGL game with a detailed Blender scene featuring physics-based simulation.

- **Features:** Geometric transformations, scene-graph management, Phong/Blinn–Phong lighting, texture mapping, and custom shaders.

<p align="center">
  <img src="imgs/ScenaCompleta.png" alt="3D Graphics Scene Preview" width="49%" style="border-radius: 8px;" />
  <img src="imgs/compGraphicsGame.bmp" alt="Game Scene Preview" width="49%" style="border-radius: 8px;" />
</p>

</details>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="imgs/titles/tasklass-a-web-platform-for-school-assignments-dark.svg"><img src="imgs/titles/tasklass-a-web-platform-for-school-assignments-light.svg" alt="TaskLass: A Web Platform for School Assignments" align="absmiddle"></picture>&nbsp; <a href="https://github.com/Frads01/progetto-webapp1"><img src="https://img.shields.io/badge/-181717?logo=github&logoColor=white" alt="GitHub"></a></summary>
<br>

<p>
  <img src="https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Express-000000?logo=express&logoColor=white" alt="Express">
</p>

For Web Applications 1, I built **TaskLass**, a full-stack platform for creating, submitting, and grading assignments online.

- **For teachers and students:** Teachers create assignments for groups and grade submissions; students complete work and track their server-calculated GPA.
- **Architecture:** A React and React Router frontend backed by a Node.js/Express service with authenticated REST APIs and session management.
- **Data management:** A relational schema with many-to-many relationships, plus API and concurrency handling.

<p align="center">
  <img src="imgs/screenshot-1751640190460.png" alt="TaskLass Web App Preview" width="100%" style="border-radius: 8px;" />
</p>

</details>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="imgs/titles/low-latency-multi-platform-screen-casting-dark.svg"><img src="imgs/titles/low-latency-multi-platform-screen-casting-light.svg" alt="Low-Latency Multi-Platform Screen-Casting" align="absmiddle"></picture>&nbsp; <a href="https://github.com/Frads01/pds-screencast"><img src="https://img.shields.io/badge/-181717?logo=github&logoColor=white" alt="GitHub"></a></summary>
<br>

<p>
  <img src="https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/FFmpeg-007808?logo=ffmpeg&logoColor=white" alt="FFmpeg">
</p>

For the System Programming course at Politecnico di Torino, I built a cross-platform Rust app for low-latency screen sharing over IPv4 multicast on Windows, macOS, and Linux. Its desktop interface is built with `egui`.

- **Sender:** Users choose an IP address, port, and monitor. Keyboard shortcuts let them pause or stop sharing, blank the screen, draw annotations, or share a selected region. The app also handles monitor disconnections.
- **Receiver:** Users can join a multicast session, leave when finished, or record the stream with FFmpeg.

</details>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="imgs/titles/embedded-quoridor-on-arm-cortex-m3-dark.svg"><img src="imgs/titles/embedded-quoridor-on-arm-cortex-m3-light.svg" alt="Embedded Quoridor on ARM Cortex-M3" align="absmiddle"></picture>&nbsp; <a href="https://github.com/Frads01/ase-quoridor"><img src="https://img.shields.io/badge/-181717?logo=github&logoColor=white" alt="GitHub"></a></summary>
<br>

<p>
  <img src="https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=white" alt="C">
  <img src="https://img.shields.io/badge/Assembly-654FF0" alt="Assembly">
  <img src="https://img.shields.io/badge/ARM_Cortex--M3-00979D?logo=arm&logoColor=white" alt="ARM Cortex-M3">
</p>

For the Computer Systems Architecture course at Politecnico di Torino, I implemented the board game Quoridor from scratch on an ARM Cortex-M3 using Keil µVision, C, and Assembly.

- **Game logic:** The game uses a 13×13 board. A recursive depth-first search (DFS) ensures that every wall placement leaves each player a valid path.
- **Hardware:** A GLCD with a touch panel handles visuals, a joystick and buttons handle input, and hardware timers drive the 20-second turn clock and on-screen messages.
- **Game modes:** Play against an NPC that uses Dijkstra's algorithm, or connect two boards for head-to-head play over CAN bus with a handshake protocol.

</details>
