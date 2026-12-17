# 1.6.0 - 2026-12-17

## Summary

This release switches to [Trusted Publishing](https://docs.pypi.org/trusted-publishers/).

## Security Issues

This release fixes vulnerabilities by updating dependencies:

| Dependency | Vulnerability | Affected | Fixed in |
|------------|---------------|----------|----------|
| anyio | PYSEC-2026-4023 | 4.14.1 | 4.14.2 |
| anyio | PYSEC-2026-4024 | 4.14.1 | 4.14.2 |
| anyio | PYSEC-2026-4025 | 4.14.1 | 4.14.2 |
| black | CVE-2026-114134 | 26.5.1 | 26.10.1 |
| certifi | PYSEC-2026-4320 | 2026.6.17 | 2026.10.18 |
| cryptography | PYSEC-2026-3552 | 49.0.0 | 50.0.0 |
| filelock | CVE-2026-112907 | 3.29.4 | 4.2.1 |
| filelock | CVE-2026-112909 | 3.29.4 | 4.2.1 |
| filelock | CVE-2026-112910 | 3.29.4 | 4.2.1 |
| filelock | CVE-2026-112913 | 3.29.4 | 4.2.1 |
| filelock | CVE-2026-112915 | 3.29.4 | 4.2.1 |
| filelock | CVE-2026-112935 | 3.29.4 | 4.2.1 |
| filelock | CVE-2026-112936 | 3.29.4 | 4.0.9 |
| filelock | CVE-2026-112939 | 3.29.4 | 4.2.1 |
| filelock | CVE-2026-112940 | 3.29.4 | 4.2.1 |
| filelock | CVE-2026-144333 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144334 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144335 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144336 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144338 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144339 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144340 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144342 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144352 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144353 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144381 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144382 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144383 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144384 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144385 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144386 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144387 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144388 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144389 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144391 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144392 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144393 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144394 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144395 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144403 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144404 | 3.29.4 | 4.3.0 |
| filelock | CVE-2026-144405 | 3.29.4 | 4.2.12 |
| gitpython | CVE-2026-110855 | 3.1.50 | 3.2.0 |
| gitpython | CVE-2026-110856 | 3.1.50 | 3.2.0 |
| gitpython | CVE-2026-110857 | 3.1.50 | 3.2.0 |
| gitpython | CVE-2026-110858 | 3.1.50 | 3.2.0 |
| gitpython | CVE-2026-110859 | 3.1.50 | 3.2.0 |
| gitpython | CVE-2026-114145 | 3.1.50 | 3.2.1 |
| gitpython | PYSEC-2026-3783 | 3.1.50 | 3.1.58 |
| gitpython | PYSEC-2026-3784 | 3.1.50 | 3.1.58 |
| gitpython | PYSEC-2026-3785 | 3.1.50 | 3.1.59 |
| gitpython | PYSEC-2026-3786 | 3.1.50 | 3.1.59 |
| gitpython | PYSEC-2026-3787 | 3.1.50 | 3.1.59 |
| gitpython | PYSEC-2026-3788 | 3.1.50 | 3.1.59 |
| gitpython | PYSEC-2026-3836 | 3.1.50 | 3.1.51 |
| gitpython | PYSEC-2026-3837 | 3.1.50 | 3.1.59 |
| gitpython | PYSEC-2026-3838 | 3.1.50 | 3.1.58 |
| gitpython | PYSEC-2026-3839 | 3.1.50 | 3.1.51 |
| gitpython | PYSEC-2026-3840 | 3.1.50 | 3.1.58 |
| gitpython | PYSEC-2026-3841 | 3.1.50 | 3.1.58 |
| gitpython | PYSEC-2026-3843 | 3.1.50 | 3.1.58 |
| gitpython | PYSEC-2026-3947 | 3.1.50 | 3.1.51 |
| gitpython | PYSEC-2026-3948 | 3.1.50 | 3.1.57 |
| gitpython | PYSEC-2026-3949 | 3.1.50 | 3.1.57 |
| gitpython | PYSEC-2026-3950 | 3.1.50 | 3.1.56 |
| gitpython | PYSEC-2026-3951 | 3.1.50 | 3.1.55 |
| gitpython | PYSEC-2026-3952 | 3.1.50 | 3.1.54 |
| gitpython | PYSEC-2026-3953 | 3.1.50 | 3.1.54 |
| gitpython | PYSEC-2026-3981 | 3.1.50 | 3.1.53 |
| gitpython | PYSEC-2026-3982 | 3.1.50 | 3.1.60 |
| gitpython | PYSEC-2026-3984 | 3.1.50 | 3.1.60 |
| gitpython | PYSEC-2026-3995 | 3.1.50 | 3.1.54 |
| msgpack | CVE-2026-114613 | 1.2.1 | 1.2.3 |
| pip | PYSEC-2026-3721 | 26.1.2 | 26.2 |
| pip | PYSEC-2026-3721 | 26.1.2 | 26.2.0 |
| pylint | CVE-2026-114608 | 4.0.6 | 4.0.9 |
| soupsieve | CVE-2026-126190 | 2.8.4 | 4.0.0 |
| soupsieve | CVE-2026-126191 | 2.8.4 | 3.0.2 |
| soupsieve | CVE-2026-126192 | 2.8.4 | 2.10.0 |
| soupsieve | CVE-2026-126193 | 2.8.4 | 3.0.2 |
| soupsieve | PYSEC-2026-4170 | 2.8.4 | 2.9.0 |
| soupsieve | PYSEC-2026-4171 | 2.8.4 | 2.9.0 |
| tornado | CVE-2026-115927 | 6.5.7 | 6.6 |
| tornado | CVE-2026-116577 | 6.5.7 | 6.6 |
| tornado | CVE-2026-116578 | 6.5.7 | 6.6 |
| tornado | CVE-2026-126347 | 6.5.7 | 6.6.1 |
| tornado | GHSA-3hv7-mjh2-fv65 | 6.5.7 | 6.5.9 |
| tornado | GHSA-8423-8fgw-73vq | 6.5.7 | 6.5.8 |
| tornado | GHSA-c2m8-h5v5-343r | 6.5.7 | 6.5.9 |
| tornado | GHSA-chx6-46f5-w4vp | 6.5.7 | 6.5.9 |
| tornado | GHSA-wwv5-g3v4-889x | 6.5.7 | 6.5.8 |
| tornado | PYSEC-2026-3928 | 6.5.7 | 6.5.8 |
| urllib3 | PYSEC-2026-4175 | 2.7.0 | 2.8.0 |
| urllib3 | PYSEC-2026-4176 | 2.7.0 | 2.8.0 |
| urllib3 | PYSEC-2026-4177 | 2.7.0 | 2.8.0 |
| virtualenv | CVE-2026-113714 | 21.5.1 | 21.14.9 |
| virtualenv | CVE-2026-113717 | 21.5.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4011 | 21.5.1 | 21.7.12 |
| virtualenv | PYSEC-2026-4012 | 21.5.1 | 21.7.11 |
| virtualenv | PYSEC-2026-4013 | 21.5.1 | 21.7.13 |
| virtualenv | PYSEC-2026-4014 | 21.5.1 | 21.7.12 |
| virtualenv | PYSEC-2026-4372 | 21.5.1 | 21.14.10 |
| virtualenv | PYSEC-2026-4374 | 21.5.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4375 | 21.5.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4377 | 21.5.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4378 | 21.5.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4379 | 21.5.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4380 | 21.5.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4381 | 21.5.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4382 | 21.5.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4384 | 21.5.1 | 21.14.7 |
| virtualenv | PYSEC-2026-4385 | 21.5.1 | 21.14.4 |
| virtualenv | PYSEC-2026-4386 | 21.5.1 | 21.14.2 |
| virtualenv | PYSEC-2026-4387 | 21.5.1 | 21.14.2 |

## Refactorings

* #61: Removed support for Python 3.10 and updated to exasol-toolbox version 12.0.0
* #68: Switched to Trusted Publishing

## Dependency Updates

### `main`

* Updated dependency `exasol-integration-test-docker-environment:6.2.0` to `6.5.1`
* Updated dependency `exasol-saas-api:2.10.0` to `2.11.0`
* Updated dependency `pytest:9.1.1` to `9.2.0`
* Updated dependency `pyyaml:6.0.3` to `6.0.5`

### `dev`

* Updated dependency `exasol-bucketfs:2.2.0` to `2.4.1`
* Updated dependency `exasol-toolbox:10.0.0` to `14.0.1`
* Updated dependency `pyexasol:2.2.2` to `4.1.0`
* Updated dependency `types-pyyaml:6.0.12.20260518` to `6.0.12.20261217`
