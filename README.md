# CS1040 — Creational Design Patterns

Java implementations of the five Gang of Four (GoF) creational design patterns from the **CS1040 — Program Construction** lecture series (Semester 02, Department of Computer Science and Engineering, University of Moratuwa).

## Patterns

| Pattern | Source File | Domain Example |
|---|---|---|
| Factory Method | [`FactoryMethodDemo.java`](FactoryMethodDemo.java) | Vehicle ABS controller and sensor creation (Car / Truck) |
| Abstract Factory | [`AbstractFactoryDemo.java`](AbstractFactoryDemo.java) | Image filter family creation (Blur, Edge Detect, Sharpen) |
| Builder | [`BuilderDemo.java`](BuilderDemo.java) | Successive Approximation Register (SAR) ADC construction |
| Prototype | [`PrototypeDemo.java`](PrototypeDemo.java) | Image buffer cloning (Color / Grayscale) |
| Singleton | [`SingletonDemo.java`](SingletonDemo.java) | Single-instance `SystemLogger` |

## Overview

```mermaid
flowchart LR
    C[Creational Design Patterns] --> FM["Factory Method<br/>Car / Truck ABS"]
    C --> AF["Abstract Factory<br/>3x3 Image Filters"]
    C --> B["Builder<br/>SAR ADC"]
    C --> P["Prototype<br/>Image Buffer Clone"]
    C --> S["Singleton<br/>SystemLogger"]
```

## Build and Run

Requires JDK 17 or later. Compile into a temporary `out/` directory (ignored by Git) so bytecode stays separate from source files:

```bash
javac -d out FactoryMethodDemo.java
java -cp out FactoryMethodDemo
```

Replace `FactoryMethodDemo` with `AbstractFactoryDemo`, `BuilderDemo`, `PrototypeDemo`, or `SingletonDemo` to run each example.
