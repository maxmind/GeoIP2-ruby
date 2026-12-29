# Changelog

## 1.8.0

* Ruby 3.3+ is now required. If you're using Ruby 3.2, please use version
  1.7.1 of this gem.
* The minimum version of the `http` gem is now 5.2. Earlier versions do not
  load on Ruby 3.4 and later unless the `base64` gem is also in your bundle.

## 1.7.1 (2026-11-17)

* No code changes. This release republishes 1.7.0 with a Sigstore
  attestation. The release workflow failed to sign 1.7.0 and pushed it
  without one.

## 1.7.0 (2026-11-17)

* The minimum version of the `maxmind-db` gem is now 1.5.0. This version
  limits the work and memory of each record decode and of the metadata decode
  when a database is opened: 65,536 decoded values, 512 levels of nesting, and
  2 MiB of string, bytes, and integer payload. Opening a database or looking up
  an IP address raises `MaxMind::DB::InvalidDatabaseError` if a decode exceeds
  a limit. It also rejects pointers that target pointers, and it makes lookups
  faster. MaxMind databases are well within the limits, but a custom database
  that worked before may now fail. See the
  [maxmind-db 1.5.0 changelog](https://github.com/maxmind/MaxMind-DB-Reader-ruby/blob/v1.5.0/CHANGELOG.md).

## 1.6.0 (2026-07-16)

* A new `residential` object has been added to the `anonymizer` object on
  `MaxMind::GeoIP2::Model::Insights`. This object contains residential
  proxy data for the network, including a confidence score, the provider
  name, and the date the network was last seen. This is only available
  from the GeoIP2 Insights web service.

## 1.5.1 (2026-01-19)

* Re-release with a fix to the release process. This includes a bump of the
  gem's version in `Gemfile.lock`.

## 1.5.0 (2026-01-19)

* Unnecessary files were removed from the published .gem. Pull request by
  Orien Madgwick. GitHub #131.
* Updated `connection_pool` dependency to allow version 3+. Reported by
  Igor Kasyanchuk. GitHub #140.

## 1.4.0 (2025-11-20)

* Ruby 3.2+ is now required. If you're using Ruby 3.0 or 3.1, please use
  version 1.3.0 of this gem.
* A new `anonymizer` object has been added to the `MaxMind::GeoIP2::Model::Insights`
  model. This object indicates whether the IP address is part of an anonymizing
  network, including VPN confidence scoring, provider name detection, and network
  last seen date. This is only available from the GeoIP2 Insights web service.
* A new `ip_risk_snapshot` method has been added to `MaxMind::GeoIP2::Record::Traits`.
  This field contains the risk associated with the IP address, ranging from 0.01 to
  99 (a higher score indicates a higher risk). This is only available from the GeoIP2
  Insights web service.
* The `anonymous?`, `anonymous_vpn?`, `hosting_provider?`, `public_proxy?`,
  `residential_proxy?`, and `tor_exit_node?` methods in
  `MaxMind::GeoIP2::Record::Traits` have been deprecated. Please use the
  corresponding methods in the `anonymizer` object from the GeoIP2 Insights
  response instead.


## 1.3.0 (2025-05-06)

* Support for the GeoIP Anonymous Plus database has been added. To do a
  lookup in this database, use the `anonymous_plus` method on
  `MaxMind::GeoIP2::Reader`.
* Ruby 3.0+ is now required. If you're using Ruby 2.5, 2.6, or 2.7, please
  use version 1.2.0 of this gem.
* Deprecated `metro_code` on `MaxMind::GeoIP2::Record::Location`. The code
  values are no longer being maintained.

## 1.2.0 (2023-12-04)

* `MaxMind::GeoIP2::Client` now validates the IP address before making a
  request to the web service.
* `MaxMind::GeoIP2::Client` now includes the version of Ruby, the version
  of the HTTP client library, and its own version in the User-Agent header.
* The `anycast?` method was added to `MaxMind::GeoIP2::Record::Traits`.
  This returns `true` if the IP address belongs to an [anycast
  network](https://en.wikipedia.org/wiki/Anycast). This is available for
  the GeoIP2 Country, City Plus, and Insights web services and the GeoIP2
  Country, City, and Enterprise databases.

## 1.1.0 (2021-11-18)

* Exceptions from this gem now inherit from `MaxMind::GeoIP2::Error`. IP
  address related exceptions now inherit from
  `MaxMind::GeoIP2::AddressError`, which itself inherits from
  `MaxMind::GeoIP2::Error`. Pull Request by gr8bit. GitHub #35.
* Support for mobile country code (MCC) and mobile network codes (MNC) was
  added for the GeoIP2 ISP and Enterprise databases as well as the GeoIP2
  City and Insights web services. `mobile_country_code` and
  `mobile_network_code` attributes were added to
  `MaxMind::GeoIP2::Model::ISP` for the GeoIP2 ISP database and
  `MaxMind::GeoIP2::Record::Traits` for the Enterprise database and the
  GeoIP2 City and Insights web services. We expect this data to be
  available by late January, 2022.

## 1.0.0 (2021-05-14)

* Ruby 2.4 is no longer supported. If you're using Ruby 2.4, please use
  version 0.7.0 of this gem.
* Expand accepted versions of the `http` gem to include 5.0+.
* Bump version to 1.0.0 since we have been at 0.x for over a year. There is
  no breaking change.

## 0.7.0 (2021-03-24)

* Ensured defaults are set when creating a `MaxMind::GeoIP2::Client` in the
  case when args are explicitly passed in as `nil`. Pull Request by Manoj
  Dayaram. GitHub #31.

## 0.6.0 (2021-03-23)

* Updated the `MaxMind::GeoIP2::Reader` constructor to support being called
  using keyword arguments. For example, you may now create a `Reader` using
  `MaxMind::GeoIP2::Reader.new(database: 'GeoIP2-Country.mmdb')` instead of
  using positional arguments. This is intended to make it easier to pass in
  optional arguments. Positional argument calling is still supported.
* Proxy support was fixed. Pull request by Manoj Dayaram. GitHub #30.

## 0.5.0 (2020-09-25)

* Added the `residential_proxy?` method to
  `MaxMind::GeoIP2::Model::AnonymousIP` and
  `MaxMind::GeoIP2::Record::Traits` for use with the Anonymous IP database
  and GeoIP2 Precision Insights.

## 0.4.0 (2020-03-06)

* HTTP connections are now persistent. There is a new parameter that
  controls the maximum number of connections the client will use.

## 0.3.0 (2020-03-04)

* Modules are now always be defined. Previously we used a shorthand syntax
  which meant including individual classes could leave module constants
  undefined.

## 0.2.0 (2020-02-26)

* Added support for the GeoIP2 Precision web services: Country, City, and
  Insights.

## 0.1.0 (2020-02-20)

* Added support for the Anonymous IP, ASN, Connection Type, Domain, and ISP
  databases.
* Added missing dependency on maxmind-db to the gemspec. Reported by Sean
  Dilda. GitHub #4.

## 0.0.1 (2020-01-09)

* Initial implementation with support for location databases.
