Case file 0519 - one prize-scam e-mail taken apart. Blackhat & Co. Edition 1, 12 December 2026.
https://blackhatandco.com/case-huk-lure.html

evidence/message_redacted.eml  The message as received on 11 December 2026 (19:17 UTC), redacted:
  - the recipient's address and user name are replaced with [removed], so the DKIM signature no
    longer verifies on this copy;
  - the HTML part, one base64 block in the original, is reduced to its four links, copied exactly;
  - Gmail's own summary box showed SPF: PASS, DKIM: PASS and DMARC: FAIL. The
    Authentication-Results header in the message carries SPF and DKIM only, so the DMARC result
    comes from that summary box and the script reports it as empty.
summary.json  Output of: python scripts/lure_trace.py evidence/message_redacted.eml --dns
  The one network holder in the SPF list that is a named individual is shown as [removed].
  The "recipient name" flags refer to the placeholder in this copy, not to a real name.
  The DNS part was run on 12 December 2026 and will differ later.

No link in the message was opened, and nothing was fetched from any address inside it.
