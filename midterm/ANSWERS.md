# Midterm Assignment – Answer Sheet

**Student name:** _Alfin Gemaperkasa_
**Date:** _16-12-2026_

## Preparation: existing Digital Twins

### Example 1: _Rouvy_

**Link for access:** _[URL](https://rouvy.com)_

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | _Replicate real-world outdoor routes using video and 3D elevation data so athletes can train on famous courses from home._ |
| What questions can it answer? | _- What do the terrain and elevation of a real course look and feel like?_<br>_- How fast can I finish a course under simulated incline resistance?_<br>_- How does my pace compare to other athletes on the same route?_ |
| What is positive? | _High visual realism (real video + 3D avatars), automatic treadmill incline sync, and safe year-round indoor route practice._ |
| What would you have done differently? | _Add outdoor weather/microclimate simulation and automated pacing/hydration strategies for real race prep._ |
| Who are the target audience and stakeholders? | _- Audience: Indoor runners, cyclists, and triathletes_<br>_- Stakeholders: Smart fitness equipment makers, race organizers, and coaches._ |
| How are outcomes measured? | _Real-time sensor-to-avatar sync accuracy, completion time, average pace/power, elevation gained, and leaderboard rank._ |

### Example 2: _Strava 3D Maps_

**Link for access:** _[URL](https://www.strava.com)_

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | _Create a high-resolution 3D topographic twin of outdoor routes so runners can plan, visualize, and analyze elevation, gradients, and post-run performance._ |
| What questions can it answer? | _- Where are the steepest climbs, descents, and technical sections along a planned route?_<br>_- What was my Grade-Adjusted Pace (GAP) on hilly segments of a completed run?_<br>_- How do elevation, slope aspect, and terrain shading vary across a course?_ |
| What is positive? | _High-resolution global 3D terrain (gradient, aspect, risk layers), reliable GAP effort metrics, and seamless GPS watch/GPX integration._ |
| What would you have done differently? | _Add 3D urban building models for street-level shade tracking, and integrate predictive pre-race weather/heat warnings._ |
| Who are the target audience and stakeholders? | _- Audience: Road/trail runners, hikers, outdoor adventurers, and coaches._<br>_- Stakeholders: Wearable brands (Garmin, Coros, Apple), race directors, and park authorities._ |
| How are outcomes measured? | _Distance (km), elevation gain (m), slope gradient (%), GAP (min/km), route downloads/saves, and segment completions._ |

## 1. Decision Making

### 1.1 Your study case

**Study case:** _These days running become favorite sports in the world, there is a lot of people join major city races without a comprehensive plan. A good plan for running should consider about terrain slope, temperature, and sun exposure, putting them at high risk of heat exhaustion. To approach this issue, my digital twin is created to simulate any race or if just to simulate your daily running track.To evaluate how effectively the system predicts and prevents heat stress across contrasting climates and urban layouts, we test it using two comparative study cases: the Enschede Marathon in the Netherlands and the Jakarta Running Festival (JRF) in Indonesia. The Enschede Marathon takes place on a cool spring morning (10°C–16°C), transitioning from a mid-rise city center into open rural roads and parks to test how the model tracks sudden drops in building shade and subtle elevation changes using Grade-Adjusted Pace (GAP). In contrast, JRF runs along Jakarta's high-rise business corridor from before dawn into a hot, humid morning (27°C–33°C, >75% humidity), testing how skyscraper shadows provide temporary cooling compared to exposed flyovers like Semanggi—demonstrating how the Digital Twin identifies high-risk thermal zones and guides pacing adjustments to keep runners safe from overheating on any route._

**What is your Digital Twin goal?**

_Act as personal urban Digital Twin: it mirrors real-world terrain, 3D buildings, solar angles, and weather conditions so a runner can virtually experience and optimize their race strategy before stepping onto the actual course._

**What questions can your Digital Twin answer?**

_> What exact target pace and running technique should I apply on each uphill, flat, and downhill segment to achieve my overall goal finish time without burning out?_<br>_> What will the ambient temperature be throughout my run, and what percentage of the route is protected by 3D building shadows versus exposed to direct sunlight?_<br>_> Which sun-exposed, steep segments pose the highest risk of overheating, and how does my race experience change if I adjust my start time or target finish time in the 3D simulation?_


**Who are your target audience and stakeholders?**

Add one row for each stakeholder.

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| _Recreational Runners_ | _Amateur runners joining road races_ | _Hitting their goal finish time without burning out or overheating._ | _Clear 3D visualization, and practical segment pacing & hydration advice._ | _Low, Familiar with basic fitness maps (e.g., Strava), not raw GIS data._ | _Medium, Know basic running metrics, but struggle with slope and weather adjustments._ |
| _Running Coaches & Clubs_                       | _Coaches and community leaders planning race strategies for amateur groups._                                     | _A data driven visual tool to brief runners on course elevation and heat risks._                                                                     | _Accurate slope segmentation, hourly temperature/shade metrics, and "What-If" start time simulations._                                                                           | _Medium, Read elevation profiles and GPX tracks well, without building 3D GIS models._                                                                          | _High, Deep expertise in running physiology, pacing, and thermoregulation._                                                                                       |
| _Race Organizers & Medical Teams_                                                | _Marathon managers and medical crews ensuring runner safety._                                                                                                                 | _Fewer heat exhaustion cases and optimal placement of water/medical stations._                                                                                                                                                     | _Spatial mapping of high heat-stress zones (steep, unshaded climbs during peak heat)._                                                                                                                                                                                 | _Medium, Use maps for route logistics, needing intuitive visual risk overlays._                                                                                                                                                                | _High, Experts in race safety, crowd logistics, and heat-illness prevention._                                                                                                                                                                  |
| _Urban Planners & GIS Researchers_                                                                                 | _Geoinformation specialists studying urban microclimates and outdoor sports._                                                                                                                                                                              | _Seamless integration of 3D terrain, buildings, weather, and movement data._                                                                                                                                                                                                                                   | _Accurate solar shadow modeling, transparent segmentation logic, and smooth 3D rendering._                                                                                                                                                                                                                                                                       | _High, Specialists in 3D city modeling, spatial analysis, and geospatial data._                                                                                                                                                                                                                                               | _Medium, Understand urban heat islands, though less focused on running physiology._                                                                                                                                                                                                                                               |

**Summary of the user requirements: what are the expected outcomes and measurements?**

_A non-GIS specialist can easily upload both a .gpx running route and desired race finishing time along with race commencement date/time to utilise the Digital Twin to create a colour coded breakdown of up, level and down sections of their route. Personalised running speed and fluid intake recommendations are provided. Users can then view (via the Digital Twin) a live 3D ‘fly over’ of their route (including actual structures) to monitor – for each section of route – optimal Grade Adjusted Pace (per km), predicted timings for each section, length of section (km), average incline/decline (%), cumulative ascent/descent (metres) together with predicted hourly air temperatures (degrees C) and proportion (%) of route (sunlit areas vs areas in 3D building shade) to recognise where potentially most susceptible to becoming too hot._

**How will you measure these outcomes?**

Define a few SMART indicators. Each indicator must be Specific, Measurable, Achievable, Realistic and Timely.

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| _Route Shade Coverage_ | _Percentage of total GPX route distance covered by 3D building shadows during the scheduled race window, computed via solar angle projection and OSM building geometries._ | _% of total route distance_ | _Per simulation / pre-race_ |
| _Target Finish Time Accuracy_ | _Percentage deviation between the sum of calculated Grade-Adjusted Pace (GAP) segment durations and the user's input goal finish time (target < 1% error)._ | _% time deviation_ | _Per simulation run_ |
| _High Heat-Stress Zone Exposure_ | _Proportion of the course combining uphill gradients (> 2%), unshaded exposure (0% building shade), and ambient temperatures exceeding 27°C during the active race window._ | _% of total route distance_ | _Hourly during race window_ |
| _3D Chase Simulation Smoothness_                                 | _Average rendering frame rate achieved while animating the runner avatar with the overhead behind-the-runner camera across 3D terrain and buildings (target ≥ 30 FPS)._                                                                                                                                                                            | _FPS (Frames Per Second)_                            | _Per simulation session_                            |

Add as many indicators as you need.

## 2. Collection and Interactions

### 2.1 Data needs

Explain which data you need, whether it is available, and whether it is open source or proprietary.

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- |
| _GPX Route Tracks_ | _Provides baseline route coordinates (lat, lon), distance, and elevation profiles_ | _Yes_ | _User-generated_ | _Official race archives / Public running platforms (e.g., Strava, Garmin Connect)_ | _Uploaded directly by the user via the web UI (.gpx) or downloaded from public race route repositories._ |
| 3D Global Terrain (DEM)                   | _Renders realistic 3D topography in CesiumJS and ground-clamps the segmented running path._                                                                                   | Yes      | _Proprietary (Free tier available for research/non-commercial use)_                 | _Cesium Ion, Cesium World Terrain ([https://ion.cesium.com](https://ion.cesium.com))_                                                                                   | _Streamed directly in the CesiumJS frontend via the Cesium Ion REST API token._                                                                                                         |
| _3D Building Footprints & Heights_                                          | _Used in Python to project shadow polygons and in CesiumJS to visualize urban skylines_                                                                                                                                                                              | _Partly (High coverage in city centers; some suburban buildings lack height tags)_         | _Open source (ODbL)_                                                                                    | _OpenStreetMap (OSM) & Cesium OSM Buildings ([https://www.openstreetmap.org](https://www.openstreetmap.org))_                                                                                                                                                                        | _Queried programmatically in Python via OSMnx (features_from_bbox) and streamed as 3D Tiles in CesiumJS._                                                                                                                                                                                        |
| _Hourly Weather Forecast Data_                                                                            | _Supplies hourly ambient temperature (°C), relative humidity, and solar radiation to assess overheating risk._                                                                                                                                                                                                                                                                     | _Yes_                                                                                           | _Open source (CC-BY 4.0)_                                                                                                        | _Open-Meteo API ([https://open-meteo.com](https://open-meteo.com))_                                                                                                                                                                                                                                                                                     | _Fetched dynamically by the Python backend via HTTP GET requests using route centroid coordinates and race date/time._                                                                                                                                                                                                                                                                                                 |
| _Solar Position Angles_                                                                                                          | _Computes solar azimuth and elevation angles at each runner timestamp to project accurate building shadows._                                                                                                                                                                                                                                                                                                                                                                                   | _Yes_                                                                                                | _Open source_                                                                                                                                 | _Python pvlib / pysolar libraries ([https://pvlib-python.readthedocs.io](https://pvlib-python.readthedocs.io))_                                                                                                                                                                                                                                                                                                                                                        | _Computed on-the-fly in the Python backend from trackpoint coordinates and simulated runner timestamps._                                                                                                                                                                                                                                                                                                                                                                                                                       |

Add as many datasets as you need.

## 3. Process and Analysis

### 3.1 How can the data interact with each other?

_Uploaded GPX data is spatially and temporally integrated by relating route inclines to the runners’ target finishing time using Grade-Adjusted Pace (GAP) methodology. This allows precise finish times to be attributed to each route point. Point-in-time data, together with hourly weather predictions extracted from Open-Meteo API, are then used to assess region-specific air temperature (°C) and relative humidity. Furthermore, OSM height data is incorporated alongside solar azimuth and elevation data (pvlib/pysolar), to simulate solar induced building shading. Shade % and solar irradiance can therefore be quantified. All derived information is consolidated and time-stamped in a single JSON file which is then integrated within CesiumJS with Cesium World Terrain and OSM Buildings to animate the runner, generate live solar shading and operate a following aerial view camera._

### 3.2 How can you process the data?

Data processing is handled in Python through five sequential stages:

* **GPX Parsing & Terrain Profiling:** Parse the uploaded GPX track, smooth noisy GPS elevation data, resample points at regular intervals, and calculate segment distances and slope gradients (%).
* **Temporal Modeling (GAP):** Apply a Grade-Adjusted Pace (GAP) model using the runner’s target finish time and start time to estimate realistic segment speeds and assign an exact arrival timestamp to each coordinate.
* **Weather Data Interpolation:** Query the Open-Meteo API using the route's bounding coordinates and race time window, then temporally interpolate hourly ambient temperature (°C) and humidity values to match each waypoint's timestamp.
* **Solar & Shadow Computation:** Calculate exact sun positions (azimuth and zenith/elevation angles) at each timestamp using `pvlib` or `pysolar`, and project shadow polygons from OpenStreetMap (OSM) building heights onto the route to determine binary shade status and total shade coverage (%).
* **Data Serialization for 3D Visualization:** Merge all spatial, temporal, and environmental metrics into a unified time-series JSON structure formatted for synchronized playback with Cesium World Terrain and OSM Buildings in CesiumJS.

### 3.3 Flowchart

Show the relationships and processes that need to occur in your Digital Twin. 

![Flowchart of the Digital Twin](figures/WorkFLOW.jpeg)
### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| _GPX Parsing & Smoothing_ | _Trackpoint extraction, Haversine distance, and Savitzky-Golay filtering._ | _Python (gpxpy, SciPy)_ | _Removes GPS elevation noise while preserving true hill and slope contours._ |
| _Gradient Segmentation_                          | _Local slope calculation (Ele/Dist) and RDP / Change-Point detection._                                                                           | _Python (ruptures / Shapely)_                        | _Partitions the route into homogeneous uphill, flat, and downhill segments._                                                                             |
| _Weather Integration_                                                 | _Centroid-based REST API query and hourly linear temperature interpolation._                                                                                                                                                | _Python (requests, Open-Meteo API)_                                                     | _Provides free, accurate hourly temperature and humidity aligned with runner timestamps._                                                                                                                                                         |
| _3D Shadow Analysis_                                                                      | _Solar angle modeling, 2D shadow projection, and point-in-polygon intersection._                                                                                                                                                                                                                           | _Python (OSMnx, pvlib, Shapely)_                                                                                        | _Accurately quantifies building shade coverage (%) versus direct sun exposure._                                                                                                                                                                                                                                                  |
| _Pacing & Advisory Engine_                                                                                          | _Minetti’s metabolic cost model (GAP) and rule-based strategy logic._                                                                                                                                                                                                                                                                                                          | Python (FastAPI, Pandas)                                                                                                                        | _Distributes goal finish time across terrain slopes and generates heat/pacing tips._                                                                                                                                                                                                                                                                                                                                 |
| _3D Render & Chase Animation_                                                                                                                    | _3D terrain/building rendering, SampledPositionProperty, and lookAtTransform camera._                                                                                                                                                                                                                                                                                                                                                                               | _CesiumJS (World Terrain & OSM Buildings)_                                                                                                                                                | _Delivers an interactive 3D Digital Twin with an elevated behind-the-runner chase view._                                                                                                                                                                                                                                                                                                                                                                                                                     |

## 4. Insights

### 4.1 UI mockup

Create the mockup by hand, in Figma or with a similar tool, and save an image in `figures/`.

![UI mockup of the Digital Twin](figures/Simulation.jpeg)

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

_Users can upload (or select from a range of pre-defined events such as Enschede Marathon and Jakarta Running Festival) any .gpx file defining a running route (for example for a recognised competition, or self defined training route) together with desired race timings and start date. They can then ‘play’ to control a virtual 3D runner accelerating (between 1x and 10x speed) and stopping to analyse difficult areas. Users can also switch between two views an automatically updated ‘Overhead Chase View’ which follows the virtual runner, and a ‘Free Camera’ view to examine 3D details including buildings, inclines and points of interest. Finally users can ‘point’ at (or click on) coloured parts of the route and/or points along the time line to access detailed information relating to each part of the route including recommended Grade Adjusted Paces (GAPs) together with weather and sun protection data and personalised suggestions on how best to pace and drink during each section._

**What are the expected outcomes?**

_The system provides runners with four core benefits to optimize race-day execution: a course-specific pacing strategy using Grade-Adjusted Pace (min/km) to distribute effort logically across uphills, flats, and downhills rather than relying on a rigid average pace, a thermal and shade risk map that visually flags high risk overheating zones like exposed, unshaded climbs versus shaded corridors; predictive "what-if" insights comparing how different start times, goal times, or weather scenarios impact heat stress and finish probability, and spatial confidence through a realistic 3D course preview that reduces pre-race anxiety while reinforcing pacing and hydration discipline._
