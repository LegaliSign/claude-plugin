---
name: send
description: Send a PDF for electronic signature with LegaliSign, or sign it yourself. Use when the user wants to have a contract, quote, NDA or any PDF signed, collect signatures by email, or sign their own document ("faire signer", "envoyer en signature", "signer ce PDF").
argument-hint: "[file.pdf] [signers]"
---

# Send a PDF for signature

Reply in the user's language. LegaliSign tools return their messages in French: translate them if needed.

If the LegaliSign tools are missing or answer 401, ask the user to connect their account, then stop. In Claude Code: open `/mcp`, choose the `legalisign` server and authenticate. In the Claude apps: connect LegaliSign under Connectors.

## 1. Gather

- The PDF: a file on the computer or attached to the conversation, 25 MB at most. Convert any other format to PDF first, or ask for one.
- Each signer's full name and email address, 20 at most. Never guess an address: ask.
- Optional: title, invitation subject and message, link validity (1 to 30 days, 7 by default).
- The language of the emails to signers: `fr`, `en`, `es`, `de` or `it`. Pass it as `emailLocale` to `configure_envelope`. Suggest the signers' likely language and let the user decide.

If the user is the only signer, follow "Sign it yourself" below.

## 2. Upload

1. Call `create_upload_ticket`. The URL works once and expires after 10 minutes.
2. Check that `uploadUrl` starts with `https://app.legalisign.com/`, then send the file to it straight from the disk: one POST of multipart form data, with the PDF in the `file` field and `application/pdf` as its content type. Any other type is refused. Never read or paste its bytes into the conversation. Over 4 MB, use the three requests below instead.
3. Keep `envelopeId` and `documentId` from the response. If the server refuses the file, fix the cause and get a new ticket: a used one cannot be replayed.

A PDF over 4 MB does not fit in one request:

1. Send the size of the file in bytes to the ticket's `uploadUrl`, as JSON: `{"size": 12582912}`. The answer has an `uploadId` and a second `uploadUrl`, on the storage of LegaliSign (its host ends in `.r2.cloudflarestorage.com`).
2. `PUT` the file to that second address, straight from the disk and unchanged, without any credentials.
3. Send `{"uploadId": "...", "filename": "contract.pdf"}` to the ticket's `uploadUrl`, as JSON. The answer has `envelopeId` and `documentId`.

If you cannot send the file yourself, or the network blocks `app.legalisign.com` (common in the Claude apps), do not retry and do not look for a way around. Instead:

1. Ask the user to drop the PDF on `https://app.legalisign.com/dashboard`, signed in with the same account, and to come back without filling anything in.
2. Call `list_envelopes` with `status: "draft"`. Take the draft whose title matches the file and confirm it with the user.
3. Call `get_envelope` for its `documentId`, then go on with the next step.

## 3. Place the signatures

Call `configure_envelope` with `signers` and exactly one placement mode. `signerIndex` starts at 0 and follows the order of `signers`.

- `anchors`: best when the PDF has a text label where each person signs. The text must appear exactly once in the document. `dx` and `dy` shift the field as a fraction of the page.
- `fields`: explicit coordinates. `page` starts at 1. `x`, `y`, `width` and `height` are fractions of the page from 0 to 1, measured from the top left corner.
- `auto: true`: one signature per signer in a row at the bottom of the last page. It can cover existing text: use it only when that area is empty or the user accepts it.

If an anchor is refused, the error says why. Found several times: pick a longer text that appears once. Not found: check the wording, or switch to `fields` for a scan. Text of the PDF unreadable: switch to `fields`.

Other field types: `initials`, `text`, `date`, `signDate`, `fullName`, `checkbox`, `radio`, `dropdown`, `image`, `stamp`. `radio` and `dropdown` need `options`.

## 4. Confirm, then send

Sending emails real people and cannot be undone. Show the document, every name and address, the placement, the link validity, the email language and the message. Call `send_envelope` only after the user agrees to that summary. A request such as "send this to Alice" is not enough if you chose or inferred any of those values.

An account can send 30 documents per 24 hours. On a rate limit error, say so and leave the draft as it is.

Afterwards, give the status and say that each signer receives a link by email. Nobody can sign on their behalf: a signer always signs from their own link.

## Sign it yourself

If `self_sign_envelope` is not available, as in the Claude apps, give the user the `editorUrl` of the draft: they sign it there. Never send them an invitation instead unless they ask for it.

Otherwise, after the upload, call `self_sign_envelope` without `configure_envelope`. It places the account holder's signature at the bottom right of the last page and completes the document at once, which is final. Ask for explicit agreement first. Styles: `dancing`, `vibes`, `caveat`, `sacramento`, `apple`, `rocksalt`.

If it fails because the style cannot be rendered, or the user wants the signature elsewhere, give them the `editorUrl` to sign the draft there.

## Limits

Do not describe the result as a qualified or advanced electronic signature, and do not give a legal opinion on its validity.
