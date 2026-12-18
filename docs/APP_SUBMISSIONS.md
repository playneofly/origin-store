# App submissions and distribution

Origin accepts app-catalog proposals from developers and maintainers. A submission is a request for review, not an automatic promise to publish or host an APK.

## Required information

- App name and Android package ID
- Official project or publisher website
- Public source repository, when available
- License and distribution terms
- Official release/download page
- Current version and supported Android range
- SHA-256 certificate fingerprint for the publisher-signed APK, when direct APK delivery is requested
- A short explanation of how users can verify the publisher and release

Never submit a signing keystore, private key, passwords, access tokens, or other credentials.

## Distribution decisions

1. **Trusted repository:** Origin can install from a configured repository when its signed index and APK signatures are verified by the existing F-Droid installation stack.
2. **Publisher-hosted APK:** Direct download can be enabled only when the publisher explicitly provides the APK for redistribution or direct linking and Origin can verify the package signing identity.
3. **Official store listing:** If there is no authorized APK source, Origin may display the official listing but must not present it as an in-app APK download.

A Play Store URL is not an APK URL. Origin does not extract APKs from Play Store, bypass store controls, or use untrusted APK mirrors.

## Review checklist

- Confirm package ID and publisher identity.
- Review licensing and redistribution permissions.
- Verify HTTPS source and APK signing certificate.
- Check version metadata, minimum Android version, and architecture compatibility.
- Review permissions and privacy disclosures.
- Reject repackaged, deceptive, malicious, or unsafe submissions.
- Keep a clear source label and installation policy in the catalog.

## Catalog architecture

The live Discover and Search experiences are powered by enabled repository indexes. The curated origin_catalog.json seed is for Origin-specific featured collections and cross-source metadata. New repository sources must be explicitly reviewed and cryptographically verified before being enabled by default.
