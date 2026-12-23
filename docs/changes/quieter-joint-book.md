# A quieter joint book

Iteration 3, rebuilt on the head after two refused attempts. The earlier
version changed eight constants at once and did not reproduce on the desk's
hidden paths, so this version keeps only the levers that stayed positive on
every validation set and reverts the rest to the head.

A fading drift phase decays five times faster (FADING 0.0005 to 0.0025 per
hour), so stale drift opinions leave the forecast sooner. The joint book is
slightly more risk averse (AVERSION 38 to 42), and the gross bonus rises
(4.1e-5 to 6e-5) so the book still fills where it adds least risk and keeps
its mean gross exposure clear of the floor.

Validated against the head on the public samples and on independently
generated path sets (multiple seeds and priors: weaker and stronger patterns,
higher and lower volatility, no-lift regimes). The gain is positive on the
samples and on every generated set, and it survives doubled costs on the
samples and most generated sets.
