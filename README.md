# Origin Store

Origin Store is an open-source Android app store for discovering and installing free and open-source applications.

This project is based on the [F-Droid client](https://gitlab.com/fdroid/fdroidclient) and builds on its established app-distribution technology. Origin has its own product name and presentation while preserving the upstream project's applicable license and notices.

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
