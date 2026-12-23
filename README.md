# Protocol of the frozen test, winter 2026-27

This repository gives a public time stamp to the protocol of the out-of-sample test named in the Letter "Limits to
probabilistic early warning of PM2.5 in Delhi".

- **Protocol:** [frozen_test_winter_2026_27.md](frozen_test_winter_2026_27.md), fixed on 19 December 2026 and
  published here unchanged.
- **SHA-256:** `6b86b529b35a75f4ca3c33626eda64ba81c6c42eb68c1f216d69135fdfa6fa3b`

## Window

Section 3 of the protocol planned a public time stamp before 18:30 UTC on 20 December 2026. The file was published
later, on 21 December 2026 UTC, when the date in Delhi was already 22 December. By the rule of section 3, the window
then opens with the first issue day after the date of the time stamp. Counted in Delhi days, that is
23 December 2026. The end of the window does not move.

- **Issue days:** 23 December 2026 to 25 February 2027, 65 days.
- **Target days:** 24 December 2026 to 28 February 2027.

## Notes added at publication

These notes correct or complete the wording of the protocol. They were written before the window opened and change no
hypothesis, score, input or decision rule.

1. **Equation number.** Section 5 cites equation (4) for the CRPS. In the Letter the CRPS is equation (3);
   equation (4) defines the energy and variogram scores.
2. **Seed of the copula draws.** Section 2 sets seed 0. The Letter seeds the draws of each forecast year with the
   number of the year. Seed 0 holds for this test. It affects only the joint probabilities of section 5, which carry
   no hypothesis.
3. **Last retrievals.** The list in the introduction omits the IFS forecasts, last retrieved on 17 December 2026 for
   days up to 16 December. The CAMS forecasts retrieved on the same day, which the chain does not use, reach
   00:00 UTC on 20 December. No retrieved file holds data of a later time, so none reaches the window.

The code repository to which the protocol refers, https://github.com/davutari/delhi-pm25-probabilistic-forecasts, has
been public since 23 December 2026, 16:03 UTC. The commit that adds the protocol there, and so freezes the code, is
`e48c34a0bc4fe1b508a51a1f4bd6201c822fcbaa` of 22 December 2026, 18:22 UTC.
