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

- [ ] Create Test for "Branch build is green on Travis CI"
- [ ] Document what to do if Travis build fails
- [ ] Create test for "Build job for assets (JS/CSS) has finished"
- [ ] Document what to do if Asset build fails
- [ ] Document what to do if Changelog was upmerged
- [ ] Document how to update the login screen
- [ ] Document how to upmerge
  - Pitfalls
  - Acceptance criteria
- [ ] Automate creation of upmerge PRs

### Branching

- [ ] Create test for "Branch can be required as *-dev"
- [ ] Create test for ".travis.yml was updated"
- [ ] Create test for "FLOW_VERSION_BRANCH was updated"
- [ ] Create test for ".apigen.yml was updated"
- [ ] Create test for "index.html on neos.github.io was updated"
- [ ] Create test for "conf.py was updated"
- [ ] Document how to update .travis.yml
- [ ] Document how to update FLOW_VERSION_BRANCH
- [ ] Document how to update .apigen.yml
- [ ] Document how to update index.html on neos.github.io
- [ ] Document how to update conf.py
- [ ] Document branch format/schema and how to create the release branch
- [ ] Document how to handle changes on manifest files in collection sub-packages
- [ ] Create test for "Collection manifest is consistent with sub-package requirements"

### Initializing

- [ ] Document how to inititate vote on login screen
- [ ] Document how to determine release name
- [ ] Document how to initiate feature freeze
- [ ] Document how/when to announce feature freeze
  - Announce upcoming release branch
    - Reminder for PRs
    - Link to rules for contribution after feature freeze
  - Announce creation of release branch
    - Link to rules for contribution after feature freeze (Rebase bugfixes, Test branch XYZ, etc.)

### General

- [ ] Document / Visualize Release Process based on Event Storming Session
  - Document Major/Minor Release
  - Document Patch Release
- [ ] Define / Describe Release Manager Role
- [ ] Define / Describe PR Role
- [ ] Define / Describe Upmerger Role
- [ ] Create release tooling repository
- [ ] Move scripts / resources from BuildEssentials and Dev Distributions to release tooling repository

### On Next Release

- [ ] Organize Release Retrospective