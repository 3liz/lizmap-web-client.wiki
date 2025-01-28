# Versions

## Lizmap Web Client

| Lizmap | Maintained   | Released      | Active Support  | Security    |
|--------|--------------| --------------|-----------------|-------------|
| 3.1    | No           | 07 March 2017 | 14 May 2019     |             |
| 3.2    | No           | 19 Nov 2018   | 07 Dec 2020     |             |
| 3.3    | No           | 2 Sep 2019    | 17 June 2021    |             |
| 3.4    | No           | 18 Dec 2020   | 09 Dec 2022     |             |
| 3.5    | No           | 15 Dec 2021   | 11 Nov 2023     |             |
| 3.6    | No           | 09 Dec 2022   | April 2024      | August 2024 |
| 3.7    | No           | 13 Dec 2023   | February 2025   | January 2025|
| 3.8    | Yes          | 2 Sep 2024    |                 |             |
| 3.9    | Yes          | In dev        |                 |             |
| 3.10   | Yes          | In dev        |                 |             |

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
    3.8           :a2, 28-08-2024, 9M
    3.9           :a2, 28-02-2025, 9M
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
| 3.7    |                      |                                |

Starting from Lizmap Web Client 3.5, the QGIS minimum version **required** is described in the [release page](https://github.com/3liz/lizmap-web-client/releases).

## PostgreSQL

PostgreSQL 12.0 broke QGIS 3.4, you should use at least 3.10.
Lizmap 3.3.5 and 3.2.11 are working with PostgreSQL 13.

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

