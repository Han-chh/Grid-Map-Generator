# Grid Map Generator

A small Java Swing component that creates a reusable two-dimensional grid of independent map cells.

[中文说明](README_zh.md)

## Overview

Grid Map Generator demonstrates how a game or simulation can construct a map from reusable `MapGrid` objects. The current launcher generates a fixed 20×30 grid with 20×20-pixel cells and leaves each cell available for later state or interaction.

## Demo

![The running Swing application showing its generated 20 by 30 grid](assets/screenshots/grid-map-generated.png)

The screenshot shows the actual generated structure. Motion is intentionally omitted because the current UI performs a single generation action.

## Features

- Two-dimensional `MapGrid` object array
- Independently addressable Swing cells
- Reusable generation method
- Simple desktop launcher

## Run

The committed JAR was verified with Java 25:

```bash
java -jar Grid-Map-Generator.jar
```

## Current scope

The launcher currently hard-codes 20 rows, 30 columns, and 20×20 cell dimensions. Customization is available through code, not exposed as runtime controls in the current UI.
