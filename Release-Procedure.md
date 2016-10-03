# Release Procedure

1. Complete all merges into develop for new features/bug fixes
2. Switch to mastet, branch that into release/newversion
3. Merge develop into release/newversion
4. Update versions at the following locations
  - gradle.properties
  - it/GradleConsumers/gradle.properties
  - it/MavenConsumers/MavenAPK/pom.xml
  - ci/configureIt.sh
  - gradle/maven-support.gradle
5. `gradlew clean`
6. `gradlew install -Pprofile=ci`
7. `gradlew cC`
8. `gradlew site`
9. Commit all the changes
10. Merge from release/newversion into master
11. Goto https://github.com/chrisdoyle/gradle-fury/releases and click on `Draft a new Release` 
12. Copy the contents of rootDir/build/site/ into the orphan branch `gh-pages`. It's easier to have a second checkout/clone location. Then commit and push those changes to update the site.
13. Back to your original checkout location. Switch to `develop`. Merge `master` into `develop`. Update version numbers and commit.