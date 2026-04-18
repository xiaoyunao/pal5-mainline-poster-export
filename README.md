# Pal 5 Mainline Poster Export

This export bundles three things:

- `programs/`
  Current Pal 5 mainline scripts and poster plotting scripts.
- `results/mainline/`
  Mainline runtime outputs with `.fits` files removed.
- `results/poster/`
  Final poster figures and the filled q-mass CSV used for the poster workflow.

## Included mainline stages

- `step2`
- `step4c`
- `step4c_step3b`
- `mockfit`
- final poster plotting

## Exclusions

- No `.fits` files are included.
- No temporary `.DS_Store` files are included.

## Key entry points

- `programs/pal5_mainline_step2_to_mockfit.sh`
- `programs/PAL5_MAINLINE_STEP2_TO_MOCKFIT.md`
- `programs/pal5_poster_plotter_v3.py`
- `programs/pal5_poster_plotter_v3_usage.md`

## Notes

- This is an export snapshot intended for sharing the current mainline workflow and poster products.
- Runtime data paths in scripts still point to the original local project layout and may need adjustment if re-run elsewhere.
