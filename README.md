## How hot does a cell get at different discharge rates?

This simulates the same cell (Chen2020 parameters, SPMe model with a lumped
thermal model) discharged at 0.5C, 1C and 2C, and plots its temperature.

![temperature graph](temperature_graph.png)

### How to read this graph
- **Horizontal axis:** time in minutes since the discharge started.
- **Vertical axis:** cell temperature in degrees Celsius.
- **Blue, orange, green:** 0.5C, 1C and 2C. "2C" means twice the current that
  would empty the cell in one hour.
- All three start at 25 °C.
- Each line stops when the cell is empty (2.5 V). Higher current empties
  the cell sooner, so the lines have different lengths.

### What it shows
| Rate | Discharge time | Peak temperature |
|---|---|---|
| 0.5C | about 120 min | about 33 °C |
| 1C | about 59 min | about 47 °C |
| 2C | about 29 min | about 90 °C |

Doubling the C-rate more than doubled the temperature rise. A main reason is
that resistive heating grows with the square of the current.

### Code

```python
import pybamm
import matplotlib.pyplot as plt

thermal = pybamm.lithium_ion.SPMe(options={"thermal": "lumped"})

for c in [0.5, 1, 2]:
    params = pybamm.ParameterValues("Chen2020")
    experiment = pybamm.Experiment([f"Discharge at {c}C until 2.5 V"])
    sol = pybamm.Simulation(thermal, parameter_values=params,
                            experiment=experiment).solve()
    plt.plot(sol["Time [s]"].entries / 60,
             sol["Volume-averaged cell temperature [K]"].entries - 273.15,
             label=f"{c}C")

plt.xlabel("Time [min]")
plt.ylabel("Temperature [C]")
plt.legend()
plt.show()
```

### Limits
A simplified model: the whole cell has one temperature and the cooling is
a fixed setting, not a real cooling system. The 2C result of about 90 °C
shows the trend, not a safe operating point for a real cell.
