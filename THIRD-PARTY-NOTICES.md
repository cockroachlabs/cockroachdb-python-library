# Third-Party Notices

The CockroachDB Python libraries are licensed under Apache-2.0. They depend on
third-party software that ships under different terms. The notices below satisfy
those terms and are provided for informational purposes only.

## psycopg

- **Component:** `psycopg` (installed as `psycopg[binary]`), the PostgreSQL
  adapter used as the database driver.
- **License:** LGPL-3.0-or-later
- **Upstream:** https://github.com/psycopg/psycopg
- **Used by:** `cockroachdb-core`, `cockroachdb-continuum`,
  `cockroachdb-sqlalchemy` (each declares it as a runtime dependency).

`psycopg` is imported unmodified at runtime as the PostgreSQL driver. It is
dynamically linked (imported as a separate, independently installed package),
not statically combined with or modified by these libraries, and it can be
replaced by the user via `pip` (for example by installing a different
`psycopg` build, or a compatible driver). No part of `psycopg` is redistributed
inside these packages' source or wheel artifacts.

The `psycopg[binary]` extra additionally pulls in `psycopg-binary`, which
bundles the PostgreSQL client library `libpq`. `libpq` is distributed under the
PostgreSQL License.
