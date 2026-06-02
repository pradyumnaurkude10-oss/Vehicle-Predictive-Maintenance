# Vehicle Predictive Maintenance using Databricks

## Project Overview

This project predicts whether a vehicle is likely to experience engine failure or require maintenance using vehicle telemetry sensor data.
The project uses Databricks, PySpark, Spark SQL, and Machine Learning to build an end-to-end predictive maintenance pipeline.

## Business Problem

Vehicle breakdowns can cause high repair costs, safety issues, and downtime. Predictive maintenance helps detect possible failures early using sensor data such as engine temperature, oil pressure, RPM, battery health, and vehicle speed.

## Objective

To build a classification model that predicts imminent vehicle failure using telemetry data.

## Dataset

The dataset contains vehicle sensor readings such as:

- Engine temperature
- Engine RPM
- Oil pressure
- Coolant temperature
- Fuel level
- Battery voltage
- Battery health
- Vehicle speed
- Ambient temperature
- Humidity
- Failure labels

Target variable:

```text
engine_failure_imminent
