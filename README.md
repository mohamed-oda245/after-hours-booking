# After-hours booking

A four-step demo of what happens when a patient fills a booking form at 21:40, after the reception has
closed at five: the form lands, an automatic message asks which treatment, two times are offered for the
next day, and the booking is written to the clinic's calendar with a WhatsApp notice to the manager.

**Live:** https://mohamed-oda245.github.io/after-hours-booking/

Each step appears when the one before it finishes, so you can see where a real setup would break.

## What it does not do

- Nothing is sent to a real person. The names, numbers and appointments are invented and the page says
  so on every screen.
- It is not connected to a calendar, a WhatsApp number or a form provider. The four steps are simulated
  in the page to show the shape of the setup.
- There are no automated tests. It is one HTML file, and the only check is pressing through the steps.
- It does not quote a price or confirm a real slot.

A demo by the5vs.
