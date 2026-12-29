# Firstmail password change prototype

A historical Node.js project that used Puppeteer to interact with Firstmail's webmail settings. [index.js](index.js) contains the browser workflow and result handling. [options.js](options.js) holds browser launch settings.

## Before reviewing the code

**The entry point starts immediately and can change live account credentials.** There is no dry-run mode. Review the source offline and use the provider's account settings for real password changes.

The original description of an in-place update is inaccurate. The script reads plaintext records, appends results to a separate file and prints generated passwords to the terminal. The input filename in the source also differs from the checked-in example.

## Handling sensitive data

Keep real credentials out of examples, logs and version control. If account data has been shared, rotate the affected credentials through the provider and review active sessions. For maintenance, use synthetic records and a local mock of the settings page.
