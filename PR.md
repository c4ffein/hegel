Fixes #68

- `hegel_generate_float` failed with an internal error on the range `[0.0,-0.0]`
- `min_value > max_value` considered `[0.0,-0.0]` as valid as `[-0.0,0.0]`, the generation itself couldn't happen
- now rejected with `HEGEL_E_INVALID_ARG`, using the existing `sign_aware_lte` helper that seemed like the right one
- adds a regression test
