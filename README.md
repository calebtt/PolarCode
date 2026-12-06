# PolarCode

C++20 functions that turn raw controller thumbstick values into polar coordinates.

## What it does

- Takes an x/y stick reading and computes the polar angle (theta) and the total (polar) magnitude.
- Also returns magnitude per axis, plus quadrant information.
- Header-only code in `PolarQuadrantCalc/` (`PolarAlgorithms.h`, `PolarInfoTypes.h`), using `constexpr` functions and `std::numbers`.
- `PolarQuadrantCalcExample.cpp` is a small example and `PolarQuadrantCalcTest/` has native unit tests.
- A GitHub Actions workflow builds it with MSBuild.

## Tech stack

C++20, Visual Studio solution.

## Build

Open `PolarCode.sln` in Visual Studio 2022 and build, or copy the headers from `PolarQuadrantCalc/` into your project.

## Status

Work in progress. Related to my controller-mapping libraries such as [XMapLib](https://github.com/calebtt/XMapLib).
