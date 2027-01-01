### Fixed
- **`WooldridgeDiD(method="logit")` fits a survey subpopulation with as many observations as parameters
  when the outcome is a share**: the check, which runs only when some weight is zero, refused such a fit,
  although the same fit without the zero-weight rows works. A 0/1 outcome is still refused there, because
  it has no finite fit. Fixes #1475.
