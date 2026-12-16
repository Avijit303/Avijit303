![Avijit Saha Apu · Founder of NovaSolar AI · AI and software development](./assets/sunrise.svg)

<p align="center">
  <a href="https://avijit303.github.io/Novasolar_ai/"><strong>NovaSolar AI</strong></a> &nbsp; · &nbsp;
  <a href="https://avijit303.github.io/SolarShift/">Try SolarShift</a> &nbsp; · &nbsp;
  <a href="https://avijit303.github.io/MantaAI/">Pilot Manta AI</a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/avijitsahaapu/">LinkedIn</a> &nbsp; · &nbsp;
  <a href="https://orcid.org/0009-0001-6290-6612">ORCID</a>
</p>

**How much solar power will we have tomorrow, and when should we use it?** I explore the first question with forecasting models at [NovaSolar AI](https://github.com/Avijit303/Novasolar_ai) and the second with battery simulations in [SolarShift](https://github.com/Avijit303/SolarShift). I also build Windows tools for voice control and defensive security.

![Tools I use across these projects — Python, C Sharp, JavaScript, .NET, scikit-learn and Git](./assets/stack.svg)

## What changes when a battery plans ahead?

In a [360-case SolarShift experiment](https://github.com/Avijit303/SolarShift#reproduce-the-battery-experiment), I compared using the battery as soon as solar fell short with reserving energy for later. Of the 180 cases with a three-hour outage, planning reduced unmet demand in **111** and eliminated the shortfall in **14** of those cases.

[![SolarShift dashboard with an evening outage. Open the simulation.](https://raw.githubusercontent.com/Avijit303/SolarShift/main/preview.png)](https://avijit303.github.io/SolarShift/)

**Try the trade-off.** Keep the default clear day, 8 kW array and 16 kWh battery. Change the battery strategy. Planning covers an extra 2.9 kWh during the outage, but the simulated bill rises from $1.13 to $1.89. The planner knows the full day in advance. Real forecasts introduce uncertainty.

[Run the experiment](https://github.com/Avijit303/SolarShift/blob/main/experiment.js) · [Inspect all 360 rows](https://github.com/Avijit303/SolarShift/blob/main/scenarios.csv) · [Download offline app](https://github.com/Avijit303/SolarShift/releases/download/v1.0.0/SolarShift-offline.zip)

## Research and prototypes

| Project | What to explore |
| --- | --- |
| [NovaSolar AI](https://github.com/Avijit303/Novasolar_ai) | Follow the [LSTM notebook](https://github.com/Avijit303/Novasolar_ai/blob/main/notebooks/01_LSTM_Solar_Forecasting.ipynb) from synthetic irradiance data to forecast error metrics. |
| [NeuroPredict AI](https://github.com/Avijit303/neuropredict-ai) | Compare models on tabular data and review the [evaluation protocol](https://github.com/Avijit303/neuropredict-ai/blob/main/docs/research_protocol.md) before interpreting results. |
| [Manta AI](https://github.com/Avijit303/MantaAI) | [Place a beacon](https://avijit303.github.io/MantaAI/) and watch a simulated ray navigate using seven sonar beams. Try the same route with manual steering. |

## Windows tools

[![Hello PC voice assistant cycling through listening, thinking and speaking](https://raw.githubusercontent.com/Avijit303/HelloPC/main/assets/hello-pc.gif)](https://github.com/Avijit303/HelloPC)

**[Hello PC](https://github.com/Avijit303/HelloPC)** runs voice commands and answers questions locally with Ollama. The unsigned preview starts listening when opened. [Download Windows preview](https://github.com/Avijit303/HelloPC/releases/download/v1.0.0-preview.1/HelloPC-Windows.zip)

**[CyberShield Windows](https://github.com/Avijit303/CyberShield-Windows)** combines Windows event logs, process checks and local indicators in an audit report. It requires administrator access. [Get the Windows x64 package](https://github.com/users/Avijit303/packages/nuget/package/Avijit303.CyberShield.Windows) · [Read the safety notes](https://github.com/Avijit303/CyberShield-Windows/blob/main/SECURITY.md)

## How the simulations work

**SolarShift** evaluates battery schedules from the end of the day back to the first hour.

![Weather, demand and prices feed a battery model. The planner compares schedules and outputs a chart and CSV.](./assets/dispatch.svg)

**Manta AI** repeats this control loop as the ray moves through a virtual reef.

![Seven sonar distances plus target angle feed a neural network with ten hidden units that steers the ray.](./assets/navigation.svg)

## Open-source work

[Compare battery strategies](https://github.com/Avijit303/SolarShift/commit/189c846) · [Test neural steering](https://github.com/Avijit303/MantaAI/pull/1) · [Package a Windows desktop tool](https://github.com/Avijit303/CyberShield-Windows/commit/12251f7)

If you find a route where the ray gets stuck, [share the map, fin power and beacon position](https://github.com/Avijit303/MantaAI/issues). Those details help me reproduce the behavior.
