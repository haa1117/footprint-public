# Technical Case Study

## Context

Footprint helps people see where their emissions come from and what would change them.

## Goal

A figure that stays coherent whether it comes from habits, real bills or both.

## Approach

Model habits and logs separately, combine them with explicit replacement rules, and keep factors as data.

## Key decisions

- **Not counting the same thing twice.** habits are prorated across the days they were in force; a bill replaces one month of its habit component and a flight log replaces the flight habit.
- **Reference factors as data.** factors are bundled as JSON documents; where a user picks Other, the mean of the products it stands for is used and marked as an estimate.
- **A calculation core separate from the UI.** the engine is plain Dart with immutable models and its own tests.

## Technology

| Layer | Technology |
|---|---|
| App | Flutter, Dart |
| State and models | flutter_riverpod, go_router, freezed |
| Charts and report | fl_chart, pdf |
| Services | Firebase, Google and Apple sign-in code, PostHog |
