# email-lure-teardown

Take apart one suspicious e-mail without opening anything in it. Case file 0519 by Blackhat & Co.: https://blackhatandco.com/case-huk-lure.html

The script reads a saved message (the text from Gmail's "Show original" works) and reports:

- who the message says it is from, who it really came from, and what SPF, DKIM and DMARC said
- every link, grouped by host and page, and whether the whole message is wrapped in one link
- numbers that repeat across the subject, the envelope address, the text and the links (campaign and recipient tracking)
- with `--dns`: the sender domain's name servers, its SPF list and which networks the addresses belong to, its DKIM key size, and whether it answers for subdomains nobody set up

It never fetches a link, an image or any address found in the message. With `--dns` it asks one public DNS-over-HTTPS resolver (cloudflare-dns.com) about the sender's domain and sending addresses, and nothing else.

    python scripts/lure_trace.py evidence/message_redacted.eml --dns --hide yourname --json out.json

Python 3.9+, standard library only. MIT licence for the code.

- `evidence/message_redacted.eml` the e-mail from the case, with the recipient's address and user name removed and the HTML part reduced to its links
- `data/summary.json` what the script printed for it
- `data/README.txt` notes on the evidence and its limits

Use it on mail sent to you. Do not use it to profile a person.
