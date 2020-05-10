## The IITC build system uses several environment variables to override its work.

## Signature of IITC Mobile release build

### TRAVIS

This environment variable is automatically added when you start the build via Travis.

If (any) value is specified for variable, it gives access to specifying [`KEYSTORE_PASS`](#keystore_pass), [`ALIAS_NAME`](#alias_name) and [`ALIAS_PASS`](#alias_pass) values, which allow to specify data for IITC Mobile application signature in environment variables, and `storeFile` application signature key file is set to `"../keystore/android.jks"`

If no value is specified for a variable, the data for IITC Mobile application signature is read from the `keystore.properties` file.

### KEYSTORE_PASS

To sign a IITC Mobile application you need to specify the `storePassword` parameter.

If [`TRAVIS`](#travis) environment variable is specified, then `KEYSTORE_PASS` from the environment variables is used, otherwise `storePassword` from `keystore.properties`.

### ALIAS_NAME

To sign a IITC Mobile application you need to specify the `keyAlias` parameter.

If [`TRAVIS`](#travis) environment variable is specified, then `ALIAS_NAME` from the environment variables is used, otherwise `keyAlias` from `keystore.properties`.

### ALIAS_PASS

To sign a IITC Mobile application you need to specify the `keyPassword` parameter.

If [`TRAVIS`](#travis) environment variable is specified, then `ALIAS_PASS` from the environment variables is used, otherwise `keyPassword` from `keystore.properties`.

## URLs

### IITC_CRADLE_URL
By default: `"\"https://github.com/leCradle/\""`, introduced in [#329](https://github.com/IITC-CE/ingress-intel-total-conversion/pull/329)

Used in the About IITC window of the mobile application. Link to profile of one of authors of IITC.

There is also an option to override via `local.properties` file (has less than environment variables if both are set): `IITC_CRADLE_URL="https://github.com/leCradle/"`


### IITC_FKLOFT_URL
By default: `"\"https://github.com/fkloft/\""`, introduced in [#329](https://github.com/IITC-CE/ingress-intel-total-conversion/pull/329)

Used in the About IITC window of the mobile application. Link to profile of one of authors of IITC.

There is also an option to override via `local.properties` file (has less than environment variables if both are set): `IITC_FKLOFT_URL="https://github.com/fkloft/"`


### IITC_GIUSEPPE_LUCIDO_URL
By default: `"\"http://be.net/giuseppelucido\""`, introduced in [#329](https://github.com/IITC-CE/ingress-intel-total-conversion/pull/329)

Used in the About IITC window of the mobile application. Link to the author's profile of the original IITC icon.

There is also an option to override via `local.properties` file (has less than environment variables if both are set): `IITC_GIUSEPPE_LUCIDO_URL="http://be.net/giuseppelucido"`


### IITC_TG_NEWS_URL
By default: `"\"https://t.me/iitc_news\""`, introduced in [#329](https://github.com/IITC-CE/ingress-intel-total-conversion/pull/329)

Used in the About IITC window of the mobile application. Link to Telegram channel with IITC-CE news.

There is also an option to override via `local.properties` file (has less than environment variables if both are set): `IITC_TG_NEWS_URL="https://t.me/iitc_news"`


### IITC_TG_GROUP_URL
By default: `"\"https://t.me/iitc_group\""`, introduced in [#329](https://github.com/IITC-CE/ingress-intel-total-conversion/pull/329)

Used in the About IITC window of the mobile application. Link to Telegram group with discussion of IITC-CE.

There is also an option to override via `local.properties` file (has less than environment variables if both are set): `IITC_TG_GROUP_URL="https://t.me/iitc_group"`


### IITC_REDDIT_URL
By default: `"\"https://www.reddit.com/r/IITC/\""`, introduced in [#329](https://github.com/IITC-CE/ingress-intel-total-conversion/pull/329)

Used in the About IITC window of the mobile application. Link to IITC-CE community on Reddit.

There is also an option to override via `local.properties` file (has less than environment variables if both are set): `IITC_REDDIT_URL="https://www.reddit.com/r/IITC/"`


### IITC_BUGTRACKER_URL
By default: `"\"https://github.com/IITC-CE/ingress-intel-total-conversion/issues/new\""`, introduced in [#329](https://github.com/IITC-CE/ingress-intel-total-conversion/pull/329)

Used in the About IITC window of the mobile application. Link to issue creation in IITC-CE.

There is also an option to override via `local.properties` file (has less than environment variables if both are set): `IITC_BUGTRACKER_URL="https://github.com/IITC-CE/ingress-intel-total-conversion/issues/new"`


### IITC_WEBSITE_URL
By default: `"\"https://iitc.app/\""`, introduced in [#329](https://github.com/IITC-CE/ingress-intel-total-conversion/pull/329)

Used in the About IITC window of the mobile application. Link to IITC-CE website.

There is also an option to override via `local.properties` file (has less than environment variables if both are set): `IITC_WEBSITE_URL="https://iitc.app/"`


### IITC_GITHUB_URL
By default: `"\"https://github.com/IITC-CE/ingress-intel-total-conversion\""`, introduced in [#329](https://github.com/IITC-CE/ingress-intel-total-conversion/pull/329)

Used in the About IITC window of the mobile application. IITC-CE repository link.

There is also an option to override via `local.properties` file (has less than environment variables if both are set): `IITC_GITHUB_URL="https://github.com/IITC-CE/ingress-intel-total-conversion"`

