---
permalink: /
title: ""
excerpt: "PhD candidate in Robotics at Georgia Tech working on visual SLAM and 3D reconstruction for robots and autonomous vehicles."
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<span class='anchor' id='about-me'></span>

<div class="intro" markdown="1">

I am a robotics researcher and engineer working on **visual SLAM and 3D reconstruction**. I spent over six years in industry, where I led a mapping and localization team building production C++ software for autonomous driving. I am now a PhD candidate in Robotics at Georgia Tech.

I work on localization that robots can rely on to finish their tasks, and I test it on real robots. My SLAM work targets the online pose that the robot acts on, estimated for every camera frame. I also reconstruct real environments in 3D to support real2sim2real and world models for robots.

</div>

<p class="availability"><strong>Seeking Summer 2027 internships and full-time positions</strong> in 3D perception, real2sim2real, and SLAM. Graduating December 2027. <a href="mailto:{{ site.author.email }}">Get in touch</a></p>

# Selected Work

<div class="work-list">

<div class="work-item">
<div class="work-media"><video src="images/work/wareverse.mp4" poster="images/work/wareverse.jpg" autoplay loop muted playsinline preload="metadata" aria-label="Aerial view of a reconstructed warehouse, switching between 3D Gaussian Splatting and the metric mesh"></video></div>
<div class="work-text">
<h3>WareVerse</h3>
<p class="work-meta">2026 · Under review</p>
<p>Digital twins of real warehouses for humanoid robots. LiDAR-anchored bundle adjustment and 3D Gaussian Splatting turn LiDAR and camera data into photorealistic, metric scenes for real2sim2real and world model training.</p>
<p><strong>Contribution:</strong> scene-level reconstruction and data collection.</p>
<p class="work-links"><a href="https://lunarlab-gatech.github.io/WareVerse/">Project page</a></p>
</div>
</div>

<div class="work-item">
<div class="work-media work-media--full"><video src="images/work/indoor.mp4" poster="images/work/indoor.jpg" autoplay loop muted playsinline preload="metadata" aria-label="Camera view next to the reconstructed mesh from the same viewpoint, above a top view of the whole reconstructed floor with the walked path drawn in red"></video>
<p class="work-caption">One building floor reconstructed from 360° panoramas. Red line: walked path. Video sped up.</p></div>
<div class="work-text">
<h3>Indoor 3D Reconstruction from 360° Panoramas</h3>
<p class="work-meta">2026</p>
<p>Reconstruction of whole building floors from a 360° camera carried on a backpack. COLMAP estimates the camera poses, Depth Any Panoramas predicts depth, and TSDF fusion builds the mesh. Metric scale comes from a customized stereo-inertial SLAM system. Five floors have been reconstructed, the largest from 1,871 panoramas along a walk of about 400 m.</p>
</div>
</div>

<div class="work-item">
<div class="work-media"><video src="images/work/good_weights.mp4" poster="images/work/good_weights.jpg" autoplay loop muted playsinline preload="metadata" aria-label="Robot camera view next to the estimated routes, the visual tracking quality, and the weight on robot odometry. Vision-only tracking is lost at a blank wall, and Good Weights finishes the route"></video>
<p class="work-caption">Facing a blank wall, vision-only SLAM loses tracking, while Good Weights finishes the route. Dashed line: ground truth. CID-SIMS dataset, video sped up.</p></div>
<div class="work-text">
<h3>Good Weights</h3>
<p class="work-meta"><span class="venue">ICRA 2026</span></p>
<p>Visual SLAM that relies more on robot odometry when visual tracking weakens. Compared with six baselines on eight real-robot sequences, Good Weights was the only method to reach full completeness.</p>
<p class="work-links"><a href="https://arxiv.org/abs/2509.22910">Paper</a></p>
</div>
</div>

<div class="work-item">
<div class="work-media work-media--full"><video src="images/work/taskslam_bench.mp4" poster="images/work/taskslam_bench.jpg" autoplay loop muted playsinline preload="metadata" aria-label="Overhead view of a robot returning to the same two waypoints over several rounds, with the onboard image captured at each arrival shown below"></video>
<p class="work-caption">Bottom rows: the robot's onboard view at each waypoint, one image per round.</p></div>
<div class="work-text">
<h3>TaskSLAM-Bench</h3>
<p class="work-meta"><span class="venue">IROS 2025</span></p>
<p>A benchmark that scores SLAM by how precisely a robot returns to the same places and whether the robot finishes the route. The results show that passive stereo SLAM can match the precision of 2D LiDAR SLAM indoors.</p>
<p class="work-links"><a href="https://arxiv.org/abs/2409.16573">Paper</a> <a href="https://github.com/ivalab/task_driven_slam_benchmarking">Code</a></p>
</div>
</div>

<div class="work-item">
<div class="work-media"><video src="images/work/good_graph.mp4" poster="images/work/good_graph.jpg" autoplay loop muted playsinline preload="metadata" aria-label="3D map of the corridors built from the online robot poses, with the robot camera view inset in the corner, ending with the full route"></video>
<p class="work-caption">3D map stitched from the online poses estimated during the run. Video sped up.</p></div>
<div class="work-text">
<h3>Good Graph</h3>
<p class="work-meta">Manuscript in preparation</p>
<p>Budget-aware bundle adjustment for visual SLAM. Good Graph selects a smaller optimization problem that stays well conditioned, improving pose accuracy and tracking robustness when computation is limited.</p>
<p><strong>Contribution:</strong> reimplementation of the algorithm, all experiments, closed-loop robot testing, and manuscript writing.</p>
</div>
</div>

