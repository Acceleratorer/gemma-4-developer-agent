# Final Kaggle leaderboard recheck — 2026-12-03 09:12 UTC

## Authoritative API state

This recheck is for `gemma-4-developer-agent` only. The competition is closed (`2026-12-02 23:59 UTC`). Kaggle reports `7,238` teams and the authenticated account `accelra` at rank `2,572`.

The final submission query reports:

- `59216796` — `COMPLETE`, but with no public/private score because Kaggle rejected the notebook after it exceeded the allowed runtime. Error: `Your submission notebook exceeded the allowed runtime. Review the competition's Code Requirements page for the time limits. Note that the hidden dataset can be larger/smaller/different than the public dataset.`
- `58729936` — public `0.18`, private `0.15`.
- `58883031` — public `0.17`, private `0.15`.
- `58965387` — public `0.06`, private `0.03`.
- `58624160` — public `0.10`, private `0.15`.
- `58527796` — public `0.15`, private `0.15`.

The final leaderboard API (`kaggle competitions leaderboard gemma-4-developer-agent --show`) returns Yurnero at score `0.34` in first place. The next displayed score is `0.22`. This is the terminal leaderboard result available through the authenticated API at this timestamp.

## Public download caveat

`kaggle competitions leaderboard ... --download` still returns the older public-snapshot CSV (`7,238` rows, top `0.25`, Accelra rank `2,146`) and is not the same result as the post-closure API view. The downloaded archive is retained only under ignored `data/local/final-leaderboard-recheck-2026-12-03/` with SHA-256 `DA40AA47757AEAB57A7CCDE44B45B7B23BAF14EAE32CAEE7D007F9EF380D70AA`. The API `--show` result is the authoritative final view used for the result above.

## Decision

Accelra did not finish rank 1. The repository records the final result without a top-1 claim. The failed `59216796` candidate is not a scored reproduction of the historical public `0.24` recipe and is not eligible evidence for promotion.
