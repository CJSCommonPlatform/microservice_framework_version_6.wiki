This section of the wiki contains information relevant to developers wishing to contribute to the project or to extend the framework.

# Coding Style

Please use our coding style guidelines, as described in [CJSCommonPlatform/styleguide](https://github.com/CJSCommonPlatform/styleguide). That project also includes settings files for commonly used editors.

# Release Process
1. Ensure the pom files do not reference SNAPSHOT versions of dependencies.

2. Update the [CHANGELOG.md](https://github.com/CJSCommonPlatform/microservice_framework/blob/master/CHANGELOG.md) file ready for the new release.

3. Run the following command to perform the release using maven, ensure that you set the **new** and **next** release versions appropriately depending on the scope of the release (e.g. bug fixes, new features or fundamental modifications). 

    `mvn versions:set -DnewVersion=<release.version> versions:commit && git add . && git commit -m 'Update to <release.version> for release' && git tag -a release-<release.version> -m 'Release <release.version>' && mvn versions:set -DnewVersion=<next.version>-SNAPSHOT versions:commit && git add . && git commit -m 'Update to <next.version>-SNAPSHOT for development'`

4. Push the newly create tag and then when for a few minutes to ensure the Continuous Integration build starts.

    `git push --tags`

5. Push all changes to the repository.

    `git push`

6. Update the [Release Notes](https://github.com/CJSCommonPlatform/microservice_framework/releases) by copying the information from the [CHANGELOG.md](https://github.com/CJSCommonPlatform/microservice_framework/blob/master/CHANGELOG.md), see the previous release notes for desired format.
