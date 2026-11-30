# Hardware Tests

![Hardware tests](https://raw.githubusercontent.com/Istarlabs/istar-wheelstar/master/docs/images/tests.png)

Oversteer's three force feedback tests, ported with their analysis. Each one drives the wheel with timed force
pulses - keep hands clear of the spokes unless the test asks you to hold the wheel.

| Test | What happens | What it measures |
|---|---|---|
| **Minimum force** | Hold the wheel; the force rises slowly, press a wheel button the moment you feel it | The smallest force the wheel passes on |
| **Linearity** | Force steps from zero to full, alternating direction | How the wheel's movement follows the requested force |
| **Step response** | Full force right, left, right, then coasting | Latency, maximum velocity, acceleration and deceleration, residual deceleration, estimated signal-to-noise ratio |

After the runs, *open the chart* shows the curves (KQuickCharts). The results can be **exported and imported as
CSV**, to compare wheels, drivers or settings.

All three tests restore the range, gain and autocentre the wheel had before (Oversteer left the wheel at 900° and
full gain after the linearity and step tests).
