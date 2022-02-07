As the OrbisGIS platform is composed of java/groovy projects using the maven tool to manage the life cycles, orbisparents has been created in order to have a common base and ensure the compatibility of the project.

## Versionning

The version numbers should follow this pattern : `Major`.`Minor`.`Revision[-Qualifier]`

- `Revision` is changed after each bug fix and update, which are not adding new function or feature.
- `Minor` is changed after each function or feature adding without loss of compatibility with previous version.
- `Major` is changed after each structural change or compatibility loss.
- Optional `Qualifier` which can take one of these values :
        `SNAPSHOT` for in-dev version.
        `RC-X` for release candidate version. All of its dependencies or plugin should be at the RC or Release state.
        Nothing for release version. All of its dependencies or plugin should be at the Release state.

Each minor version should have its own branch in order to be able to do bug fix on each version.

## Dependencies

All the dependencies should be set on orbisparents in order to ensure that all subproject share the same dependencies and are compatible.
On a specific projects' snapshot, a version can be overloaded in order to test new version and feature, but this version update should be done on orbisparent for the RC/Release projects' versions.