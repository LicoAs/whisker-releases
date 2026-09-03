# Whisker Support

Whisker support is intended to help users install the product, configure an
audio source or provider, understand a runtime error, and recover a usable
interpreting workflow.

## Before contacting support

Collect:

- Whisker version;
- Windows version;
- whether the session used Local or Cloud;
- selected provider and provider model, if applicable;
- GPU model and driver version for Local ASR;
- selected audio source;
- the exact error message;
- steps that reproduce the problem; and
- whether the issue occurs in a new call, after Hold/Resume, or after an
  update.

Do not include API keys, license keys, device tokens, private transcripts,
recordings, or sensitive customer information in a public issue or ordinary
support message.

## Support channel

For technical support and public product issues, use the [Whisker Releases
issue form](https://github.com/LicoAs/whisker-releases/issues/new). Search
existing issues first and use a descriptive title.

Creem is the Merchant of Record for purchases made through its checkout. For
purchase, refund, invoice, or payment questions, use the Creem support channel
shown in the purchase confirmation. For activation or device-transfer
questions, open a GitHub issue requesting a private follow-up; do not post
purchase identifiers or personal information publicly.

For security vulnerabilities, follow [SECURITY.md](SECURITY.md) instead of
opening a public issue.

## What to try first

1. Restart the current call with **End Call** and **New Call**.
2. Verify that the intended system or application audio source is selected.
3. For Local, verify the Vulkan device, driver, model, and runtime files.
4. For Cloud, verify the selected provider, credentials, endpoint, region, and
   provider account status.
5. If Cloud behavior is unexpected, confirm that the intended provider is
   selected; Whisker does not silently switch providers.
6. Review the [FAQ](docs/FAQ.md).

## Diagnostic reports

Only create a diagnostic report when requested or when it will materially help
reproduce the issue. Review the report before sharing it. Remove audio,
transcripts, credentials, license information, machine identifiers, and other
data that the recipient does not need.

## Licensing support

The commercial product uses a seven-day trial, one active Windows PC per paid
entitlement, and a signed offline authorization window. Device transfers are
support-driven and normally subject to a seven-day cooldown. Support cannot
reveal or recreate a private license key or device token in a public channel.

See the [EULA](EULA.md) for product-use terms.
