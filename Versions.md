# Versions

## Lizmap Web Client

| Lizmap | Maintained   | Released      | End active Support | End security |
|--------|--------------| --------------|--------------------|--------------|
| 3.1    | No           | 07 March 2017 | 14 May 2019        |              |
| 3.2    | No           | 19 Nov 2018   | 07 Dec 2020        |              |
| 3.3    | No           | 2 Sep 2019    | 17 June 2021       |              |
| 3.4    | No           | 18 Dec 2020   | 09 Dec 2022        |              |
| 3.5    | No           | 15 Dec 2021   | 11 Nov 2023        |              |
| 3.6    | No           | 09 Dec 2022   | April 2024         | August 2024  |
| 3.7    | No           | 13 Dec 2023   | February 2025      | January 2025 |
| 3.8    | Yes          | 2 Sep 2024    | September 2025     |              |
| 3.9    | Yes          | 19 June 2025  |                    |              |
| 3.10   | Yes          | In dev        |                    |              |

### Diagram

```mermaid
gantt
    title Lizmap
    dateFormat  DD-MM-YYYY
    axisFormat %y-%m
    tickInterval 3month
    section Sortie
    3.4           :a1, 18-12-2020, 2y
    3.5           :a2, 15-12-2021, 20M
    3.6           :a2, 09-12-2022, 19M
    3.7           :a2, 31-10-2023, 13M
    3.8           :a2, 28-08-2024, 13M
    3.9           :a2, 19-06-2025, 9M
    3.10          :a2, 28-08-2025, 9M
```

## QGIS Server and Desktop

We recommend using QGIS LTR version. You can follow the [QGIS Release schedule](https://www.qgis.org/en/site/getinvolved/development/roadmap.html#release-schedule).

We **strongly** recommend to use the same version on the server **and** on the desktop. QGIS Server will read your QGS file and obviously can't read a file made with a newer version of QGIS Desktop.

| Lizmap | QGIS Server minimum  | QGIS Server maximum            |
|--------|----------------------|--------------------------------|
| 3.1    | 2.X                  | 2.18                           |
| 3.2    | 2.X                  | 2.18 (3.4 partially)           |
| 3.3    | 2.X                  | < 3.16 (error postgres if 3.16)|
| 3.4    | 3.4                  | 3.16                           |
| 3.5    |                      | 3.22                           |
| 3.6    |                      | 3.28                           |
| 3.7    | 3.22                 | 3.34                           |
| 3.8    | 3.28                 | 3.40                           |
| 3.9    | 3.34                 | 3.44                           |

Starting from Lizmap Web Client 3.5, the QGIS minimum version **required** is described in the [release page](https://github.com/3liz/lizmap-web-client/releases).

## PHP Version

The PHP version compatible with Lizmap is based on the automatic testing process.


| Lizmap | PHP minimum | PHP maximum |
|--------|-------------|-------------|
| 3.6    | 7.4         | 8.2         |
| 3.7    | 7.4         | 8.3         |
| 3.8    | 7.4         | 8.4         |
| 3.9    | 8.1         | 8.5         |
| 3.10   | 8.2         | 8.5         |

## PostgreSQL

Postgis 2 is not supported since Lizmap 3.6.
These are versions we are using in tests and production. Higher Postgresql versions should work, but lower Postgresql versions may not work.

| Lizmap | Tested Postgresql  | recommended minimal Postgis version |
|--------|--------------------|-------------------------|
| 3.6    | 11 to 14           |  3.0                    |
| 3.7    | 11 to 15           |  3.0                    |
| 3.8    | 14 to 17           |  3.5                    |
| 3.9    | 14 to 17           |  3.5                    |
| 3.10   | 15 to 18           |  3.6                    |

For older versions:
- PostgreSQL 12.0 broke QGIS 3.4, you should use at least Qgis 3.10.
- Lizmap 3.3.5 and 3.2.11 are working with PostgreSQL 13.

## Web browsers

Lizmap is compatible with all evergreen browsers.
Lizmap is no more compatible with Internet Explorer 11 since 3.4 version.


List of minimal version of browser to use with Lizmap:

| Lizmap | Firefox | Chrome | Edge |  IE             | Safari | Opera | Reason |
|--------|---------|--------|------|-----------------|--------|-------|--------|
| 3.1    | ?       | ?      | ?    | IE 11           | ?      | ?     | ?      |
| 3.2    | ?       | ?      | ?    | IE 11           | ?      | ?     | ?      |
| 3.3    | ?       | ?      | ?    | IE 11           | ?      | ?     | ?      |
| 3.4    | 63      | 54     | 79   | unsupported     | 10.1   | 41    | [Window.customElements](https://developer.mozilla.org/en-US/docs/Web/API/Window/customElements#browser_compatibility) |
| 3.5    | 63      | 54     | 79   | unsupported     | 10.1   | 41    | [Window.customElements](https://developer.mozilla.org/en-US/docs/Web/API/Window/customElements#browser_compatibility) |
| 3.6    | 74      | 80     | 80   | unsupported     | 13.1   | 67    | [Optional chaining (?.)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining#browser_compatibility) |
| 3.7    | 94      | 98     | 98   | unsupported     | 15.4   | 84    | [structuredClone() global function](https://developer.mozilla.org/en-US/docs/Web/API/structuredClone#browser_compatibility) |

