<img src="assets/banner.jpg" alt="Jumpo – Climb to explore realms" width="100%">

# Jumpo

**A vertical-climbing mobile game: climb to explore realms, one jump at a time.**

Jump up through hand-drawn worlds, collect coins, and unlock realms. Each realm has its own mini-game, skill tree and boss fights. Built in Unity for iOS and Android under my company, [4bestudio](https://4bestudio.com).

![Status](https://img.shields.io/badge/status-in%20development-8A6FE8)
![Unity](https://img.shields.io/badge/Unity_6-C%23-222?logo=unity&logoColor=white)
![Platforms](https://img.shields.io/badge/platforms-iOS%20%7C%20Android-444444)

> The game is in active development and the source code is private. The screenshots are from the current dev build, so things will change.

---

## Screenshots

<table>
  <tr>
    <td align="center"><img src="assets/climb1.png" width="220"><br><sub>The climb</sub></td>
    <td align="center"><img src="assets/climb2.png" width="220"><br><sub>Platforms, coins and hearts</sub></td>
    <td align="center"><img src="assets/menu.png" width="220"><br><sub>Main menu</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/skills.png" width="220"><br><sub>Realm skill trees</sub></td>
    <td align="center"><img src="assets/shop.png" width="220"><br><sub>Shop: skills, lifelines, conversions</sub></td>
    <td align="center"><img src="assets/wardrobe.png" width="220"><br><sub>Wardrobe, skins and kit</sub></td>
  </tr>
</table>

## What's in it

- **One-thumb controls.** Tap and drag to steer while the jumper bounces upward.
- **Chapters and checkpoints.** Hand-painted levels with parallax backgrounds and a time-of-day cycle.
- **Realms.** Side worlds that unlock as you climb, each with its own mini-game and rewards.
- **Progression.** XP and levels, coins, spell points and expertise points, with a skill-card tree per realm.
- **Boss fights** at the end of chapters.
- **Several jumpers per save.** Each has its own progress, skins and kit.
- **Lantern-paper UI.** Paper-lantern buttons, lit popups, and custom sounds for every interaction.

## How it's built

| | |
|---|---|
| **Engine** | Unity 6, C#, URP 2D |
| **Code layout** | Core logic, game layer and editor tools split into separate assemblies |
| **Tests** | Unity Test Framework (edit-mode tests for the core rules) |
| **Tooling** | Editor scripts that rebuild scenes and realms from code, so the content stays reproducible |
| **Targets** | Android and iOS |

---

<sub>© 2026 4bestudio · Jumpo is a game by <a href="https://4bestudio.com">4bestudio</a>, built by <a href="https://github.com/mforbeskr">@mforbeskr</a> · <a href="https://mforbeskr.github.io">Portfolio</a></sub>
