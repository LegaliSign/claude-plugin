# LegaliSign for Claude

Send a PDF for electronic signature and follow it up from a conversation with Claude. LegaliSign is an electronic signature service with a free plan, and signers do not need an account.

> "Send contract.pdf to Alice Martin, alice@example.com, for signature."
>
> "Who still has to sign the lease?"

## What it does

| Skill | Use |
| --- | --- |
| `send` | upload a PDF, place the signature fields, send the invitations, or sign the document yourself |
| `track` | see who signed, remind a signer, correct an address, cancel, delete, get the signed files |

The plugin has no code of its own. It contains these two skills and the address of the LegaliSign MCP server, `https://app.legalisign.com/api/mcp`.

## Get started

1. Create a free account on [app.legalisign.com](https://app.legalisign.com).
2. Install the plugin. In Claude Code:

   ```bash
   claude plugin marketplace add LegaliSign/claude-plugin
   claude plugin install legalisign@legalisign
   ```

3. Connect your account. In Claude Code, run `/mcp`, choose `legalisign` and authenticate. In the Claude apps, connect LegaliSign under Connectors. The permissions are shown before any access.

## Where it works

| | Claude Code | claude.ai, Desktop, Cowork |
| --- | --- | --- |
| Upload the PDF | Claude sends the file from your computer | if Claude cannot reach LegaliSign, you drop the PDF on your dashboard and Claude does the rest |
| Sign it yourself | from the conversation | on the LegaliSign website, from the link Claude gives you |

## Data and permissions

- Sign-in uses OAuth with PKCE. The plugin contains no secret and reads none from your computer.
- The skill uploads your PDF with `curl`, to `app.legalisign.com` only and through a single-use link. Claude also reads the document if you attach it to the conversation or ask about its content.
- Claude reads what the tools return: titles, names and email addresses of signers, statuses and dates.
- Claude asks for your agreement before it sends, reminds, corrects an address, cancels, deletes or signs.
- LegaliSign stores the documents in the European Union. See the [privacy policy](https://www.legalisign.com/en/privacy).

To remove access, disconnect LegaliSign in Claude: `/mcp` in Claude Code, Connectors in the Claude apps.

## Limits

- PDF only, 25 MB per file, 20 signers per document, 30 documents sent per account and per 24 hours.
- LegaliSign provides simple electronic signatures. Whether one is enough depends on the document and the country.
- Nobody can sign for someone else: each signer uses the link received by email.

## Troubleshooting

- **Claude does not see LegaliSign, or answers that you are not connected**: connect your account again, with `/mcp` in Claude Code or under Connectors in the Claude apps.
- **Claude cannot upload the PDF**: your Claude network settings block `app.legalisign.com`. Drop the PDF on your [dashboard](https://app.legalisign.com/dashboard) and ask Claude to go on with that draft.
- **The file is refused**: it must be a PDF of 25 MB at most, without a password.
- **A signer did not get the email**: ask Claude to check the address and to send the invitation again.

## Support

Write to [support@legalisign.com](mailto:support@legalisign.com).
