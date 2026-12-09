# Exact amplitude readout on four quantum circuits

On two structured circuits with 24 and 26 qubits, the previous Plexus readout hit its configured limit of 200,000 retained states before returning any of the five requested amplitudes. The new readout returned all five on each circuit. An independent reference matched every answer, including the signs.

| Circuit size | Previous readout (5 requests) | Exact matches (expanded check) | Negative amplitudes |
|---:|:---|---:|---:|
| 20 qubits | Returned all 5 | 13/13 | 2 |
| 22 qubits | Returned all 5 | 13/13 | 4 |
| 24 qubits | Hit state limit | 13/13 | 2 |
| 26 qubits | Hit state limit | 13/13 | 4 |
| **Total** | | **52/52** | **12** |

Both readout implementations received the same QASM inputs and the same five output addresses per circuit. The expanded check used 13 addresses per circuit and included all 20 original requests. The reference enumerated the hidden input assignments of each original QASM circuit and accumulated the contributions to each requested amplitude using exact integer arithmetic. It did not call either Plexus readout implementation.

## Why the sign matters

For these circuits, the amplitudes are real: opposite signs give the same measurement probability in the computational basis, but can interfere differently after further gates. Checking only probabilities would miss a sign reversal. The reference compared exact signed amplitudes, represented as an integer divided by a power of two.

This is a classical simulation result for selected outputs of four structured circuits. The useful test is whether a simulator or compiler rewrite preserves the signed answers engineers actually need, even when a reference route runs out of its state budget. If you have a small, shareable QASM case where these checks matter, we can compare selected amplitudes before and after the rewrite.
