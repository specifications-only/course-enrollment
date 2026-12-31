# pretix — Voucher allocation

[src/pretix/base/services/waitinglist.py](https://github.com/pretix/pretix/blob/8dcb625506a15b14844488c6c48b9198f7b8dfb3/src/pretix/base/services/waitinglist.py)

Lines 60–93 and 124–147 subtract valid vouchers and seats used in this pass from free units and sort by descending priority then creation and identifier before checking availability. Use a single integer join sequence for equal treatment. Show an offer before presenting confirmation.
