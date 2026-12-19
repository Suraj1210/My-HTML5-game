# Thirsty Clouds

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

**Thirsty Clouds** is a browser-based match-3 strategy game exploring the real-world sustainability challenges of powering modern AI infrastructure. Step into the role of a facility manager to balance escalating compute demands against rising core temperatures, municipal water reserves, and civic grid capacity.

> *Built as a single-file HTML5 application using Cursor AI-assisted development.*

---

## Overview

As the operator of an AI compute hub, your goal is to match energy tiles across **10 progressive levels** with escalating power quotas and tighter resource constraints. Every decision carries a trade-off: push too hard for power and risk a thermal meltdown, or rely too heavily on emergency cooling and drain the city's public utilities.

## Gameplay Mechanics

- **Board & Matching:** Play on a **7 × 7 grid**. Swap or swipe adjacent tiles to match three or more in a row and generate power.
- **Objective:** Fill each level's compute power quota to advance while keeping the facility stable.
- **Dynamic Endings:** Features distinct victory, crisis, defeat, and final-level sequences that reflect the consequences of your resource management.

### Energy Tiles

| Tile | Output / Effect |
| :--- | :--- |
| **Solar Flare** ☀️ | **12 W** |
| **Wind Turbine** 💨 | **8 W** |
| **Uranium U-235** ⚛️ | **20 W** |
| **Cryo Cooler** ❄️ | **4 W** and reduces core temperature by **10°C** |
| **Battery Cell** ⚡ | **25 W** and triggers a burst effect |

### Resource Management & Thermal Thresholds

- **Compute Power:** Match energy tiles to satisfy the level's quota.
- **Civic Water & Grid:** Shared public reserves that must be preserved throughout the run.
- **Core Temperature:** Heat builds steadily during operation:
  - **> 65°C:** Facility automatically draws municipal water for passive cooling.
  - **> 75°C:** Air-raid siren activates to warn of critical heat levels.
  - **100°C:** Thermal meltdown (Game Over).
- **Emergency Manual Cooldown:** Immediately drops core temperature by **28°C**, at the cost of **12%** civic water and **8%** civic grid capacity.

---

## Controls & Settings

| Input | Action |
| :--- | :--- |
| **Mouse** | Click adjacent tiles to select and swap |
| **Touch** | Tap or swipe/drag between adjacent tiles |
| **Pause** | Press `Esc` or click the pause button |
| **Tutorial** | Open in-game for objectives, tile values, heat thresholds, and water trade-offs |
| **Settings** | Adjust audio and screen brightness |

---

## Getting Started (Run Locally)

1. Navigate to the repository: [My-HTML5-game](https://github.com/Suraj1210/My-HTML5-game).
2. Download `Index.html.txt`.
3. Rename the file to `index.html`.
4. Open `index.html` in any modern web browser.

> **Note:** An active internet connection is required to load external assets, including Tailwind CSS via CDN, Google Fonts, and remote images.

---

## Tech Stack

- **Core:** HTML5, CSS3, Vanilla JavaScript
- **Styling:** Tailwind CSS (CDN) & Google Fonts
- **Visuals:** HTML5 Canvas for particle and visual effects
- **Architecture:** Single-file web application

---

## Key Learnings

This project provided hands-on experience in:

- Designing and building an interactive browser-based application.
- Implementing and validating responsive game interactions and UI behavior.
- Testing functional flows and identifying edge-case bugs.
- Iterative debugging and refining game balance.
- Architecting a complete HTML, CSS, and JavaScript experience inside a single file.

---

## Author

Personal project developed by **[Suraj Nair](https://github.com/Suraj1210)**.  
[View Source Code on GitHub](https://github.com/Suraj1210/My-HTML5-game)
