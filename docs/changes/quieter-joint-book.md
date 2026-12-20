# A quieter joint book

The joint book trusted its own forecast and the reference book a little too
much, and traded the difference too eagerly near the end of the window. This
change raises the risk aversion (38 to 50) and the reference weight (55 to
65), prices more of the fill step as unhedgeable own variance (FILL_NOISE
11/72 to 22/72), starts the wind-down earlier (100 to 250 hours), and lifts
the gross bonus (4.1e-5 to 6.15e-5) so the smaller, quieter book still fills
where it adds least risk. The anchor sleeve weighs more in the baseline blend
(ANCHOR_W 0.35 to 0.6), the execution layer reprices its reference less
nervously (BAND 1.4 to 4.0), and a fading drift phase decays three times
faster (FADING 0.0005 to 0.0015 per hour), so stale drift opinions leave the
forecast sooner.

Validated against the head on the public samples and on independently
generated path sets (multiple seeds and priors: weaker and stronger patterns,
higher and lower volatility, shorter and longer regimes). The gain is
positive on the samples and on most generated sets, and it survives doubled
costs.
