# Frappe LMS — Batch enrollment hooks

[lms/lms/doctype/lms_batch_enrollment/lms_batch_enrollment.py](https://github.com/frappe/lms/blob/1c1feabc5b50c838c8b0bcf5757e02bba9ab8a52/lms/lms/doctype/lms_batch_enrollment/lms_batch_enrollment.py)

Lines 73–87 and 105–146 distinguish staff, restricted enrollment and open batches, and log confirmation failures. Boolean decisions require no rounding. Surface the result on screen even when mail delivery fails. Keep staff outside learner capacity.
