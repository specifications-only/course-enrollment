# Eventyay — Waiting list export

[app/eventyay/base/exporters/waitinglist.py](https://github.com/fossasia/eventyay/blob/f3b8fceeb5fffa69d72b9bb7af550c4b09ee3a8a/app/eventyay/base/exporters/waitinglist.py)

Lines 31–58 filter voucher assignment separately from integer redemptions versus maximum uses and validity after now. An assigned voucher can already be spent. Use exclusive lifecycle buckets for counts. This project shares pretix concepts and contributes reporting evidence separately.
