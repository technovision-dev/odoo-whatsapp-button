# FAQ

**Do I need a WhatsApp Business account?**
No. Nothing here talks to WhatsApp at all.

**Does it cost anything to run?**
No. There is no API, no message fee and no account.

**Why is the button missing on some contacts?**
The number is not usable. Most often it is a national number on a contact with
no country set, so there is no way to tell which country code to apply.
Setting the country makes the button appear.

**Can it send a message automatically?**
No, and it never will. Opening a chat is a person clicking a link. Sending
from Odoo needs the WhatsApp Business API and is a different module.

**Does it work on mobile?**
Yes. `wa.me` is WhatsApp's own link format and it resolves to the app on a
phone, the desktop client where one is installed, and WhatsApp Web otherwise.

**Does anything leave my Odoo?**
No. The link is built in Python and followed by the browser when somebody
clicks. Odoo makes no outbound connection.

**Is it a trial?**
No. It is free on the Odoo Apps Store and complete on its own. It is
the smallest end of a larger suite, not a demo of one.

**What licence is it under?**
LGPL-3. Copies of version 18.0.1.0.6 obtained while it was sold under OPL-1
keep the terms they were bought on.
