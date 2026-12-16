<div align="center">

<img src="assets/branding/app-icon.webp" alt="Footprint: Carbon Tracker icon" width="110" />

# Footprint: Carbon Tracker

**A carbon footprint tracker that turns everyday habits into a monthly figure and concrete actions.**

**Android**<br/>
Flutter · Dart · Riverpod · Firebase

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

<img src="assets/screenshots/footprint-home.webp" width="230" alt="Store graphic of the monthly footprint and grade" />
&nbsp;&nbsp;&nbsp;
<img src="assets/screenshots/footprint-calculator.webp" width="230" alt="Store graphic of the calculator" />
<br/><sub>Google Play listing artwork.</sub>

</div>

---

## Get the App

<p>
  <a href="https://play.google.com/store/apps/details?id=co.fwglobal.carbonfootprint"><img alt="Get it on Google Play" src="https://img.shields.io/badge/Google%20Play-Android-414141?style=for-the-badge&logo=googleplay&logoColor=white" /></a>
</p>

<!-- fw-sale:start -->
## Reach & Availability

| | |
|---|---|
| **Product sale** | This is a Future Watch product and it is **available to buy or license** for your own business. [Ask about buying Footprint](https://futurewatch.co/contact?type=product&ref=footprint) or email [hassanalialvi1117@gmail.com](mailto:hassanalialvi1117@gmail.com). |
<!-- fw-sale:end -->

## Product at a Glance

| | |
|---|---|
| **What it is** | Personal carbon tracking with a calculator, activity log and reduction actions |
| **Platform** | Android |
| **Outputs** | Monthly footprint, grade, category breakdown, PDF report |
| **Tests** | 101 Dart test files |

## Product Showcase

Screenshots are the graphics from the app's Google Play listing.

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/footprint-home.webp" width="200" alt="Store graphic of the monthly footprint and grade"/><br/><sub><b>Home</b><br/>Monthly figure and grade</sub></td>
    <td align="center"><img src="assets/screenshots/footprint-calculator.webp" width="200" alt="Store graphic of the calculator"/><br/><sub><b>Calculator</b><br/>Everyday impact</sub></td>
    <td align="center"><img src="assets/screenshots/footprint-reduce.webp" width="200" alt="Store graphic of suggested actions"/><br/><sub><b>Reduce</b><br/>Actions with estimated savings</sub></td>
    <td align="center"><img src="assets/screenshots/footprint-breakdown.webp" width="200" alt="Store graphic of the category breakdown"/><br/><sub><b>Breakdown</b><br/>By category</sub></td>
  </tr>
</table>

## Key Features

- **Calculator.** Home, travel, food and purchases.
- **Activity log.** Bills, flights and individual items.
- **Breakdown and grade.** See which category dominates.
- **Reduce.** Actions with an estimate of what each saves.
- **Report.** Export as PDF.

## Engineering Highlights

### Not counting the same thing twice
- **Problem:** a user has standing habits and also logs real bills and flights.
- **Approach:** habits are prorated across the days they were in force; a bill replaces one month of its habit component and a flight log replaces the flight habit.
- **Outcome:** totals stay consistent as real data arrives.

### Reference factors as data
- **Problem:** emission factors differ by country and change over time.
- **Approach:** factors are bundled as JSON documents; where a user picks Other, the mean of the products it stands for is used and marked as an estimate.
- **Outcome:** factors can be reviewed and updated without touching calculation code.

### A calculation core separate from the UI
- **Problem:** numbers people act on need to be checkable.
- **Approach:** the engine is plain Dart with immutable models and its own tests.
- **Outcome:** behaviour is verified without running a screen.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Footprint: Carbon Tracker system overview" width="900" />
</p>

```mermaid
flowchart TD
    subgraph L0["Screens"]
        N0_0["Calculator"]
        N0_1["Log"]
        N0_2["Breakdown"]
        N0_3["Reduce"]
    end
    subgraph L1["State"]
        N1_0["Riverpod"]
        N1_1["go_router"]
    end
    subgraph L2["Calculation"]
        N2_0["Footprint engine"]
        N2_1["Factors"]
        N2_2["Proration"]
    end
    subgraph L3["Services"]
        N3_0["Firebase"]
        N3_1["Sign-in"]
        N3_2["Analytics"]
    end
    L0 --> L1
    L1 --> L2
    L2 --> L3
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| App | Flutter, Dart |
| State and models | flutter_riverpod, go_router, freezed |
| Charts and report | fl_chart, pdf |
| Services | Firebase, Google and Apple sign-in code, PostHog |

## Documentation

| Read | For |
|---|---|
| [Product overview](docs/PRODUCT_OVERVIEW.md) | What it does and for whom |
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | Context, approach and key decisions |
| [Architecture](docs/ARCHITECTURE.md) | Layers and flows |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |

## Source Code

This repository is a portfolio showcase for a production application. Production source code is maintained privately. See [RIGHTS.md](RIGHTS.md) for usage terms.
