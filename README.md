# ph-oton-icon

<!-- ph-badge-start -->
[![Sonatype Central](https://maven-badges.sml.io/sonatype-central/com.helger.photon.icon/ph-oton-icon-parent-pom/badge.svg)](https://maven-badges.sml.io/sonatype-central/com.helger.photon.icon/ph-oton-icon-parent-pom/)
[![javadoc](https://javadoc.io/badge2/com.helger.photon.icon/ph-oton-icon-fontawesome4/javadoc.svg)](https://javadoc.io/doc/com.helger.photon.icon/ph-oton-icon-fontawesome4)

> If this project saved you some time or made your day a little easier, a star would mean a lot — it helps others find it too.
<!-- ph-badge-end -->

Free web icon libraries for the [ph-oton](https://github.com/phax/ph-oton) web stack,
split into one Maven artifact per icon library so an application only pulls in the
icon set it actually uses.

All artifacts live in the Maven group `com.helger.photon.icon`. Each library module
depends on `com.helger.photon:ph-oton-uicore`, which provides the icon abstraction
(`IIcon`, `DefaultIcons`, `EDefaultIcon`) and the HC node model. Only the `PhotonCSS`
resource registration convenience (`ph-oton-app`) is left out &ndash; register a
library's `getAllCSSFiles ()` on the ph-oton side.

## Modules

| Artifact | Java package | Content |
|----------|--------------|---------|
| `ph-oton-icon-fontawesome4`  | `com.helger.photon.icon.fontawesome4`  | FontAwesome 4.7.0 |
| `ph-oton-icon-fontawesome5`  | `com.helger.photon.icon.fontawesome5`  | FontAwesome 5.15.4 |
| `ph-oton-icon-fontawesome6`  | `com.helger.photon.icon.fontawesome6`  | FontAwesome 6.7.2 |
| `ph-oton-icon-materialdesign` | `com.helger.photon.icon.materialdesign` | Material Design Icons 3.0.1 |
| `ph-oton-icon-bootstrap`     | `com.helger.photon.icon.bootstrap`     | Bootstrap Icons 1.13.2 |
| `ph-oton-icon-bom`           | &ndash;                                 | Bill of Materials for all of the above |

## Usage

Add the module for the icon set you want, e.g. Bootstrap Icons:

```xml
<dependency>
  <groupId>com.helger.photon.icon</groupId>
  <artifactId>ph-oton-icon-bootstrap</artifactId>
  <version>1.0.0</version>
</dependency>
```

Alternatively, import the BOM to manage the versions of all icon modules in one place
and omit the versions of the individual dependencies:

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>com.helger.photon.icon</groupId>
      <artifactId>ph-oton-icon-bom</artifactId>
      <version>1.0.2</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>com.helger.photon.icon</groupId>
    <artifactId>ph-oton-icon-bootstrap</artifactId>
  </dependency>
</dependencies>
```

Each library module exposes:

* `E...Icon` &ndash; the enum of all icons of that library. It implements `IIcon`,
  so `getCSSClass ()` returns the CSS class name and `getAsNode ()` returns a
  self-contained `HCI` node. `setAsDefault ()` wires the library into
  `DefaultIcons` for the semantic `EDefaultIcon` roles.
* `EIconCSSPathProvider` &ndash; the `ICSSPathProvider`s for the library's CSS files;
  `E...Icon.getAllCSSFiles ()` returns them for registration (register them with
  `PhotonCSS` on the ph-oton side).
* `C...CSS` &ndash; the raw `ICSSClassProvider` constants for every CSS class.

The bundled font and CSS resources are served from the classpath under
`external/<library>/<version>/...` (and `ph-oton/...` for the supplementary
ph-oton stylesheets).

## Building

```bash
mvn clean install
```

Requires Java 17+.

## License

Apache License, Version 2.0. The bundled icon fonts and stylesheets are
redistributed under their respective upstream licenses (see the `LICENSE`,
`NOTICE` and per-library license files inside each module).


## News and noteworthy

v1.0.3 - work in progress
* Requires at least ph-commons 12.9.2
* Added a version class with the constants `BUILD_VERSION` and `BUILD_TIMESTAMP` to every icon module, read from the build-time generated `<artifactId>-version.properties` of that module: `CPhotonIconFontAwesome4Version`, `CPhotonIconFontAwesome5Version`, `CPhotonIconFontAwesome6Version`, `CPhotonIconMaterialDesignVersion` and `CPhotonIconBootstrapVersion`

v1.0.2 - 2026-11-14
* Added the BOM artifact `ph-oton-icon-bom` that manages the versions of all icon modules
* Importing `ph-commons-bom` and `ph-oton-bom` instead of the respective parent POMs
* Updated to Bootstrap Icons 1.13.2

v1.0.1 - 2026-07-25
* Added missing `registerResourcesFor(Global]ThisRequest)` methods

v1.0.0 - 2026-07-25
* Initial release
* Extracted the icon libraries from the `ph-oton-icon` module of [ph-oton](https://github.com/phax/ph-oton) into this standalone project
* The Maven groupId is `com.helger.photon.icon`
* One artifact per icon library, so an application only pulls in the icon set it uses: FontAwesome 4.7.0, FontAwesome 5.15.4, FontAwesome 6.7.2, Material Design Icons 3.0.1 and Bootstrap Icons 1.11.3
* The icon enums implement `IIcon` and use `DefaultIcons` / `EDefaultIcon` from `com.helger.photon:ph-oton-uicore`
* `ph-oton-icon-fontawesome6` models the three FontAwesome 6 Free styles (solid, regular, brands) via `EFontAwesome6IconStyle` using the modern `fa-solid` / `fa-regular` / `fa-brands` prefixes; each icon carries its default style, and `EFontAwesome6Icon.getAsNode (EFontAwesome6IconStyle)` renders an icon in an explicit style (e.g. the regular variant)
* Requires Java 17 or later

---

My personal [Coding Styleguide](https://github.com/phax/meta/blob/master/CodingStyleguide.md) |
It is appreciated if you star the GitHub project if you like it.
