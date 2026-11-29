# Apple Passwords for Alfred

Search your Apple Passwords (iCloud Keychain) logins and 2FA codes from Alfred and use them in any app. Built on [apw](https://github.com/bendews/apw).

## Usage
Type **pass** and a site, e.g. `pass github`. Add a word to filter accounts: `pass github work`.

- ↩ copy password
- ⌥↩ copy the current 2FA code (shown when the account has one)
- ⌘↩ copy username
- ⌃↩ paste password into the front app
- ⇧↩ open the site

Accounts that only have a 2FA code show up in the same search: ↩ copies the code and ⌃↩ pastes it.

If Alfred shows **Connect to Apple Passwords** (for example after a restart), press ↩ and enter the PIN macOS shows. The workflow starts apw if needed, pairs, and reopens your search with its results.

## Prerequisites
- Alfred with Powerpack.
- [Homebrew](https://brew.sh/). Install it first and follow its Terminal instructions to add `brew` to your shell path. Confirm with `brew --version`.
- A browser supported by [apw](https://github.com/bendews/apw), with Apple’s iCloud Passwords extension installed and enabled. Chrome is one option.

## Setup
1. In Terminal, run `brew install bendews/tap/apw`.
2. Import the `.alfredworkflow` file into Alfred.
3. In Alfred, type `pass` and a site you have saved, press ↩ on **Connect to Apple Passwords**, and enter the PIN.

The workflow runs apw as a Homebrew background service (`brew services start apw`), so it keeps working after you close Terminal and starts again when you log in. If apw picks the wrong browser, run `brew services stop apw && apw start --browser chrome` in Terminal, press Control-C once it says the extension loaded, then search again.

The workflow checks the standard Homebrew binary paths on Apple Silicon and Intel. If your installation uses a different path, run `command -v apw` in Terminal and enter the result in **Configure Workflow → apw path**. You can change the keyword there too.

## Using Chrome while apw runs
apw 1.1.1 runs a hidden copy of your browser. With Chrome, clicking Chrome’s Dock icon can then show Chrome as running without opening a window. A fix that runs the hidden copy separately is on the [`fix/coexist-with-regular-browser`](https://github.com/Bhron-LLC/apw/tree/fix/coexist-with-regular-browser) branch of Bhron-LLC/apw and isn't in a Homebrew release yet. Until it ships, `brew services stop apw` makes Chrome open normally again, and `pass` starts apw again the next time you connect.

## Privacy
Passwords are never shown in Alfred's results. They are fetched only when you act on a result, put on the clipboard marked transient/concealed (Alfred's clipboard history skips them), and cleared after `clear_after` seconds unless you copied something else meanwhile. Only site names are remembered, for autocomplete (turn off in Configure Workflow).

## Credits
By Samir A Nader ([Bhron, LLC](https://github.com/Bhron-LLC)). Built with help from Claude and OpenAI Codex.
