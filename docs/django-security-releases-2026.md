# Django security releases in 2026

Also on eyalsec.com: [Django security releases in 2026](https://eyalsec.com/docs/django-security-releases-2026)

es-python is RASP and IAST for Python, made by EyalSec, and it keeps a Django application protected in the days between a Django security release and your upgrade. This page lists every Django security release of 2026 with its versions, CVE ids and the kind of issue each one fixed, then shows how to use that window well.

## Which Django security releases came out in 2026?

Django published ten security releases in 2026, each in the first week of its month. Each row below is one release post on the Django weblog; the descriptions are short summaries of the issue class, and the advisory is the place to read the conditions that make each one apply.

| Date | Versions | CVE ids | What kind of issues |
|------|----------|---------|---------------------|
| 3 Feb | 6.0.2, 5.2.11, 4.2.28 | CVE-2025-13473, CVE-2025-14550, CVE-2026-1207, CVE-2026-1285, CVE-2026-1287, CVE-2026-1312 | Three SQL injection issues (PostGIS raster lookups, column aliases with control characters, `order_by` with `FilteredRelation`), two denial-of-service issues, and a username timing difference under mod_wsgi |
| 3 Mar | 6.0.3, 5.2.12, 4.2.29 | CVE-2026-25673, CVE-2026-25674 | Slow Unicode normalization of `URLField` input on Windows; file permissions affected by another thread's umask |
| 7 Apr | 6.0.4, 5.2.13, 4.2.30 | CVE-2026-3902, CVE-2026-4277, CVE-2026-4292, CVE-2026-33033, CVE-2026-33034 | ASGI header spoofing, two admin privilege issues, and two upload denial-of-service issues |
| 5 May | 6.0.5, 5.2.14 | CVE-2026-5766, CVE-2026-35192, CVE-2026-6907 | Upload size limit bypass on ASGI, session fixation through cached pages, and private data in the cache with `Vary: *` |
| 3 Jun | 6.0.6, 5.2.15 | CVE-2026-6873, CVE-2026-7666, CVE-2026-8404, CVE-2026-35193, CVE-2026-48587 | Signed cookie salt collision, SMTP `STARTTLS` handling, and three cases of private data stored by the cache middleware |
| 7 Jul | 6.0.7, 5.2.16 | CVE-2026-48588, CVE-2026-53877, CVE-2026-53878 | A cached `Set-Cookie` response, a buffer over-read in `GDALRaster`, and newlines accepted by `DomainNameValidator` |
| 4 Aug | 6.0.8, 5.2.17 | CVE-2026-15307, CVE-2026-15337, CVE-2026-15830, CVE-2026-15920 | File write and request forgery through spatial lookups, two denial-of-service issues, and cross-site scripting through `URLField` values in the admin |
| 6 Oct | 6.1.2, 6.0.9, 5.2.18 | CVE-2026-77050, CVE-2026-84429, CVE-2026-87890, CVE-2026-87975 | Two denial-of-service issues, request forgery through spatial lookup bytes, and formsets with editable primary keys; plus a follow-up to CVE-2026-15830 |
| 3 Nov | 6.1.3, 6.0.10, 5.2.19 | CVE-2026-108147, CVE-2026-111211, CVE-2026-111362, CVE-2026-113593, CVE-2026-113733, CVE-2026-114582 | Two server-side request forgery issues in GIS input, upload memory use, log injection, private data in the cache, and password hashes shown to view-only admins |
| 2 Dec | 6.1.4, 6.0.11, 5.2.20 | CVE-2026-124827, CVE-2026-115868, CVE-2026-125673, CVE-2026-119642, CVE-2026-127929, CVE-2026-132809, CVE-2026-132092 | A file write through `RasterField`, SQL injection in `range` and `in` lookups, cross-site scripting in `truncatechars_html`, cache poisoning, two admin information leaks, and a buffer overflow in `OGRGeometry.wkb` |

Sources: the Django weblog posts for [3 Feb](https://www.djangoproject.com/weblog/2026/feb/03/security-releases/), [3 Mar](https://www.djangoproject.com/weblog/2026/mar/03/security-releases/), [7 Apr](https://www.djangoproject.com/weblog/2026/apr/07/security-releases/), [5 May](https://www.djangoproject.com/weblog/2026/may/05/security-releases/), [3 Jun](https://www.djangoproject.com/weblog/2026/jun/03/security-releases/), [7 Jul](https://www.djangoproject.com/weblog/2026/jul/07/security-releases/), [4 Aug](https://www.djangoproject.com/weblog/2026/aug/04/security-releases/), [6 Oct](https://www.djangoproject.com/weblog/2026/oct/06/security-releases/), [3 Nov](https://www.djangoproject.com/weblog/2026/nov/03/security-releases/) and [2 Dec](https://www.djangoproject.com/weblog/2026/dec/02/security-releases/), and Django's [archive of security issues](https://docs.djangoproject.com/en/dev/releases/security/).

## Which 2026 Django issues were rated high severity?

Six issues carried Django's high rating: the three SQL injection fixes of 3 February (CVE-2026-1207, CVE-2026-1287, CVE-2026-1312), the file write and request forgery through spatial lookups of 4 August (CVE-2026-15307), and on 2 December both the `RasterField` file write (CVE-2026-124827) and the SQL injection in `range` and `in` lookups (CVE-2026-132092). Django's [security policy](https://docs.djangoproject.com/en/dev/internals/security/) rates remote code execution and SQL injection as high, cross-site scripting and broken authentication as moderate, and denial of service and data exposure as low, adjusted for real impact.

Many of the year's issues sit in `django.contrib.gis` (GDAL, GeoJSON, spatial lookups) and in the cache middleware. If your project does not use GIS or per-site caching, read those advisories to confirm, then plan the upgrade on your normal schedule.

## How does Django announce a security release?

About a week before each release, Django posts the date, time and severity on the `django-announce` mailing list, and on the day it publishes the patches on the weblog for the supported series. The 2026 posts carry 6.0 and 5.2 all year, 4.2 through April, and 6.1 from October. Subscribing to `django-announce` gives you the week of notice.

Our thanks to Django's security team and the reporters behind every fix in this table. Triage, patches for several branches and coordinated disclosure, ten times in one year, is careful work that every Django user benefits from.

## How do I stay covered between a release and my upgrade?

Run Django under es-python, check whether request data reaches the operation an advisory describes, and block that operation with a Raise rule until the fixed version is deployed. The upgrade is always the fix; es-python covers the days before it.

| Step | What you do |
|------|-------------|
| 1. Read the advisory | Note the API it names and the operation it ends in: a SQL statement, a file write, an outbound request, a template |
| 2. Check reachability | Run your tests, a scanner or normal traffic under es-python. Request data reaching that operation is an event with the value and every frame, Django's frames included |
| 3. Block | Add a [Raise rule](https://eyalsec.com/docs/rules#mode-raise) for that event class, or apply the [Block attacks from the internet](https://eyalsec.com/docs/rule-templates#block-internet) template. A new rule reaches the running application without a restart |
| 4. Upgrade | Deploy the fixed release, run the tests again under es-python, and keep the rule for the next flaw of the same class |

es-python needs no signature for a vulnerability. It reports untrusted data reaching SQL, shell commands, file paths, deserializers, templates and outbound requests wherever the code sits, so the same rules apply before an advisory is published. The flows behind two earlier Django SQL injection flaws, CVE-2024-42005 and CVE-2025-57833, surfaced under es-python, and Django's security team fixed them. [Protect Django between a CVE and your upgrade](https://eyalsec.com/docs/django-cve-mitigation) has the full steps, and [RASP for Django](https://eyalsec.com/docs/django-rasp) the start command for every way of running Django:

```bash
es-python -m gunicorn project.wsgi
```

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Protect Django between a CVE and your upgrade](https://eyalsec.com/docs/django-cve-mitigation), [RASP for Django](https://eyalsec.com/docs/django-rasp) and [SQL injection in Python](https://eyalsec.com/docs/python-sql-injection).
