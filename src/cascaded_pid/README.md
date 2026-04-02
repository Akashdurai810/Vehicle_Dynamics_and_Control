# Cascaded PID Controller

This folder contains the MATLAB/Simulink source files for the Cascaded PID path following controller.

## Architecture

```
Reference Path
      │
      ▼
 ┌─────────────┐       ┌─────────────┐
 │  Outer Loop │──────▶│  Inner Loop │──────▶ Steering Angle
 │ (Lateral /  │       │  (Steering  │
 │  Heading)   │       │   Control)  │
 └─────────────┘       └─────────────┘

 ┌─────────────────────────────────────┐
 │     Longitudinal PID Controller     │──▶ Throttle / Brake
 │  (Speed tracking via curvature)     │
 └─────────────────────────────────────┘
```

## Files

| File | Description |
|------|-------------|
| *(to be added)* | Lateral PID controller block |
| *(to be added)* | Longitudinal PID controller block |
| *(to be added)* | Parameter tuning script |
