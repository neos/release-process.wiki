## TODOS

### Finalization

- [ ] Create docs for finalization stage

Close Project board, Send Newsletter, Update Wikipedia

### Announcements

- [ ] Create docs for announcements

  - List of platforms that the release announcement needs to be published at.

- [ ] Create/Define boilerplate Text for announcement


### Neos.io housekeeping

- [ ] Create docs for Neos.io housekeeping
  - What information needs to updated on Neos.io?
  - Where to find?

### Externals

- [ ] Create list/criteria for relevant organizations that need to be notified about the new release
- [ ] Create recommondation for organization regarding maintenance status level (love, friendship, acquaintance, etc.)
- [ ] Create list of Flowpack packages that should be moved to the Neos namespace

### Smoke Testing

- [ ] Create list of (Neos|Flowpack).* packages (a.k.a. "important packages") that need to be tested with the new release
  - Define criteria / maintenance status level (love, friendship, acquaintance, etc.)
- [ ] Create automated tests
  - [ ] Create test for "Released version can be installed"
  - [ ] Create test for "Important packages can be installed"
  - [ ] Create test for "Changelog is visible on neos.readthedocs.io"
  - [ ] Create test for "Release build is green"
  - [ ] Create test for "Documentation is visible on neos.readthedocs.io"
  - [ ] Create test for "Split jobs are done"
- [ ] Document what to do, if any of the tests fail

### Release

- [ ] Document how/when to trigger Flow release
- [ ] Document how to trigger Neos release

### Documentation

- [ ] Document what documents need to be created and how to create them
  - Release Notes
  - Upgrade Instructions
  - Blog Post
  - Newsletter
- [ ] Create/Define boilerplate texts Release Notes and Upgrade Instructions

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