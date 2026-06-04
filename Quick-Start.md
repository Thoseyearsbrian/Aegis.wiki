## Simple Flow

### iOS

Copy the configuration link -> Open Surge -> Download Profile from URL -> Paste the link -> Edit in TextMode -> Replace “your node” with the corresponding parameters -> Add the proxy provider domain rule -> Enable rules -> Refresh resources -> Verify basic connectivity -> Done!

### macOS

Copy the configuration link -> Open Surge -> Install configuration from URL -> Paste the link -> Edit in TextMode -> Replace “your node” with the corresponding parameters -> Add the proxy provider domain rule -> Enable rules -> Refresh resources -> Verify basic connectivity -> Done!

## Detailed Steps

### iOS

1. Copy the Aegis configuration link.
2. Open Surge and choose to Download Profile from URL.
3. Paste the configuration link and complete the import.
4. Edit in text mode and replace “your node” with your actual node parameters.
5. Add the proxy provider domain rule to ensure that the node service domain is accessed through the Proxy policy group.

   Path: [Rule] -> Add DOMAIN-SUFFIX,example.com,Proxy (proxy provider domain) -> Done.
6. Enable the corresponding rule modules as needed by removing the “# ” before each rule module.
7. To enable optional regional routing, remove the “# ” before the corresponding country routing rule.
8. Manually refresh external resources.
9. Visit a site that can be used to verify connectivity and confirm that basic network access works normally.

### macOS

1. Copy the Aegis configuration link.
2. Open Surge and choose to install the configuration from URL.
3. Paste the configuration link and complete the import.
4. Enter text mode and replace “your node” with your actual node parameters.
5. Add the proxy provider domain rule to ensure that the node service domain is accessed through the Proxy policy group.

   Path: Rules -> New Standard Rule -> DOMAIN-SUFFIX -> example.com (proxy provider domain) -> Proxy -> Done.
6. Enable the corresponding rule modules as needed.
7. Manually refresh external resources.
8. Visit a site that can be used to verify connectivity and confirm that basic network access works normally.

## Configuration Guide

<p align="center">
  <img
    src="https://raw.githubusercontent.com/Thoseyearsbrian/Aegis/main/assets/screenshots/surge-config-import-guide-step-by-step-en.png"
    width="600"
    alt="Surge iOS: Aegis_EN ruleset import step-by-step diagram (English)"
  >
</p>

### GeoIP Database

Follow the steps below to enable the GeoIP database for the first time:

Open Surge -> More -> General -> GeoIP Database -> Update Now -> Done!

Aegis supports GEOIP lookup rules for countries outside mainland China, as the current database covers global IP ranges.

Aegis enables by default:

```bash
GEOIP,CN,DIRECT # GEOIP match for Mainland China
```

### Optional Regional Routing

To simplify international traffic routing for general users and reduce access issues, Aegis provides an optional regional routing feature supporting the following regions:

```bash
GEOIP,US,Proxy # Route US region traffic through proxy

GEOIP,GB,Proxy # Route UK region traffic through proxy

GEOIP,FR,Proxy # Route France region traffic through proxy

GEOIP,DE,Proxy # Route Germany region traffic through proxy

GEOIP,RU,Proxy # Route Russia region traffic through proxy

GEOIP,EU,Proxy # Route EU region traffic through proxy

GEOIP,AU,Proxy # Route Australia region traffic through proxy

GEOIP,JP,Proxy # Route Japan region traffic through proxy

GEOIP,KR,Proxy # Route South Korea region traffic through proxy

GEOIP,SG,Proxy # Route Singapore region traffic through proxy
```

Activation steps:

macOS: Open Surge -> Rules -> Optional Regional Routing -> Check the desired country entries -> Done!

iOS: Open Surge -> Aegis Configuration -> Edit in Text Mode -> Optional Regional Routing -> Remove the “# ” before the corresponding country rule -> Done!

> [!TIP]
> If the country you want is not listed above, you can manually add the corresponding country code at the end of the configuration, as the current database supports global GEOIP lookups.

### Video Tutorial

Please select the platform you are using and visit the corresponding video tutorial page:

Beginner-Friendly Surge Guide · iOS (4K) ｜ Click the cover image to watch on YouTube

<p align="center">
<a href="https://youtu.be/cKhRdQF5FTo">
  <img src="https://raw.githubusercontent.com/Thoseyearsbrian/Aegis/main/assets/covers/beginner-friendly-surge-guide-ios-4k.png"
       alt="Beginner-Friendly Surge Guide · iOS (4K)"
       width="600" />
</a>
</p>

Beginner-Friendly Surge Guide · macOS (4K) ｜ Click the cover image to watch on YouTube

<p align="center">
<a href="https://youtu.be/ano6ysBlD5s">
  <img src="https://raw.githubusercontent.com/Thoseyearsbrian/Aegis/main/assets/covers/beginner-friendly-surge-guide-macos-4k.png"
       alt="Beginner-Friendly Surge Guide · macOS (4K)"
       width="600" />
</a>
</p>