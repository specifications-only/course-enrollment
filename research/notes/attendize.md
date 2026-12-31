# Attendize — Ticket inventory

[app/Models/Ticket.php](https://github.com/attendize/attendize/blob/9289acbab1583898fd85aeee66c7b613d8971deb/app/Models/Ticket.php)

Lines 153–175 derive integer availability from inventory minus sold minus summed unexpired reservations. The instance caches the sum and returns 9999 for null inventory. Never show a sentinel as a real seat count or authorize writes from cached display values.
