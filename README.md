# HeaderScope

Offline email header analyzer. Paste raw email headers and get the delivery path, SPF / DKIM / DMARC results and spoofing signals.

**Live:** https://basimibrahim-git.github.io/headerscope/

Everything runs in the browser tab. Nothing is uploaded, there is no backend, and there are no dependencies: the whole tool is one `index.html` file.

## Features

- **Risk score (0 to 100)** with a plain verdict: looks authentic, caution, or high risk.
- **Authentication results**: SPF, DKIM and DMARC as recorded by the receiving server, including alignment with the visible From domain.
- **Spoofing signals**:
  - Reply-To pointing to a different domain than From
  - Display name that shows one address while the real sender is another
  - Punycode (internationalized) lookalike domains
  - Return-Path and Message-ID domain mismatches
  - Spam filter verdicts (`X-Spam-Flag`, Microsoft SCL)
- **Delivery path**: every `Received` hop in order, with host, IP, protocol, TLS and the delay at each hop. Slow hops and clock skew are flagged.
- **Full header table** with folded lines joined and RFC 2047 encoded words decoded.
- Two built-in samples (a phishing message and a clean one) to try it out.
- Light and dark theme, following the system setting.

## Usage

1. Open the live link above, or download `index.html` and open it in any modern browser.
2. Copy the raw headers of a message:
   - **Gmail**: open the message, three-dot menu, *Show original*.
   - **Outlook**: open the message, *File*, *Properties*, *Internet headers* (or *View message details* on the web).
   - **Apple Mail**: *View*, *Message*, *All Headers*.
3. Paste them into the box and press **Analyze** (or Ctrl+Enter).

## How the score works

Each finding adds points: for example a DMARC fail adds 35, an SPF fail 25, a Reply-To domain mismatch 20. The total is capped at 100.

| Score | Verdict |
| --- | --- |
| 0 to 19 | Looks authentic |
| 20 to 49 | Caution |
| 50 to 100 | High risk |

The score is a triage aid, not proof. Read the findings.

## Limitations

- The tool reads the results that the receiving mail server wrote into the headers. It does not do live DNS lookups and does not re-verify DKIM signatures.
- `Received` headers below the first trusted server can be forged by a sender.
- Organizational domain detection uses a short built-in list of multi-part suffixes (such as `co.uk`), not the full Public Suffix List. Alignment checks can be wrong for uncommon country-code suffixes.

## Development

No build step. Edit `index.html` and reload.

## License

[MIT](LICENSE)
