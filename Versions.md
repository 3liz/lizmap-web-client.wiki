# Versions

## Lizmap Web Client

| Lizmap | Maintained   | Released     | End of life|
|--------|--------------| -------------|------------|
| 3.1    | No           | 07 March 2017|14 May 2019 |
| 3.2    | No           | 19 Nov 2018  |07 Dec 2020 |
| 3.3    | Yes          | 2 Sep 2019   | June 2021  |
| 3.4    | Yes          | 18 Dec 2020  |            |
| 3.5    | Next version | EOM June 2020 |           |

## QGIS Server and Desktop

We recommend using QGIS LTR version. You can follow the [QGIS Release schedule](https://www.qgis.org/en/site/getinvolved/development/roadmap.html#release-schedule).

We **strongly** recommend to use the same version on the server **and** on the desktop. QGIS Server will read your QGS file and obviously can't read a file made with a newer version of QGIS Desktop.

| Lizmap | QGIS Server minimum  | QGIS Server maximum            |
|--------|----------------------|--------------------------------|
| 3.1    | 2.X                  | 2.18                           |
| 3.2    | 2.X                  | 2.18 (3.4 partially)           |
| 3.3    | 2.X                  | < 3.16 (error postgres if 3.16)|
| 3.4    | 3.4                  | 3.16                           |
| 3.5    | 3.10                 | 3.16                           |

## PostgreSQL

PostgreSQL 12.0 broke QGIS 3.4, you should use at least 3.10.
Lizmap 3.3.5 and 3.2.11 are working with PostgreSQL 12.

## Web browsers

Lizmap is compatible with all evergreen browsers.
Lizmap is no more compatible with Internet Explorer 11 since 3.4 version.


List of minimal version of browser to use with Lizmap:

| Lizmap | Firefox | Chrome | Edge |  IE             | Safari |
|--------|---------|--------|------|-----------------|--------|
| 3.1    | ?       | ?      | ?    | IE 11           | ?      |
| 3.2    | ?       | ?      | ?    | IE 11           | ?      |
| 3.3    | ?       | ?      | ?    | IE 11           | ?      |
| 3.4    | 63      | 54     | 79   | unsupported     | 10.1   |
| 3.5    | 63 ?    | 54 ?   | 79 ? | unsupported     | 10.1 ? |

