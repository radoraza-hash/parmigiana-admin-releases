# La Parmigiana Admin — signed Windows updates

This public repository distributes application packages only. It contains no customer data, server secrets or private signing key.

## Channels
- Test: test.xml and test.xml.signature, for the validation PC.
- Stable: published only after human approval of the exact tested package. A Test release is not a restaurant rollout.

The updater checks mandatory Ed25519 signatures for both the feed and payload, product/platform/channel/version, size and SHA256. The private key remains on the release workstation. No GitHub token is embedded in the application.

Initial installation uses the complete USB kit; subsequent packages contain application files only, not Windows/.NET/printer drivers. Close the app normally with an empty basket when installing. Never disable Windows protections to install an update.

Lovable publishes the web/server application separately. The Windows update channel does not change the database used by the app.

Third-party notices are included in each application package. The application is distributed by its owner; this repository does not grant an open-source licence to proprietary application code.