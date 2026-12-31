# Traffic outside IIT Bombay's main gate

A simulation of the road between the IIT Bombay main gate and the T junction beside Powai Plaza in Mumbai. It models cars, motorbikes, auto-rickshaws and buses moving through two sets of traffic lights, and searches for signal timings that shorten the average trip.

![Map of the modeled roads and junctions](images/layout.png)

Team project for IE 630 Simulation Modelling and Analysis at IIT Bombay (2025), by Tejas Wandile, Rohan Kumar, Rupayan Saha and Asmit Gudeshar, guided by Prof. Saurabh Jain.

## How it works

- **Arrivals:** vehicles enter at random from five directions, at the hourly rates below.
- **Turning:** at each junction, vehicles are split between left, right and straight on. Each vehicle type has its own split.
- **Traffic lights:** both junctions run on a fixed cycle, with green times set as adjustable parameters.
- **Driving:** AnyLogic's road traffic library handles speed, lane changes and queues.

We counted traffic at both junctions to set the arrival rates.

## Vehicles per hour

| Coming from | Cars | Motorbikes | Auto-rickshaws | Buses |
|---|---|---|---|---|
| Vikhroli | 2,304 | 2,112 | 948 | 168 |
| Jogeshwari | default* | 1,104 | 744 | 360 |
| Hiranandani side | 528 | 420 | 192 | 36 |
| IIT Bombay | 112 | 160 | 263 | – |
| Market side | 36 | 120 | 168 | – |

\* No rate is set for these cars in the model, so AnyLogic uses its default.

## What it measures

The first 10 minutes are ignored so the roads can fill up. After that, the model tracks:

- the average and longest travel time across all vehicles
- the average and longest queue on each of the seven approaches to the junctions

## Finding better signal timings

The `Optimization` experiment tries different green times at both junctions and looks for the lowest average travel time. It runs up to 500 combinations, each simulating one hour of traffic, and repeats each one 2 to 10 times to even out random variation.

| Junction | Green time | Range searched | Saved in the model |
|---|---|---|---|
| T junction | Main road | 150 to 220 s | 191 s |
| T junction | Side road | 60 to 90 s | 76 s |
| Main gate | Main road | 215 to 250 s | 227 s |
| Main gate | Side roads | 60 to 90 s | 70 s |

Each change of green also has 5 seconds of yellow.

## Run it

1. Install [AnyLogic](https://www.anylogic.com/) 8.9.6 or newer.
2. Open `model/TrafficSimulationJVLR.alp`. Keep the map image and the `3d` folder next to it.
3. Run `Simulation` to watch 30 minutes of traffic with live results, or `Optimization` to search for signal timings.

## Limits

- Pedestrians, parking and bicycles are left out.
- The simulated queues and travel times have not been compared with measured ones.

## Files

| File | What it is |
|---|---|
| `model/` | AnyLogic model, its background map and the 3D vehicle shapes |
| `docs/report.pdf` | Report |

The background map is from Google Maps. The 3D shapes were made by others, not by the team.
