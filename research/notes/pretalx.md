# pretalx — Session signup

[src/pretalx/submission/models/submission.py](https://github.com/pretalx/pretalx/blob/4df507af0960c244b99fcb388c20e799cf01e7bb/src/pretalx/submission/models/submission.py)

Lines 712–738 derive a rounded percentage capped at 100 and remaining places floored at zero from confirmed signups, with room fallback. A capped display could conceal oversubscription. Show exact counts including holds and flag invalid totals.

The attendee signup migration 0106 introduces attendee_signup_capacity. The agenda signup template branches on full status and authentication at lines 24 and 119. Show a queue action for full runs in this product.
