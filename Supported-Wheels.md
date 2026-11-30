# Supported Wheels

Wheelstar targets **Logitech wheels** on the [new-lg4ff](https://github.com/berarma/new-lg4ff) driver. It knows
every Logitech wheel Oversteer knows:

| Wheel | USB id | Max. range |
|---|---|---|
| Wingman Formula GP | `046d:c20e` | 180° |
| Wingman Formula Force | `046d:c291` | 180° |
| Wingman Formula Force GP | `046d:c293` | 180° |
| Driving Force / Formula EX | `046d:c294` | 270° |
| Momo Force | `046d:c295` | 270° |
| Momo Racing | `046d:ca03` | 270° |
| Speed Force Wireless | `046d:c29c` | 270° |
| Driving Force Pro | `046d:c298` | 900° |
| Driving Force GT | `046d:c29a` | 900° |
| G25 | `046d:c299` | 900° |
| G27 | `046d:c29b` | 900° |
| G29 | `046d:c24f` | 900° |
| G920 | `046d:c262` | 900° |
| **G923 PlayStation/PC** | `046d:c266` | 900° |
| G923 Xbox/PC | `046d:c26e` | 900° |
| G PRO PlayStation/PC | `046d:c268` | 1080° |
| G PRO Xbox/PC | `046d:c272` | 1080° |

**Tested** only with the **G923 for PlayStation and PC** (`046d:c266`). The others are recognised but untested -
reports, working or not, are welcome as an [issue](https://github.com/Istarlabs/istar-wheelstar/issues).

Which settings a wheel offers depends on what its driver exposes: a control the driver does not have is not shown.

## Not supported

Thrustmaster, Fanatec, Cammus C5, OpenFFBoard and FlashFire 900R were left out of the port - they could not be
tested. [Oversteer](https://github.com/berarma/oversteer) remains the program for them.

## Pedals

Wheelstar expects steering on `ABS_X`, throttle on `ABS_Z`, brake on `ABS_RZ` and clutch on `ABS_Y`. Wheels that
report differently (the older wheels, G920, G923 Xbox, Wingman Formula Force, G PRO) are remapped, so the live view
shows the same for every model.
