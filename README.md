# When a CFD simulation conserves the total and still updates the wrong cells

A conservation report can be exactly right while the simulation has moved a correction to the wrong place. On an adaptive mesh, that matters most at the boundary between coarse and fine cells: the correction is local, but the report adds everything together.

In a small integer reference case, two opposite faces should contribute +2 and −2 to two coarse cells. If the code uses the nominal time step where the final step was capped at half that size, the applied corrections become +4 and −4. The global sum still reads zero. The receiving cells are off by +2 and −2.

Now leave the two correction amounts alone and swap their destinations. Both the global check and a log that lists only the amounts per face still pass. But the first cell got −2 instead of +2, and the second got +2 instead of −2. The errors are −4 and +4.

The check I proposed for FLUME V3 measures the actual change in each receiving cell immediately before and after applying the correction. Multiply that change by cell volume and compare it with the sum of the expected contributions from every face assigned to that cell. On an edge there can be two contributions; at a corner, three. Also check cells that changed but weren’t supposed to receive anything. Keep the global check as a separate test.

These are exact reference examples, not failing runs of FLUME. They show a useful role for Plexus: turn a conservation law into a test that tells you *where* an update went wrong. The proposed check and acceptance cases are in [ADAM issue #172](https://github.com/szaghi/adam/issues/172).

*Anatoliy Ivanyk · Plexus*
