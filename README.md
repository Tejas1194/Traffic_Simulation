# Traffic outside IIT Bombay's main gate

A simulation of the road between the IIT Bombay main gate and the T junction beside Powai Plaza in Mumbai. It models cars, motorbikes, auto-rickshaws and buses moving through two sets of traffic lights, and searches for signal timings that shorten the average trip.

![The simulation running at the main gate junction](images/simulation.gif)

![Map of the modeled roads and junctions](images/layout.png)

Team project for IE 630 Simulation Modelling and Analysis at IIT Bombay (2025), by Tejas Wandile, Rohan Kumar, Rupayan Saha and Asmit Gudeshar, guided by Prof. Saurabh Jain.

## How it works

- **Arrivals:** vehicles enter at random from five directions, at the hourly rates below.
- **Turning:** at each junction, vehicles are split between left, right and straight on. Each vehicle type has its own split.
- **Traffic lights:** both junctions run on a fixed cycle, with green times set as adjustable parameters.
- **Driving:** AnyLogic's road traffic library handles speed, lane changes and queues.

We counted traffic at both junctions for five minutes and multiplied by 12 to get hourly rates. We also timed the traffic lights.

## Vehicles per hour

| Coming from | Cars | Motorbikes | Auto-rickshaws | Buses |
|---|---|---|---|---|
| Vikhroli | 2,304 | 2,112 | 948 | 168 |
| Jogeshwari | 1,080* | 1,104 | 744 | 360 |
| Hiranandani side | 528 | 420 | 192 | 36 |
| IIT Bombay | 112 | 160 | 263 | – |
| Market side | 36 | 120 | 168 | – |

\* The saved model has no rate set for these cars. Set `carSourceJ` to 1,080 per hour before running it.

## What it measures

The first 10 minutes are ignored so the roads can fill up. After that, the model tracks:

- the average and longest travel time across all vehicles
- the average and longest queue on each of the seven approaches to the junctions

## Results

**The longest queue is at the IIT Bombay exit.** With the signal timings we measured on the road, about 51 vehicles wait there on average, and 85 at worst.

| Approach | Junction | Average queue | Longest queue |
|---|---|---|---|
| IIT Bombay exit | Main gate | 50.7 | 85 |
| Hiranandani side | T junction | 36.0 | 50 |
| Market side | Main gate | 24.8 | 54 |
| From Jogeshwari | Main gate | 24.3 | 68 |
| From Jogeshwari | T junction | 20.0 | 67 |
| From Vikhroli | Main gate | 15.6 | 53 |
| From Vikhroli | T junction | 6.5 | 36 |

**Best signal timings found.** The `Optimization` experiment tries different green times and looks for the lowest average travel time. Its best combination gave an average of 307.2 seconds.

| Junction | Green time | Measured on the road | Range searched | Best found |
|---|---|---|---|---|
| T junction | Main road | 191 s | 150 to 220 s | 220 s |
| T junction | Side road | 76 s | 60 to 90 s | 85 s |
| Main gate | Main road | 227 s | 215 to 250 s | 242 s |
| Main gate | Side roads | 70 s | 60 to 90 s | 62 s |

For comparison, green times of 171, 80, 235 and 81 seconds gave an average of 435.1 seconds, so the best combination was 29% faster than those. They differ from the times we measured on the road, and we have no travel time for the measured ones.

## Run it

1. Install [AnyLogic](https://www.anylogic.com/) 8.9.6 or newer.
2. Open `model/TrafficSimulationJVLR.alp`. Keep the map image and the `3d` folder next to it.
3. Run `Simulation` to watch 30 minutes of traffic with live results, or `Optimization` to search for signal timings.

## Limits

- Pedestrians, parking and bicycles are left out.
- Five-minute counts may not represent a whole hour.
- The best main road time at the T junction is at the top of the range searched, so a longer green might do better.
- The simulated queues and travel times have not been compared with measured ones.

## Files

| File | What it is |
|---|---|
| `model/` | AnyLogic model, its background map and the 3D vehicle shapes |
| `docs/report.pdf` | Report |

The background map is from Google Maps. The 3D shapes were made by others, not by the team.
