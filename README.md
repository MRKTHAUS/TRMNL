# TRMNL Dashboard Experiments

A small design and prototyping repository for information-dense dashboards intended for an e-ink TRMNL display.

![Household budget dashboard concept](docs/screenshots/budget-dashboard-concept.svg)

> This is a design concept, not a screenshot of a deployed application. The repository does not currently contain a production implementation.

## Current direction

The first concept explores a household budget display that can be read at a glance from a low-refresh e-ink screen. The layout prioritises a small number of durable signals rather than interactive dashboard controls:

- monthly cash position
- income and expense comparison
- shared spending split
- upcoming recurring bills
- twelve-month trend
- savings-goal progress

The visual treatment is deliberately monochrome and high-contrast so it remains legible on e-ink hardware.

## Why this repository is intentionally small

This repository is currently a design workspace rather than a finished software project. I have kept that status explicit instead of presenting an empty scaffold as a completed build.

The next meaningful implementation step would be to define a data contract for the dashboard, build the TRMNL rendering template and connect it to a normalised source of household budget data.