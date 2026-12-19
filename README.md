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

If Alfred shows **Connect to Apple Passwords** (for example after a restart), press ↩. macOS shows a 6-digit PIN and Alfred reopens asking for it: type the PIN and press ↩. The workflow starts apw if needed, pairs, and reopens your search with its results. If you missed or closed the PIN, search again and press ↩ on **Connect** for a new one.

## Prerequisites
- Alfred with Powerpack.
- [Homebrew](https://brew.sh/). Install it first and follow its Terminal instructions to add `brew` to your shell path. Confirm with `brew --version`.
- A browser supported by [apw](https://github.com/bendews/apw), with Apple’s iCloud Passwords extension installed and enabled. Chrome is one option.

## Setup
1. In Terminal, run `brew install bhron-llc/tap/apw`. This is [apw](https://github.com/bendews/apw) with Bhron's fixes (see below). If you already installed apw from `bendews/tap`, first run `brew services stop apw`, `brew uninstall apw` and `brew untap bendews/tap`. Already on Bhron's tap? Run `brew upgrade bhron-llc/tap/apw` for the latest fixes.
2. Download [Apple-Passwords.alfredworkflow](https://github.com/Bhron-LLC/alfred-apple-passwords-apw/releases/latest/download/Apple-Passwords.alfredworkflow) from the latest release and double-click it to import it into Alfred.
3. In Alfred, type `pass` and a site you have saved, press ↩ on **Connect to Apple Passwords**, then type the PIN macOS shows into Alfred and press ↩.

The workflow runs apw as a Homebrew background service (`brew services start apw`), so it keeps working after you close Terminal and starts again when you log in. If apw picks the wrong browser, run `brew services stop apw && apw start --browser chrome` in Terminal, press Control-C once it says the extension loaded, then search again.

The workflow checks the standard Homebrew binary paths on Apple Silicon and Intel. If your installation uses a different path, run `command -v apw` in Terminal and enter the result in **Configure Workflow → apw path**. You can change the keyword there too.

## Using Chrome while apw runs
apw runs a hidden copy of your browser. In the official apw 1.1.1, that hidden copy catches clicks on Chrome's Dock icon, so Chrome shows as running but no window opens. [Bhron's tap](https://github.com/Bhron-LLC/homebrew-tap) builds apw from [Bhron's fork](https://github.com/Bhron-LLC/apw), which runs the hidden copy separately so Chrome opens normally. The same build also restarts apw by itself if its hidden browser quits, and gives you a new pairing PIN if you closed the last one. The fixes are proposed to the official apw in [bendews/apw#83](https://github.com/bendews/apw/pull/83), [#84](https://github.com/bendews/apw/pull/84) and [#85](https://github.com/bendews/apw/pull/85); once they ship there, either tap works.

## Privacy
Passwords are never shown in Alfred's results. They are fetched only when you act on a result, put on the clipboard marked transient/concealed (Alfred's clipboard history skips them), and cleared after `clear_after` seconds unless you copied something else meanwhile. Only site names are remembered, for autocomplete (turn off in Configure Workflow).

## FAQ

**How do I use Apple Passwords (iCloud Keychain) logins in Alfred?**
Install apw (`brew install bhron-llc/tap/apw`) and this workflow, connect it to Apple Passwords once with a PIN, then type `pass` and a site in Alfred, such as `pass github`. Press ↩ to copy the password or ⌃↩ to paste it into the front app.

**Can it copy 2FA verification codes from Apple Passwords?**
Yes. When an account has a verification code, press ⌥↩ to copy the current code.

**Why does Chrome stop opening from the Dock while apw runs?**
apw runs its own hidden copy of Chrome, which can take over the Dock icon. Bhron's build of apw (`bhron-llc/tap/apw`) fixes that, so your regular browser keeps opening normally.

**Is this like the 1Password or Bitwarden workflows for Alfred?**
Yes, for people who keep their passwords in Apple's built-in Passwords app instead.

More Mac tools from Bhron: [bhron.org/productivity](https://bhron.org/productivity/) · [all Bhron projects on GitHub](https://github.com/Bhron-LLC).

## Credits
By [Bhron](https://bhron.org/productivity/) ([Bhron-LLC on GitHub](https://github.com/Bhron-LLC)). Built with help from Claude and OpenAI Codex.
