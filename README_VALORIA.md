# Verovio 6.4.1 – Valoria modifications

This repository contains the complete source code of the Verovio library
(https://github.com/rism-digital/verovio, tag `version-6.4.1`, LGPL-3.0)
as used in the Valoria Android app, together with Valoria's modifications.

* Commit 1 – unmodified upstream Verovio 6.4.1.
* Commit 2 – Valoria changes (see `VALORIA_CHANGES.patch`):
  in "smart" breaks mode an encoded page break (`<pb>`) forces a new
  system and a new page (`CastOffSystemsFunctor::VisitPb`,
  `CastOffPagesFunctor::VisitSystem`). Upstream ignores `<pb>` in this mode.

In the app Verovio is built as a separate shared library (`libverovio.so`)
which can be replaced by a user-built version, as required by the LGPL-3.0.
Valoria's own JNI wrapper lives in a separate library (`libvaloriaverovio.so`).

License: LGPL-3.0 (see COPYING / COPYING.LESSER).