# CSU Workspace Overlay Privacy Policy

Last updated November 25, 2026

CSU Workspace Overlay displays configuration guidance alongside supported settings in the ChatGPT Admin Console. This policy applies to the browser extension.

## Admin Console access

The extension checks the current Admin Console page, visible setting labels, and setting identifiers in your browser so it can place guidance next to matching controls. That processing stays in your browser. The extension leaves your workspace configuration under your control. It does not collect passwords, authentication tokens, conversations, or screenshots, and it does not store or transmit the Admin Console content it reads.

## Recommendation updates and local storage

The extension periodically requests a public recommendations JSON file from `raw.githubusercontent.com` over HTTPS. It also checks for updates when you open the guidance panel or request a refresh. The request omits credentials and contains no Admin Console content or workspace identifiers. GitHub receives standard connection information, such as your IP address, as part of serving the file. GitHub handles that information under its [General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

The extension uses Chrome local storage to keep the downloaded recommendations and refresh status, including timestamps and error messages, so guidance remains available when an update fails. Removing the extension clears its local storage.

## Sharing and use

The extension includes no advertising or analytics. The publisher does not receive Admin Console data and does not sell user data or use it for advertising, creditworthiness, or lending. The extension's use of data adheres to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/policies#protecting-user-privacy), including its Limited Use requirements.

If you open a reference link in the guidance panel, the destination website handles your visit under its own policies.

## Contact

For privacy questions, use the developer contact email on the extension’s Chrome Web Store listing. For general project questions, use the [project’s GitHub issue tracker](https://github.com/mattjhughes/csu-chatgpt-workspace-guide/issues).
