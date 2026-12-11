# Tip Calculator

A Flutter bill and tip calculator built for **InternCircle App Development — Project 02**.

## Screenshot

<img src="screenshots/Tip%20Calculator.png" alt="Tip Calculator" width="300" />

## Features

- **Bill Amount Input**: Numeric `TextField` with safe parsing (`double.tryParse`) so empty or invalid input defaults to `0` without crashing.
- **Tip Percentage Slider**: Interactive `Slider` (`0%` to `100%`) updating the tip in real time via `setState`.
- **People Counter**: `+` and `-` `IconButton.outlined` controls to split the bill between people (minimum `1` person to avoid division by zero).
- **Live Results**: Displays **Total tip**, **Total bill**, **Tip per person**, and **Total per person** formatted to two decimal places (`toStringAsFixed(2)`).
- **Material 3 UI**: Styled with `Card`s, `Padding`, `SingleChildScrollView`, and a teal `ColorScheme`.

## Project Structure

- `material.dart` — Complete Flutter application (`TipCalculatorApp`, `TipPage`, `_TipPageState`, `_ResultRow`).
- `screenshots/Tip Calculator.png` — Screenshot of the running app.

## How to Run

1. Open [DartPad](https://dartpad.dev).
2. Copy the contents of `material.dart` into the DartPad editor.
3. Rename the file from `main.dart` to `material.dart` (or ensure the import uses `package:flutter/material.dart`).
4. Click **Run** and resize the output panel to test at phone width.

## Test Cases

| Bill | Tip % | People | Total Tip | Total Bill | Tip / Person | Total / Person |
| --- | --- | --- | --- | --- | --- | --- |
| `1000` | `10%` | `4` | `100.00` | `1100.00` | `25.00` | `275.00` |
| `""` or `"abc"` | `10%` | `1` | `0.00` | `0.00` | `0.00` | `0.00` |
| `500` | `20%` | `1` (pressing `-`) | `100.00` | `600.00` | `100.00` | `600.00` |