<div class="work-item">
<div class="work-media"><video src="images/work/vio.mp4" poster="images/work/vio.jpg" autoplay loop muted playsinline preload="metadata" aria-label="Highway camera view next to the estimated vehicle path and 3D points"></video></div>
<div class="work-text">
<h3>Monocular Visual-Inertial Odometry</h3>
<p>Real-time vehicle motion estimation for autonomous driving using one camera and an IMU, with wheel-speed and optional GPS factors in iSAM2. Camera–IMU extrinsics are calibrated continuously while driving.</p>
</div>
</div>

</div>

# Experience

<div class="timeline">

<div class="job"><div class="job-date">2026</div><div><strong>General Motors</strong>, Software Engineering Intern, Robotics Mapping and Localization
<p>LiDAR mapping, place recognition, and real-time localization on embedded hardware for mobile robots in manufacturing.</p></div></div>

<div class="job"><div class="job-date">2017 – 2021</div><div><strong>HoloMatic Technology</strong>, Senior Research Engineer, Mapping and Localization Team Lead
<p>Led development of production C++ mapping and localization software for Autonomous Valet Parking and Highway Pilot, validated on test vehicles.</p></div></div>

<div class="job"><div class="job-date">2016 – 2017</div><div><strong>LeEco, Autonomous Driving Group</strong>, Software Engineer
<p>Camera calibration, stereo visual odometry, and maintenance of the production geometric vision library.</p></div></div>

<div class="job"><div class="job-date">2015 – 2016</div><div><strong>Baidu, Institute of Deep Learning</strong>, Senior Research Engineer
<p>Unified calibration of cameras, LiDAR, and IMUs for aerial and ground autonomy projects.</p></div></div>

<div class="job"><div class="job-date">2014 – 2015</div><div><strong>University of Pennsylvania, PRECISE Center</strong>, Robotics Specialist
<p>Visual-inertial SLAM and navigation under uncertainty, deployed on mobile and aerial robots.</p></div></div>

</div>

# Publications

<ul class="pubs">
<li><div class="pub-venue">Under review</div><div><span class="pub-title">WareVerse: From Seeing to Interacting via Digital Twin Refinement for Warehouse Humanoids</span>
<p>L. Zhao, <strong>Y. Du</strong>*, A. Li*, Y. Zhang, P. A. Vela, J. Hays, L. Gan (*Equal contribution)</p>
<p class="pub-links"><a href="https://lunarlab-gatech.github.io/WareVerse/">Project page</a></p></div></li>
<li><div class="pub-venue"><span class="venue">ICRA 2026</span></div><div><span class="pub-title">Good Weights: Proactive, Adaptive Dead Reckoning Fusion for Continuous and Robust Visual SLAM</span>
<p><strong>Y. Du</strong>, J.-C. Peng, P. A. Vela</p>
<p class="pub-links"><a href="https://arxiv.org/abs/2509.22910">Paper</a></p></div></li>
<li><div class="pub-venue"><span class="venue">IROS 2025</span></div><div><span class="pub-title">Task-Driven SLAM Benchmarking for Robot Navigation</span>
<p><strong>Y. Du</strong>, S. Feng, C. G. Cort, P. A. Vela</p>
<p class="pub-links"><a href="https://arxiv.org/abs/2409.16573">Paper</a> <a href="https://github.com/ivalab/task_driven_slam_benchmarking">Code</a></p></div></li>
<li><div class="pub-venue"><span class="venue">ACC 2016</span></div><div><span class="pub-title">A Stochastic Approach for Attack Resilient UAV Motion Planning</span>
<p>N. Bezzo, J. Weimer, <strong>Y. Du</strong>, O. Sokolsky, S. H. Son, I. Lee</p>
<p class="pub-links"><a href="https://ieeexplore.ieee.org/abstract/document/7525108">Paper</a></p></div></li>
<li><div class="pub-venue"><span class="venue">RSN Workshop 2015</span></div><div><span class="pub-title">A Markovian Approach for Attack Resilient Control of Mobile Robotic Systems</span>
<p>N. Bezzo, <strong>Y. Du</strong>, O. Sokolsky, I. Lee</p>
<p class="pub-links"><a href="https://cse.buffalo.edu/faculty/kdantu/rsn15/papers/nicola.pdf">Paper</a></p></div></li>
</ul>

One more paper is under review.

# Education

<div class="job"><div class="job-date">2022 – 2027</div><div><strong>Georgia Institute of Technology</strong>, PhD in Robotics (expected December 2027)</div></div>

<div class="job"><div class="job-date">2012 – 2014</div><div><strong>University of Pennsylvania</strong>, MS in Robotics</div></div>

<div class="job"><div class="job-date">2008 – 2012</div><div><strong>Northeastern University, China</strong>, BS in Mechanical Engineering</div></div>

# Skills and Service

<ul class="plain">
<li><strong>Programming:</strong> C++, Python, PyTorch, NumPy</li>
<li><strong>3D vision:</strong> SfM, bundle adjustment, multi-sensor calibration, depth estimation, 3D Gaussian Splatting</li>
<li><strong>State estimation:</strong> Visual-inertial SLAM, factor graphs, sensor fusion</li>
<li><strong>Tools:</strong> OpenCV, GTSAM, Ceres, COLMAP, ONNX Runtime, ROS 2, Isaac Sim, Docker</li>
<li><strong>Reviewer:</strong> RSS, ICRA, IROS, RA-L, T-RO</li>
</ul>

<script>
if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
  document.querySelectorAll('.work-media video').forEach(function (v) { v.removeAttribute('autoplay'); v.pause(); v.controls = true; });
}
</script>
