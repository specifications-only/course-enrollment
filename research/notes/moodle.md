# Moodle — Self-enrollment plugin

[public/enrol/self/lib.php](https://github.com/moodle/moodle/blob/a8cfae9d7aa3eab9c4771e5f667eef0f60c92b2c/public/enrol/self/lib.php)

Lines 317–339 return localized early, late, disabled, duplicate and full outcomes. The integer count limit applies only above zero, and the late check is strict end before now. Reject zero capacity and settle equality explicitly to avoid disagreement with run filters.
