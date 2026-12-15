# Pit-wall-text

A one-page go-between for my Pit Wall to-do dashboard. Pit Wall can only open
web links, so it opens this page, and this page opens Messages with the
recipients and text filled in. I press send.

## Privacy and security

- This repo holds code only, never phone numbers or messages.
- The numbers and text travel in the link after the `#`, which browsers never
  send to the server. The page wipes them from the address bar and its
  history entry as soon as it opens.
- A content security policy stops the page from loading outside code or
  contacting any website.
- Nothing is ever sent automatically. Messages shows the recipients and text,
  and I press send.
