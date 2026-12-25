# Changelog

All notable changes to this library. It follows [Semantic Versioning](https://semver.org).

## 1.7.1 - 2026-12-25

### Fixed

- `calculatePrayerTimes()`: Fajr or Isha could be hours off on a day of the year, at latitudes from
  about 46° up, where the sun barely reaches its angle: Isha was at 17:14 in Birmingham on 21 July
  2027, before Asr, instead of 23:31. adhan-js has the same error. The other times are the same,
  but for a few Fajr and Isha with `middle_of_the_night`, which move closer to their angle.
- Near the polar circles, Asr could be hours off around the polar night: it was at 19:13 in Tromsø
  on 19 January 2027, after Maghrib, instead of 12:18. Shuruq and Maghrib also move by a few
  minutes on the days the sun barely rises or sets.

## 1.7.0 - 2026-11-17

### Changed

- The default method of four countries, in `defaultCalculationMethod()` and
  `defaultCalculationSettings()`: the Muslim World League in the United Kingdom and Spain, instead of
  `north_america`, whose 15° is for North America; and `singapore` (20° and 18°, the angles of
  JAKIM) in Malaysia, instead of `karachi`. Over 2027, Fajr is 19 to 37 minutes earlier in London
  and 15 to 27 in Madrid, Isha 12 to 24 minutes later in London and 10 to 17 in Madrid, and Fajr 8
  to 9 minutes earlier in Kuala Lumpur.
- `morocco` has a Fajr angle of 19°, that of the Moroccan Ministry of Habous and Islamic Affairs,
  instead of 18°: Fajr is 4 to 7 minutes earlier in Casablanca.

## 1.6.0 - 2026-11-14

### Added

- `AccountDisabledError`, a subclass of `AuthenticationError`: the API refuses the token of a
  disabled account, as until its email address is confirmed, although logging in returns it.

## 1.5.0 - 2026-11-14

### Added

- `calculatePrayerTimes(position, settings, options)` in `@mawaqit/sdk/prayer-times`: the prayer
  times of a year at a position, calculated offline, in the shape of `client.mosques.prayerTimes()`,
  so `prayerDay()`, `nextPrayer()`, `night()` and the Hijri `today()` read them. The astronomy is
  ported from adhan-js and gives the same times, with Dhuhr a minute after the solar transit.
- `CALCULATION_METHODS`, the angles of 17 methods; `defaultCalculationSettings(countryCode)` and
  `defaultCalculationMethod(countryCode)`, those of a country, like 15° in France; and
  `calculationMethodName(method, language)`, the name of a method in Arabic, English, French,
  German or Turkish.

## 1.4.0 - 2026-10-19

### Added

- `eventName(event, language)`: the name of an Islamic event in Arabic, English, French, German or
  Turkish, like `Aïd al-Adha` or `Kurban Bayramı`, from a language or a language tag like `fr-FR`.
  Other languages get the English name.

## 1.3.0 - 2026-10-19

### Added

- `monthName(month, language)`: the name of a Hijri month in Arabic, French, German or Turkish,
  as on the MAWAQIT website, from a language or a language tag like `fr-FR`. Other languages
  get the English name, as before.
- `upcomingEvents(settings, timeZone)`: the next day of the Islamic new year, Ashura, Ramadan,
  Eid al-Fitr, Arafah and Eid al-Adha at a mosque, with its Hijri date and the days until it.

### Changed

- The docs of `client.mosques.hijriSettings()` no longer say that `prayerTimes()` lags behind:
  the API refreshes their cache together since 30 September 2026 (mawaqit/api-spec v0.5.3).

### Fixed

- An adjustment outside -2 to 2 counts as 0. The API returns -3 for a French mosque that has not
  chosen its adjustment yet, so its Hijri date was 3 days early.

## 1.2.1 - 2026-10-14

### Fixed

- `MosqueConfig.backgroundUrl` is optional: the API leaves it out when the screens of the mosque
  have a background color.

## 1.2.0 - 2026-10-08

### Added

- `nextPrayer(prayerTimes, { prayer })`: the next time of one prayer, like the next Maghrib for
  iftar, or the next Jumu'a. It looks up to a week ahead.

## 1.1.0 - 2026-10-08

### Added

- `client.hadiths.random()`: a random hadith in a language, as the mosque screens show it, or
  `null` when none is shorter than `maxLength`. It needs no API token.

### Fixed

- `client.mosques.search()` sends the API token: the API has answered 401 without one since
  6 October 2026, so the search failed with an `AuthenticationError`.

## 1.0.0 - 2026-10-05

The first stable release, with the changes of the betas below and these fixes.

### Fixed

- A time entered by mistake earlier than the prayer before it, like 16:30 for Fajr, moved
  the following prayers of the day to the next day. Only an Isha before Maghrib is now after
  midnight, and only within 12 hours of Maghrib.
- `GregorianDay` was missing from the types of `@mawaqit/sdk/hijri` and
  `@mawaqit/sdk/prayer-times`: TypeScript reported an error with `skipLibCheck: false`, and
  treated it as `any` otherwise. The CI now typechecks the built types.

## 1.0.0-beta.2 - 2026-10-05

### Added

- `@mawaqit/sdk/prayer-times`: `prayerDay()`, the prayers of a day with their instants, iqama,
  Imsak and Jumu'a; `nextPrayer()`; and `night()`, the thirds of the night.

## 1.0.0-beta.1 - 2026-10-05

The first release, with the operations, errors, retries and Hijri dates of mawaqit-py 2.0.0.

### Added

- `Mawaqit`, the client: `client.mosques.search()`, `get()`, `prayerTimes()`, `hijriSettings()`,
  `config()` and `flashMessage()`, and `client.auth.login()`.
- `@mawaqit/sdk/hijri`: the Hijri date of a mosque, computed like the MAWAQIT apps.
