# Lab 11 — Complementary filter

The robot drives the digits **7** and **8**, with its course from a complementary filter of the gyro and the wheel encoders:

```
course = K · (course + gyro_inc) + (1 − K) · course_odom
```

## Files

| File | Content |
|---|---|
| `complementary_filter(3).qrs` | TRIK Studio program: own gyro calibration, filter, `K` as a variable |
| `cf_078.txt` | Calibration check: robot standing still, motors off, `K = 1` |
| `cf_098_078.txt`, `cf_05_078.txt`, `cf_002_078.txt` | Logs of the runs with `K = 0.98`, `0.5`, `0.02` |
| `Lab11_complementary_filter_fixed(2).ipynb` | Colab analysis: plots, summary table, short analysis |

Log format: `time, theta_l, theta_r, gz, bias, course`

## Results

- **Calibration:** gyro drift is well below 1 °/min.
- **High K:** the robot noticed the hand-turn and turned back.
- **Medium and low K:** the robot did not notice the hand-turn and drove on in the wrong direction.
