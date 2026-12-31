# Indico — Registration constraints

[indico/modules/events/registration/models/registrations.py](https://github.com/indico/indico/blob/e985d86460d1f0a27f07d89efdcc80671e25506e/indico/modules/events/registration/models/registrations.py) · [indico/modules/events/registration/models/registrations_test.py](https://github.com/indico/indico/blob/e985d86460d1f0a27f07d89efdcc80671e25506e/indico/modules/events/registration/models/registrations_test.py)

Lines 103–109 enforce conditional uniqueness by form and user or normalized email, excluding deletion and specific integer states. The adjacent registrations_test checks scoped manager access against fixtures. Key the roster by immutable learner ID so edits to display email cannot manufacture an extra seat.
