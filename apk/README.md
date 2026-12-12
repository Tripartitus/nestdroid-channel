# Release APKs

The signed catalog pins the APK by name, size and SHA-256. Upload the exact file the publisher script hashed; a different build is rejected by the app before install.

Current catalog entry:

- file: `nestdroid-1.6.32.apk`
- size: `8844355` bytes
- SHA-256: `31e66ef331554e901b075b1fdf849b8ec0a4ad0ec2d3317facad08314cb1f437`

This file is not stored in this repository. The signed catalog points at the static mirror, which serves this exact file, so the app downloads it from there and verifies the digest above before installing. The folder stays as an optional place to keep the APK in the repository instead.
