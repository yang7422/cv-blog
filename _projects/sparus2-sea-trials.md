---
layout: page
title: Sea Trials with a Sparus II AUV
description: "A four-day workshop with an autonomous underwater vehicle in Girona, Spain: taking it apart, launching it at sea, and running a wall-following controller on it in a test tank (30 Jun. – 3 Jul. 2025)"
img: assets/img/projects/sparus2-sea-trials/thumb.webp
importance: 0
category: field
---

<!-- Clock times are the cameras' own, local time. "We" is the workshop group. Styles: "Project pages" in _sass/_custom.scss. -->

<p class="prj-kolink"><a href="#ko" lang="ko">한국어 요약</a></p>

My underwater papers, [TRIDENT](https://sparolab.github.io/research/trident/) and <span class="nobr">[Joint-ID](https://sparolab.github.io/research/joint_id/)</span>, start from the image. From 30&nbsp;Jun. to 3&nbsp;Jul.&nbsp;2025, I learned what comes before it: getting an autonomous underwater vehicle (AUV) ready, into the water and out again. It was a <span class="nobr">hands-on</span> workshop hosted by the University of Girona, Spain; the RPM&nbsp;Robotics&nbsp;Lab of Seoul National University and our SPARO&nbsp;Lab took part. The vehicle, a <span class="nobr">torpedo-shaped</span> Sparus&nbsp;II, and its standard software are from <span class="nobr">IQUA Robotics</span>, and "we" on this page means the workshop&nbsp;group.

<div class="prj-stats">
  <div class="prj-stat"><span class="prj-stat-value">4<span class="prj-unit"> days</span></span><span class="prj-stat-label">in Girona: three of <span class="nobr">hands-on</span> training, one of research&nbsp;talks</span></div>
  <div class="prj-stat"><span class="prj-stat-value">200<span class="prj-unit"> m</span></span><span class="prj-stat-label">depth rating of the <a class="nobr" href="https://cirs.udg.edu/infrastructure/robots/sparus-auv">Sparus&nbsp;II</a>, 1.6&nbsp;m long and&nbsp;52&nbsp;kg</span></div>
  <div class="prj-stat"><span class="prj-stat-value">1<span class="prj-unit"> day</span></span><span class="prj-stat-label">at sea, launching the vehicle with the boat's&nbsp;crane</span></div>
  <div class="prj-stat"><span class="prj-stat-value">6<span class="prj-unit"> h</span></span><span class="prj-stat-label">from a sketch on the whiteboard to our controller driving the vehicle in the&nbsp;tank</span></div>
</div>

## Four days

<div class="prj-traits">
  <div class="prj-trait">
    <strong>30&nbsp;Jun.&nbsp;· Inside the vehicle</strong>
    <p>On the bench we took the vehicle apart, section by section: thrusters and an inertial unit in the tail, an imaging sonar in the nose, power and network electronics in between. At midday we practiced launch and recovery at the test&nbsp;tank.</p>
  </div>
  <div class="prj-trait">
    <strong>1&nbsp;Jul.&nbsp;· Research talks</strong>
    <p>The groups presented their research to each other, ours on robust perception for marine robotics, and discussed working&nbsp;together.</p>
  </div>
  <div class="prj-trait">
    <strong>2&nbsp;Jul.&nbsp;· At sea</strong>
    <p>The boat's crane lifted the vehicle aboard and then, beside a breakwater, into the water. We made two runs and planned a path in the cabin between&nbsp;them.</p>
  </div>
  <div class="prj-trait">
    <strong>3&nbsp;Jul.&nbsp;· Our controller on the vehicle</strong>
    <p>In the morning we listed the inputs and outputs of a wall follower, a controller that keeps the vehicle at a fixed distance from a wall. That afternoon it ran as a ROS (Robot Operating System) node and drove the Sparus&nbsp;II in the&nbsp;tank.</p>
  </div>
</div>

## A day at sea, 2&nbsp;Jul.&nbsp;2025

<div class="prj-media">
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/auv-at-the-surface.webp" width="2061" height="1374" alt="A person in a hat, seen from behind on a boat, points at a slim white and yellow underwater vehicle with a black mast floating on a calm blue bay; a beach and a town are in the background" zoomable=true %}
    <figcaption class="prj-caption">10:36, the first run: the Sparus&nbsp;II on the surface, close to the&nbsp;boat.</figcaption>
  </figure>
</div>

- **<span class="nobr">09:15 – 10:02</span>, at the quay.** The vehicle arrives on a trailer. An acoustic transceiver on a stainless pole goes into a well in the deck: it is the boat's half of the <span class="nobr">ultra-short-baseline</span> (USBL) positioning system, which locates the vehicle under water, where GPS does not reach. Then the boat's crane lifts the vehicle&nbsp;aboard.
- **10:12, launch.** Beside the breakwater the crane takes the vehicle off the deck. One person works the levers, another guides the tail, and within half a minute it is in the water. By 10:36 it is on its first&nbsp;run.
- **<span class="nobr">11:14 – 11:17</span>, planning in the cabin.** IQUAview, the vehicle's mission software, shows a strip of seabed that runs out from the breakwater as a sonar mosaic, a map stitched together from sonar scans. We draw a path of three parallel legs over&nbsp;it.
- **13:22, second run.** After a stop alongside the boat, the vehicle runs on the seaward side of the breakwater. By 14:25 the boat is back at the&nbsp;quay.

<div class="prj-media prj-media-2">
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/usbl-head.webp" width="2117" height="2276" alt="A black cylindrical acoustic transceiver held in a white plastic cage on a boat deck" zoomable=true %}
    <figcaption class="prj-caption">09:31: the acoustic (USBL) transceiver in its white cage, before it goes under the&nbsp;boat.</figcaption>
  </figure>
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/usbl-pole.webp" width="2232" height="2400" alt="A vertical stainless pole latched into a round well in the deck beside the cabin door, with a yellow cable" zoomable=true %}
    <figcaption class="prj-caption">09:33: the transceiver's pole latched into the well in the deck, with its yellow cable running&nbsp;down.</figcaption>
  </figure>
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/loading-by-crane.webp" width="1754" height="1552" alt="A gray hydraulic crane lifts a yellow and white torpedo-shaped vehicle, strapped to a wheeled cart, against a clear blue sky" zoomable=true %}
    <figcaption class="prj-caption">09:34: the boat's crane lifts the Sparus&nbsp;II from the quay, strapped to its&nbsp;cart.</figcaption>
  </figure>
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/tail-cone.webp" width="2400" height="2124" alt="Two hands with a tool at the white tail cone of the vehicle on deck, between two ducted thrusters and behind a black mast, with an open equipment case beside it" zoomable=true %}
    <figcaption class="prj-caption">09:36: work at the tail cone, behind the mast and between the two ducted thrusters. The two flat black parts on top are underwater connectors, one of them for the&nbsp;charger.</figcaption>
  </figure>
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/launch-lift.webp" width="2088" height="2400" alt="The vehicle hangs from the crane hook in front of a blue sky while a person seen from behind steadies its tail with one hand" zoomable=true %}
    <figcaption class="prj-caption">10:12, launch: the vehicle off its cart and on the hook, steadied by&nbsp;hand.</figcaption>
  </figure>
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/launch-water.webp" width="2088" height="2400" alt="At the open stern of the boat, seen from behind, one person bends down and holds the tail of the vehicle at the water surface while another stands by; behind them a breakwater with a small green lighthouse" zoomable=true %}
    <figcaption class="prj-caption">23&nbsp;s later: the vehicle at the surface behind the stern, beside the&nbsp;breakwater.</figcaption>
  </figure>
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/cabin-planning.webp" width="1194" height="995" alt="A finger points at an orange sonar mosaic on a map on a laptop screen, on a table in the boat's cabin" zoomable=true %}
    <figcaption class="prj-caption">11:14: the sonar mosaic, a strip of seabed that runs out from the breakwater, open in IQUAview in the&nbsp;cabin.</figcaption>
  </figure>
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/sonar-mosaic.webp" width="1020" height="850" alt="Close-up of the screen: a green path with three parallel legs drawn over the orange sonar mosaic, next to the gray outline of the breakwater" zoomable=true %}
    <figcaption class="prj-caption">11:17: the path with three parallel legs drawn over the mosaic. The gray shape is the breakwater on the&nbsp;map.</figcaption>
  </figure>
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/tail-cable.webp" width="1628" height="1252" alt="A person seen from behind leans over the side of the boat, reaching for the tail of the floating white and yellow vehicle" zoomable=true %}
    <figcaption class="prj-caption">12:00, between the two runs: the vehicle alongside the boat, one person reaching down to its&nbsp;tail.</figcaption>
  </figure>
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/second-run.webp" width="1195" height="919" alt="The vehicle, small on dark blue open water, with its mast up; behind it a breakwater of concrete blocks and the masts of a marina" zoomable=true %}
    <figcaption class="prj-caption">13:22: the second run, on the seaward side of the breakwater. Photo: IQUA&nbsp;Robotics.</figcaption>
  </figure>
</div>

<div class="prj-media">
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/back-on-deck.webp" width="1809" height="710" alt="The yellow and white vehicle strapped to its wheeled cart on deck, with a row of people's legs behind it" zoomable=true %}
    <figcaption class="prj-caption">16:23, in the harbor: the Sparus&nbsp;II on deck, strapped to its cart. Photo: IQUA&nbsp;Robotics.</figcaption>
  </figure>
</div>

## Inside the vehicle and in the tank, 30&nbsp;Jun.

- **Section by section.** The tail section, with its two thrusters and an iXblue inertial unit, connects to the hull through <span class="nobr">multi-pin</span> connectors. The payload section carries a <span class="nobr">Blueprint Subsea</span> Oculus M1200d imaging sonar, and a tray in the hull holds the electronics, among them an industrial Ethernet switch and a <span class="nobr">Power-over-Ethernet</span>&nbsp;injector.
- **Recovery, practiced before the sea.** At the test tank of CIRS, the university's underwater robotics center, we pulled the Sparus&nbsp;II out of the water onto a wheeled cart three times between 12:44 and 12:51, with a rope and several pairs of&nbsp;hands.
- **Checks, sonar, mission.** In IQUAview we went through the <span class="nobr">on-deck</span> checklist (acoustic modem, GPS time source, thruster test), the safety limits (at most 50&nbsp;m deep, at least 1.5&nbsp;m above the bottom) and the sonar settings. Then we laid out a survey: a 20&nbsp;×&nbsp;20&nbsp;m area in parallel lanes 5&nbsp;m&nbsp;apart.

<div class="prj-media prj-media-2">
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/tail-inertial-unit.webp" width="2208" height="2400" alt="Hands hold the white tail section by its two thrusters, open end to the camera: a round metal unit with an iXblue label inside and two rectangular multi-pin connectors hanging out" zoomable=true %}
    <figcaption class="prj-caption">10:36: the tail section, held by its two thrusters. The metal unit inside is made by iXblue; the connectors in front join it to the rest of the&nbsp;vehicle.</figcaption>
  </figure>
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/payload-sonar.webp" width="2208" height="2400" alt="An open yellow payload section standing on end: a black imaging sonar with a blue label at the top, two round black plates, a wide housing and foam blocks" zoomable=true %}
    <figcaption class="prj-caption">10:42: a payload section opened, standing on its end. The black box with the blue label at the top is the Oculus imaging&nbsp;sonar.</figcaption>
  </figure>
</div>

<div class="prj-media">
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/cirs-tank.webp" width="2400" height="1655" alt="A large indoor water tank with clear blue water; the slim yellow and white vehicle floats in the middle, and the letters CIRS stand mirrored on the glass front" zoomable=true %}
    <figcaption class="prj-caption">16:06: the Sparus&nbsp;II afloat in the test tank of CIRS, University of&nbsp;Girona.</figcaption>
  </figure>
</div>

<div class="prj-media prj-media-2">
  <figure>
    <video width="1080" height="708" src="{{ '/assets/video/projects/sparus2-sea-trials/recovery-practice.mp4' | relative_url }}" poster="{{ '/assets/img/projects/sparus2-sea-trials/recovery-practice-poster.webp' | relative_url }}" data-autoplay loop muted playsinline controls preload="none"></video>
    <figcaption class="prj-caption">12:47: recovery practice. The vehicle comes out tail first on a wheeled cart, with a rope and several people on the&nbsp;edge.</figcaption>
  </figure>
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/tank-window.webp" width="2400" height="1573" alt="The Sparus II hangs level in clear blue water on a thin tether with a small float, seen through an underwater window" zoomable=true %}
    <figcaption class="prj-caption">16:22: under water on its tether, seen through the window of the control room. Its instruments show through the openings in the nose and the&nbsp;belly.</figcaption>
  </figure>
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/sonar-settings.webp" width="2400" height="1655" alt="A screen with a fan-shaped sonar image and, in front of it, a settings dialog with sliders" zoomable=true %}
    <figcaption class="prj-caption">16:41: the live image of the Oculus sonar in the tank, behind its settings: frequency mode, range, number of beams, speed of&nbsp;sound.</figcaption>
  </figure>
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/mission-plan.webp" width="1148" height="792" alt="IQUAview: a small red survey area with parallel lanes on a street map, and a mission panel with 15 waypoints, 186 m and 8 min 16 s" zoomable=true %}
    <figcaption class="prj-caption">16:59: laying out a survey in IQUAview, as an exercise on the map of the building: 15&nbsp;waypoints, 186&nbsp;m at 0.5&nbsp;m/s, 8&nbsp;min&nbsp;16&nbsp;s.</figcaption>
  </figure>
</div>

## A wall follower on the real vehicle, 3&nbsp;Jul.

- **The task.** Move along a wall at a desired distance from it. The exercise was IQUA's, and part of the node was already written, such as the code that draws the detected wall on the screen. On the whiteboard we listed what goes in (wall position and direction, desired distance, speed and depth, current pose) and what comes out (forward speed, called surge, depth and&nbsp;heading).
- **The control law.** The requested heading is the wall's direction plus <span class="nobr">atan2(d&nbsp;−&nbsp;d<sub>des</sub>,&nbsp;5v)</span>, with the measured distance d, the desired distance d<sub>des</sub> and the desired speed v. In other words, the vehicle aims at a point five seconds ahead on the line it should follow. It slows down while it is not yet parallel to the&nbsp;wall.
- **On the vehicle.** The node sends requests at 10&nbsp;Hz to COLA2, IQUA's <span class="nobr">ROS-based</span> control software, which can disable the node in a safety event. In the first run, set to 3.0&nbsp;m at 0.2&nbsp;m/s, the logged distance went from 3.08&nbsp;m to 3.04&nbsp;m by the time we stopped it. In the second, set to 2.0&nbsp;m at 0.3&nbsp;m/s, it came down from 2.67 to 1.93&nbsp;m in 10&nbsp;s. Then the estimated direction of the wall turned by about&nbsp;8° and the logged distance jumped to 1.37&nbsp;m; it was back above 1.7&nbsp;m when the log left the&nbsp;picture.

<div class="prj-media prj-media-2">
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/whiteboard.webp" width="2400" height="2400" alt="A person seen from behind points at the current pose in the list of inputs on a whiteboard; the outputs of the wall follower stand below it" zoomable=true %}
    <figcaption class="prj-caption">10:02: inputs and outputs of the wall follower on the&nbsp;whiteboard.</figcaption>
  </figure>
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/tank-hoist.webp" width="1734" height="1734" alt="The vehicle hangs on a hoist at the surface of the tank; a checkerboard and a color chart lie on the tank floor" zoomable=true %}
    <figcaption class="prj-caption">11:06: the Sparus&nbsp;II on the hoist at the surface of the tank. A checkerboard and a color chart lie on the tank&nbsp;floor.</figcaption>
  </figure>
</div>

<div class="prj-media">
  <figure>
    <video width="1920" height="900" src="{{ '/assets/video/projects/sparus2-sea-trials/wall-follower-tank.mp4' | relative_url }}" poster="{{ '/assets/img/projects/sparus2-sea-trials/wall-follower-tank-poster.webp' | relative_url }}" data-autoplay loop muted playsinline controls preload="none"></video>
    <figcaption class="prj-caption">16:20, the second run: the node is enabled in the terminal (its clock shows UTC), then the Sparus&nbsp;II swims past the windows of the control room, its tether behind&nbsp;it.</figcaption>
  </figure>
  <figure>
    {% include figure.liquid path="assets/img/projects/sparus2-sea-trials/control-room.webp" width="1776" height="1296" alt="Control room: two people seen from behind at laptops with code, three screens above them with code, a log and a plot, and the vehicle under water behind the window" zoomable=true %}
    <figcaption class="prj-caption">The same run from the control room: the node's code and log on the screens, the vehicle in the tank behind the window. Photo: IQUA&nbsp;Robotics.</figcaption>
  </figure>
</div>

<div class="prj-ko" id="ko" lang="ko">
<p><strong>한국어 요약</strong></p>
<p>2025년&nbsp;6월&nbsp;30일부터 7월&nbsp;3일까지 스페인 지로나대학교에서 열린 Sparus&nbsp;II 워크숍에 참가했습니다. Sparus&nbsp;II는 IQUA&nbsp;Robotics가 만든 어뢰형 자율무인잠수정&#8288;(AUV)&#8288;입니다. 첫날에는 선체를 분해하며 관성 센서, 이미징 소나, <span class="nobr">전원·네트워크</span> 부품을 살펴보고, 시험 수조에서 진수와 회수를 연습했습니다. 둘째 날에는 서울대, 인하대, IQUA&nbsp;Robotics가 각자의 연구를 발표했습니다. 셋째 날에는 배에 음향&nbsp;측위&nbsp;장비&#8288;(USBL)&#8288;를 설치하고 바다로 나가, 크레인으로 잠수정을 진수해 두 차례 운용했습니다. 선실에서는 소나 영상을 이어 붙인 해저 지도 위에 경로를&nbsp;그렸습니다.</p>
<p>마지막 날에는 벽과 일정한 거리를 두고 나아가게 하는 벽 추종 제어기를 실제 잠수정에 올렸습니다. 과제는 IQUA&nbsp;Robotics가 준비했고, 벽을 화면에 표시하는 코드 등 노드 일부는 미리 작성되어 있었습니다. 오전에 화이트보드에 입력과 출력을 정리했고, 약&nbsp;6시간&nbsp;뒤 수조에서 이 제어기로 잠수정을 움직였습니다. 목표 거리를 3.0&nbsp;m로 둔 첫 주행에서는 벽까지의 거리가 3.08&nbsp;m에서 3.04&nbsp;m로, 2.0&nbsp;m로 둔 두 번째 주행에서는 10초 동안 2.67&nbsp;m에서 1.93&nbsp;m로 줄었습니다. 그 직후 추정한 벽 방향이 약&nbsp;8° 돌면서 기록된 거리가 1.37&nbsp;m로 튀었고, 로그가 화면에서 사라질 때는 다시 1.7&nbsp;m를 넘었습니다. 이 페이지의 작업은 워크숍 참가자들이 함께한 것이며, 잠수정과 기본 소프트웨어는 IQUA&nbsp;Robotics의&nbsp;것입니다.</p>
</div>

{% include prj_more.liquid %}
