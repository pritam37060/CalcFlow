# CalcFlow 3.0.0 privacy information

**CalcFlow 3.0.0 debug build.** Debugging is enabled and the APK uses an Android Debug certificate. Avoid entering sensitive information. Back up your work before switching to a build with a different signing key.

## Calculations and files

CalcFlow includes local storage for history, worksheets and settings. The Android manifest disables standard automatic app backup. Treat exported reports and manual backups as private files. Anyone you share them with may be able to read them. Uninstalling clears app-private data. Copies you saved elsewhere must be managed separately.

## Currency rates

You can enter a rate manually. The Currency Converter's **Fetch ECB Rate** option requests exchange rates from Frankfurter (api.frankfurter.app) using the selected currency codes. As with other internet requests, the service can see the connecting IP address. Use a manual rate if you prefer to skip that lookup.

## Android permissions

The app declares internet access and network status, vibration, wake locks, foreground services and receipt of the device startup event. These declarations describe capabilities. They do not establish how often a service runs or what data is transmitted. The package also defines an internal permission for broadcast receivers.

## Website and support

The calculator example runs in your browser. Its code does not send the amount or rate to a server. GitHub hosts this website, downloads and issues under [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). Public issues are visible to others. Use fictional examples and remove identifying details from attachments.
