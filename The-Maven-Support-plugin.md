# The Maven Support Plugin

This was one of the first plugins that we (well Chris really) wrote. It addresses the following deficiencies within the gradle ecosystem.

- Well defined POM files for all types of artifacts with classifiers and types
   - Name, description, organization, licenses, developers, year inception, packaging, dependencies (and exclusions), and test dependencies.
- Javadocs and source jars, with variants support
- Local maven publish of AARs, APKs, and everything else with variants

Later on, we added support for
- Publishing with PGP signatures to maven central
- Javadocs with doc-info and with graphviz uml diagram support
- War, Zip, distribution and more support (with pom's)
- Skip publish setting
  