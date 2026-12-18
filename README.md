# Origin Store

Origin Store is an Android app store designed to bring open-source software and popular mainstream apps and games together in one catalog.

The project is based on the [F-Droid client](https://gitlab.com/fdroid/fdroidclient), reusing its repository, metadata, download, and Android installation foundations. Origin's broader catalog is being added alongside—not in place of—the existing trusted repository system.

## Catalog scope

Origin's catalog is intended to cover:

- Games, including major mobile titles
- Social networks and communication apps
- Music, video, and entertainment
- Tools, utilities, education, and productivity
- Free and open-source applications

The versioned catalog seed lives at `app/src/main/assets/origin_catalog.json`. It currently contains 25 curated entries across communication, social, media, tools, education, productivity, open-source software, and casual games. It defines stable app IDs, package names, categories, publisher pages, listing URLs, and an explicit installation policy for each entry.

The existing F-Droid discovery and search screens are repository-driven: they query the local database populated from enabled repository indexes, rather than being limited to this 25-entry seed. The seed is a separate foundation for Origin-specific featured collections and cross-source listings; it is not yet wired into those screens. The Discover popular-app carousel also has an expanded package shortlist, resolved against the live repository database so unavailable packages are simply omitted.

## Distribution and installation safety

Catalog presence does not mean that Origin hosts or redistributes an APK.

- `trusted_repository`: installation is handled through a configured repository whose metadata and APK signatures can be verified by the existing F-Droid installation stack.
- `official_store_handoff`: the catalog currently points to the publisher's official listing. Origin must not label this as a direct in-app APK install.
- Direct APK delivery may only be enabled when an official publisher source is available and the downloaded package's signing identity can be verified before installation.
- A Play Store listing URL is metadata, not an APK download URL. Apps without an authorized APK source must use an official-store handoff rather than a fake in-app download button.

Origin will not use random APK mirror links as trusted download sources, and it will not silently replace an installed app signed by a different publisher key.

## Editions

| Edition | Description |
| --- | --- |
| **Origin** | Full-featured stable edition |
| **Origin Basic** | Basic stable edition |
| **Origin Nightly** | Full-featured development edition |
| **Origin Basic Nightly** | Basic development edition |

## Building

Build the release variants with Gradle:

```bash
./gradlew assembleRelease
```

Use the relevant Gradle tasks and product flavors when building a specific edition.

## Upstream and licensing

Origin is derived from the F-Droid client. The upstream project and its contributors retain their respective copyrights and attribution. Origin remains free software and is distributed under the license terms that apply to the source code, including the GNU General Public License, version 3 or (at your option) any later version. See the source files and included license notices for details.

For upstream development, issue reporting, and contribution guidance, see the [F-Droid client project](https://gitlab.com/fdroid/fdroidclient).

## Contributing

Contributions to Origin are welcome. Please open an issue or pull request in this repository with a clear description of the proposed change.
