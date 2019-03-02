## TODOS

### Finalization

- [ ] Create docs for finalization stage [#23](https://github.com/neos/release-process/issues/23)

  - Close Project board, Send Newsletter, Update Wikipedia

### Announcements

- [ ] Create docs for announcements [#24](https://github.com/neos/release-process/issues/24)

  - List of platforms that the release announcement needs to be published at.

- [ ] Create/Define boilerplate Text for announcement [#25](https://github.com/neos/release-process/issues/25)


### Neos.io housekeeping

- [ ] Create docs for Neos.io housekeeping [#26](https://github.com/neos/release-process/issues/26)
  - What information needs to updated on Neos.io?
  - Where to find?

### Externals

- [ ] Create list/criteria for relevant organizations that need to be notified about the new release [#27](https://github.com/neos/release-process/issues/27)
- [ ] Create recommondation for organization regarding maintenance status level (love, friendship, acquaintance, etc.) [#28](https://github.com/neos/release-process/issues/28)
- [ ] Create list of Flowpack packages that should be moved to the Neos namespace [#29](https://github.com/neos/release-process/issues/29)

### Smoke Testing

- [ ] Create list of (Neos|Flowpack).* packages (a.k.a. "important packages") that need to be tested with the new release [#30](https://github.com/neos/release-process/issues/30)
  - Define criteria / maintenance status level (love, friendship, acquaintance, etc.)
- [ ] Create automated tests
  - [ ] Create test for "Released version can be installed" [#31](https://github.com/neos/release-process/issues/31)
  - [ ] Create test for "Important packages can be installed" [#32](https://github.com/neos/release-process/issues/32)
  - [ ] Create test for "Changelog is visible on neos.readthedocs.io" [#33](https://github.com/neos/release-process/issues/33)
  - [ ] Create test for "Release build is green" [#34](https://github.com/neos/release-process/issues/34)
  - [ ] Create test for "Documentation is visible on neos.readthedocs.io" [#35](https://github.com/neos/release-process/issues/35)
  - [ ] Create test for "Split jobs are done" [#36](https://github.com/neos/release-process/issues/36)
- [ ] Document what to do, if any of the tests fail [#37](https://github.com/neos/release-process/issues/37)

### Release

- [ ] Document how/when to trigger Flow release [#38](https://github.com/neos/release-process/issues/38)
- [ ] Document how to trigger Neos release [#39](https://github.com/neos/release-process/issues/39)

### Documentation

- [ ] Document what documents need to be created and how to create them [#40](https://github.com/neos/release-process/issues/40)
  - Release Notes
  - Upgrade Instructions
  - Blog Post
  - Newsletter
- [ ] Create/Define boilerplate texts Release Notes and Upgrade Instructions [#41](https://github.com/neos/release-process/issues/41)

### Stabilization

- [ ] Create Test for "Branch build is green on Travis CI" [#60](https://github.com/neos/release-process/issues/60)
- [ ] Document what to do if Travis build fails [#61](https://github.com/neos/release-process/issues/61)
- [ ] Create test for "Build job for assets (JS/CSS) has finished" [#62](https://github.com/neos/release-process/issues/62)
- [ ] Document what to do if Asset build fails [#63](https://github.com/neos/release-process/issues/63)
- [ ] Document what to do if Changelog was upmerged [#64](https://github.com/neos/release-process/issues/64)
- [ ] Document how to update the login screen [#65](https://github.com/neos/release-process/issues/65)
- [ ] Document how to upmerge [#66](https://github.com/neos/release-process/issues/66)
  - Pitfalls
  - Acceptance criteria
- [ ] Automate creation of upmerge PRs [#67](https://github.com/neos/release-process/issues/67)

### Branching

- [ ] Create test for "Branch can be required as *-dev" [#46](https://github.com/neos/release-process/issues/46)
- [ ] Create test for ".travis.yml was updated" [#47](https://github.com/neos/release-process/issues/47)
- [ ] Create test for "FLOW_VERSION_BRANCH was updated" [#48](https://github.com/neos/release-process/issues/48)
- [ ] Create test for ".apigen.yml was updated" [#49](https://github.com/neos/release-process/issues/49)
- [ ] Create test for "index.html on neos.github.io was updated" [#50](https://github.com/neos/release-process/issues/50)
- [ ] Create test for "conf.py was updated" [#51](https://github.com/neos/release-process/issues/51)
- [ ] Document how to update .travis.yml [#52](https://github.com/neos/release-process/issues/52)
- [ ] Document how to update FLOW_VERSION_BRANCH [#53](https://github.com/neos/release-process/issues/53)
- [ ] Document how to update .apigen.yml [#54](https://github.com/neos/release-process/issues/54)
- [ ] Document how to update index.html on neos.github.io [#55](https://github.com/neos/release-process/issues/55)
- [ ] Document how to update conf.py [#56](https://github.com/neos/release-process/issues/56)
- [ ] Document branch format/schema and how to create the release branch [#57](https://github.com/neos/release-process/issues/57)
- [ ] Document how to handle changes on manifest files in collection sub-packages [#58](https://github.com/neos/release-process/issues/58)
- [ ] Create test for "Collection manifest is consistent with sub-package requirements" [#59](https://github.com/neos/release-process/issues/59)

### Initializing

- [ ] Document how to inititate vote on login screen [#42](https://github.com/neos/release-process/issues/42)
- [ ] Document how to determine release name [#43](https://github.com/neos/release-process/issues/43)
- [ ] Document how to initiate feature freeze [#44](https://github.com/neos/release-process/issues/44)
- [ ] Document how/when to announce feature freeze [#45](https://github.com/neos/release-process/issues/45)
  - Announce upcoming release branch
    - Reminder for PRs
    - Link to rules for contribution after feature freeze
  - Announce creation of release branch
    - Link to rules for contribution after feature freeze (Rebase bugfixes, Test branch XYZ, etc.)

### General

- [ ] Document / Visualize Release Process based on Event Storming Session [#68](https://github.com/neos/release-process/issues/68)
  - Document Major/Minor Release
  - Document Patch Release
- [ ] Define / Describe Release Manager Role [#69](https://github.com/neos/release-process/issues/69)
- [ ] Define / Describe PR Role [#70](https://github.com/neos/release-process/issues/70)
- [ ] Define / Describe Upmerger Role [#71](https://github.com/neos/release-process/issues/71)
- [ ] Create release tooling repository [#72](https://github.com/neos/release-process/issues/72)
- [ ] Move scripts / resources from BuildEssentials and Dev Distributions to release tooling repository [#73](https://github.com/neos/release-process/issues/73)

### On Next Release

- [ ] Organize Release Retrospective [#74](https://github.com/neos/release-process/issues/74)