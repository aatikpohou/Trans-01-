Project Overview
This project analyzes real‑world traffic trajectory data to compare behavioral differences between human‑driven vehicles (HVs) and autonomous vehicles (AVs). The goal is to understand how each agent type behaves in and around intersections specifically focusing on:

Acceleration and deceleration patterns

Speed consistency

Intersection‑entry behavior

Safety margins and headways

Localized behavior inside conflict zones

Our findings indicate that human driven vehicles have some of the highest acceleration and deceleration rates, while AVs maintain larger safety margins and more conservative motion profiles, especially near intersections.

Methods
1. Acceleration & Deceleration Analysis
Compute acceleration magnitude

Apply rolling average smoothing (0.5–1.0 seconds)

Compare distributions between AVs and HVs

Identify extreme acceleration/deceleration events

2. Speed‑Inside‑Intersection Analysis
Mask trajectories inside intersection polygons

Compute mean and percentile speeds

Compare AV vs HV behavior

3. Safety Margin Indicators
Headway estimation

Gap acceptance behavior

Speed reduction before entering conflict zones


Human‑Driven Vehicles
Show higher acceleration and deceleration rates, indicating more aggressive behavior.

Enter intersections with higher speeds and greater variability.

Exhibit more abrupt braking events near conflict points.

Autonomous Vehicles
Maintain larger safety margins and smoother motion profiles.

Reduce speed earlier when approaching intersections.

Display more consistent acceleration patterns with fewer extreme events.

