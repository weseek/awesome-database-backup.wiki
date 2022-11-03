## Case: Bump up PATCH version

### 1. Release next PATCH version

1. Merge PR whose title "Release v${next patch version}"
    * ex. https://github.com/weseek/awesome-database-backup/pull/17
2. Publish Release prepared as draft
    1. Lookup Release from https://github.com/weseek/awesome-database-backup/releases
    1. Edit Release and set follows
        * Target: `stable`
    1. Publish Release

### 2. Prepare next PATCH version

1. Lookup PR whose title "Bump up patch version" (Bellow referred to as NextPatchVersion)
    * Lookup PR from https://github.com/weseek/awesome-database-backup/pulls?q=is%3Apr+is%3Aopen+%22Bump+up+patch+version%22
2. Merge NextPatchVersion
3. Check the PR has been created whose title is "Release ${next patch version}"

## Case: Bump up MINOR/MAJOR version

### 1. Release next MINOR/MAJOR version

1. Change PR whose title "Release v${next patch version}" to "Release v${next minor/major version}" (Bellow referred to as ReleasePR)
2. Bump up version all of "pacakge.json" in this monorepo
3. Merge the ReleasePR
4. Publish Release prepared as draft
    1. Lookup Release from https://github.com/weseek/awesome-database-backup/releases
    1. Edit Release and set follows
        * Target: `stable`
    1. Publish Release

### 2. Prepare next PATCH version

1. Lookup PR whose title "Bump up patch version" (Bellow referred to as NextPatchVersion)
    * Lookup PR from https://github.com/weseek/awesome-database-backup/pulls?q=is%3Apr+is%3Aopen+%22Bump+up+patch+version%22
2. Merge NextPatchVersion
3. Check the PR has been created whose title is "Release ${next patch version}"
