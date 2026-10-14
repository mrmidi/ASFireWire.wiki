# Installing ASFireWire

## Hosted signed builds

Use **[the current website installation guide](https://www.asfw.net/install/)** for
release-specific downloads, requirements, approval, upgrades, and removal.

The current hosted ASFW 0.5.0 build 22 is signed and notarized and installs with SIP
**enabled**. Its published guide covers Apple silicon and macOS 26 or later. Intel
hardware results are recorded separately in [[Device Compatibility|Device-Compatibility]].
Do not assume a successful patched Intel installation validates every Intel setup.

Copy the app from the disk image to `/Applications`, open it, and request installation
from the app. Approve the system extension when macOS asks. Current identifiers are:

| Component | Bundle identifier |
| --- | --- |
| Control app | `net.asfw.app` |
| Driver extension | `net.asfw.driver` |

The old driver identifier was `net.mrmidi.ASFW.ASFWDriver`. Remove the previous
extension before upgrading as directed by the hosted guide; deleting the old app alone
is not an uninstall. Avoid maintaining multiple driver versions against one controller.

## Verify what is running

```bash
systemextensionsctl list
```

Check the driver identifier, version/build, and `[activated enabled]` state. Then
inspect ASFW's driver status and startup logs. Activation alone does not prove the
driver attached or initialized successfully. Compare the loaded driver build with
the app/download you intended to install, especially after an upgrade.

If an old extension is still terminating, reboot and check again. See [[Troubleshooting]].

## Experimental local and older unsigned builds

Local builds and historical unsigned GitHub ZIPs are a separate development workflow.
They do not inherit Developer ID signing, notarization, or SIP-enabled installation
from the hosted distribution. Older packages included `install.sh` to ad-hoc sign
and copy the app; use instructions matching that exact package, not the current DMG.

Ad-hoc installation historically used SIP disabled plus system-extension developer
mode. The current local signing configuration has unresolved caveats documented in
[[Building and Signing|Building-and-Signing]]; it is not a validated universal recipe.
Do not disable SIP or add boot arguments to repair a hosted signed-release failure.

## Removal and recovery

Use the ASFW app to deactivate the extension and verify the result with
`systemextensionsctl list`. Follow the website guide for signed-build removal and
its team/identifier-specific command. Do not manually delete `/Library/SystemExtensions`.

Restore SIP after removing an experimental SIP-disabled installation. If normal boot
fails, use Recovery appropriate to your Mac and seek help with the exact build and
crash evidence. Recovery entry differs between Intel and Apple silicon.

See [[Reporting Issues|Reporting-Issues]] and [[Logging]] for installation diagnostics.
