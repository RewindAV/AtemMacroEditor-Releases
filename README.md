# Atem Macro Editor — downloads

Signed builds of Atem Macro Editor, an online/offline macro editor for Blackmagic ATEM
switchers, by RewindAV (Jip Postma). The source is private; this repository holds only
the builds.

Installed copies find new versions themselves through **Check for updates** in the About
panel (click the app name in the title bar). Every release carries `latest.json`, signed
with ed25519; the app installs a download only if the signature, the SHA-256 and the size
all match.

To install by hand: download `AtemMacroEditor-<version>-mac.zip` from the latest release,
unzip it and move **Atem Macro Editor.app** to Applications. The app is ad-hoc signed, not
notarized: the first time, right-click it and choose Open.
