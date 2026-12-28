# Autonomous UAV mission software

*[Türkçe](README.md)*

ROS 2 mission software for an ArduPilot quadcopter. It flies to a given coordinate while avoiding obstacles, follows an object picked in the camera view, and decides on its own to return home when wind, battery or GPS become a problem.

> **Status:** every result here comes from **simulation** (Gazebo 11 + ArduPilot SITL). It has not flown on real hardware yet; that is the next step.

https://github.com/user-attachments/assets/62bc1601-c6bb-46cd-b127-f53e8e48ab0b

Turkish captions with English subtitles · [Download in 1080p](docs/tanitim.mp4)

> **Source code:** this repository is a showcase and contains no code. If you would like to see the code for a job application or technical review, please contact me through my GitHub profile.

## What it does

| | |
|---|---|
| **Targets** | Coordinates or links pasted from Google Maps, degrees-minutes-seconds, Mission Planner routes, *Fly To Here* on the map. Shows a summary and asks for confirmation first. |
| **Obstacle avoidance** | A 360° lidar and a depth camera are merged into one scan. Speed is capped so the drone can always stop before an obstacle. |
| **Object following** | A person or vehicle selected with YOLO11n + ByteTrack, or a colour/ArUco target. Following speed adapts to the target's estimated speed. |
| **Wind** | Wind load is derived from the lean angle needed to hold position. Near the limit it slows down, returns home or lands. |
| **GPS loss** | The EKF switches to optical flow + rangefinder and the drone retraces its path home. |
| **Manual takeover** | The RC transmitter always has priority. When control is handed back, it asks where to go next. |
| **Logging** | Video, geotagged photos, HTML report, KML track for Google Earth, CSV. |

## Next stage: the airframe

![Airframe design](docs/govde.png)

The software works in simulation; the next goal is to fly it in an airframe of its own. Four propellers do all the lifting. The wings and V-tail are part of the shape and add no lift.

![Dimensions](docs/govde-olculer.png)

| | |
|---|---|
| **Wingspan** | 1 m, removable outer wings |
| **Body** | 25 3D-printed parts (PETG) over carbon tubes |
| **Propulsion** | 4 × 3508 700KV motors, 12-inch propellers |
| **Flight controller** | Pixhawk 6C, ArduCopter |
| **Calculated weight** | about 2.8 kg |

![Parts](docs/govde-parcalar.png)

> Images are from the 3D model, dimensions in mm. The airframe has not been built yet; the weight is calculated, not measured.

**Roadmap:** test prints of a motor mount and a leg → stronger motor fixing and cable routing → bench test without propellers → first flight without the outer wings.

## Architecture

![Architecture (labels in Turkish)](docs/mimari.png)

The mission software runs on a companion computer and only sends velocity/position targets to ArduCopter. Stabilisation, failsafes and the geofence stay on the flight controller, so the drone can still return home if the mission software crashes (tested with `kill -9`).

## Test results

Unit tests: **46/46**. Flight scenarios (checks passed / total):

| Scenario | Result | Measured |
|---|---|---|
| Target behind a wall, low-battery return | 12/13 | closest to wall 3.5 m; landed 3.0 m from take-off (limit was 3 m in that version) |
| Search, find and follow a red object | 14/14 | position error 0.9 m |
| Select and follow a person with YOLO, RC takeover | 18/18 | followed a walking person from 7.6 m |
| Low obstacle the lidar cannot see | 6/6 | cleared using the depth camera |
| Failsafe settings, software crash (`kill -9`) | 10/10 | flight controller returned home on its own |
| Coordinate formats, confirmation, prompt after manual flight | 24/24 | 0.1–0.4 m arrival error |
| Vehicle moving at 5 m/s | 11/11 | followed for 49 m |
| 8 m/s wind with 30% gusts | 12/12 | estimated 7.6 m/s, arrived within 0.8 m |
| 14 m/s wind with 30% gusts | 10/12 | **did not reach the target**: returned home near the limit, landed within 2 m |
| 24 m/s wind | 4/6 | did not start the mission, drifted 6.6 m and landed; the logs do not confirm which rule triggered it |
| Mission Planner route and *Fly To Here* | 17/17 | 0.2 m error after 226 m |
| GPS loss | 8/8 | returned without GPS, landed within 1.7 m |
| Terrain rising 6 m | 6/6 | at least 4.5 m above ground (target 5 m) |
| Find and visit three objects | 9/9 | all found, no duplicates |
| Changing targets in flight, adding route points | 11/11 | 3 out of 3, visited points skipped |

The scenarios were run on different versions during development (24 Nov – 23 Dec 2026); not all were repeated on the final one.

The scenarios run the real program, type commands into its terminal and compare the outcome with the drone's **true position in Gazebo**, not with its own estimate.

## Problems worth mentioning

- **Clock jumps.** Under WSL the system clock jumped 3 s roughly every 32 s; the software treated lidar data as stale and stopped the drone. All timing moved to `time.monotonic()`.
- **Target position error while following: 8.7 m → ~1 m.** The drone leans when it accelerates, so camera rays hit the wrong spot on the ground. Rays are now rotated by the real attitude and measurements go through an alpha-beta filter with outlier rejection.
- **The lidar saw the drone's own frame.** Close returns made the rear half look blocked. A mask is now learned automatically on the ground before take-off.
- **No disarm after landing in wind.** The drone was down but the flight controller did not detect it. A fallback now acts only when altitude, vertical speed and the rangefinder all agree that it is on the ground.
- **Without GPS the drone flew three times faster than it believed.** The estimate looked fine while the true position overshot home by 65 m. The constant ratio pointed to a scale error: SITL generated optical flow from real terrain heights uploaded by Mission Planner, but the Gazebo ground is flat. The bug was in the test setup, not in the mission software.

## Limits and next steps

- No real flight yet. Aerodynamics, vibration, sensor noise and latency will differ from simulation.
- Object position from a single camera assumes the object stands on flat ground.
- YOLO11n is reliable at short range only (about 9–12 m for a person at 640 px input).
- Next: bench test without propellers → RC failsafe check → first flight at 3–5 m in an open field → performance on a Raspberry Pi 5.

## Rights and credits

© 2026 Ömer Faruk Karaer. All rights reserved for the text, images and video in this repository; they may not be copied or republished without permission.

The open-source software used in the project remains under its own licences: [ArduPilot](https://github.com/ArduPilot/ardupilot), [ardupilot_gazebo](https://github.com/khancyr/ardupilot_gazebo) (iris model), [Ultralytics YOLO](https://github.com/ultralytics/ultralytics), ROS 2, MAVROS, Gazebo.
