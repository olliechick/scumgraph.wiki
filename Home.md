## Release process

1. Make sure all strings are translatable
2. Remove `Log.i` calls
3. Bump version number
3. Build → Generate Signed Bundle / APK → Android App Bundle → Fill in details (stored in Lastpass vault) → `release` variant → Finish
4. Upload `scumgraph/app/release/app-release.aab` to Google Play