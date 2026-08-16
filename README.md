# Refetch releases

Notarized Developer ID builds of [Refetch](https://getrefetch.com), the context
shelf for developers.

Each release carries the disk image and its SHA-256 checksum. The Sparkle update
feed lives at <https://getrefetch.com/appcast.xml> and its EdDSA signature is
bound to the exact bytes published here.

Releases are immutable. A published build is never replaced; a fix ships as a new
build number.
