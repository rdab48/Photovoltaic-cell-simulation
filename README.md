# Photovoltaic cell simulation
Solar energy is one of the strongest contenders to replace fossil fuels and this is due to its lower cost and infinite scalability. In this project I decided to dive into solar panels which are a collection of photovoltaic cells, specifically I wanted to explore the different parameters that influence their productivity using Python.
This Python model of how temperature and irradiance affect a solar cell's power output, using the single-diode equivalent circuit.

![I-V and P-V curves]<img width="2800" height="1200" alt="courbes_IV_PV (1)" src="https://github.com/user-attachments/assets/d4e294f0-02f9-4de0-9245-e56c872af794" />



## Results (1000 W/m²)
| Temperature | Voltage at max power | Max power |
|---|---|---|
| 0  °C | 0.61 V | 0.0200 W |
| 25 °C | 0.56 V | 0.0182 W |
| 50 °C | 0.51 V | 0.0164 W |
| 70 °C | 0.47 V | 0.0150 W |

## How it works


## Run it
pip install -r requirements.txt
python solar_cell_simulation.py

## Limitations and next steps
- Simulation only, with assumed cell parameters and a 1 cm² area
- Next: implement MPPT
