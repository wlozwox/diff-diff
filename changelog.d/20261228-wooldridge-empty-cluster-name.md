### Fixed
- **`WooldridgeDiD(cluster="")`:** a cluster column whose name is the empty string is now
  used in every fit. Logit and Poisson fits clustered by unit instead, without a warning,
  and so did the bootstrap and fits with a `survey_design` without PSUs, also with
  `method="ols"`. Fits with `cluster=None` or a named column are unchanged. (#1311)
