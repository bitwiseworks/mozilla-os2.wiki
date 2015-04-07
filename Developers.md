This section contains information related to developing Mozilla on OS/2.

# Repository Structure

The original Mozilla source code is hosted in a Mercury repository located here: http://hg.mozilla.org/releases/. Since at the time of starting the OS/2 repository of Mozilla there was no reliable git mirror, it was decided to create a clean git repository and import the upstream source code using the tarballs taken from the link above. At the present time, only the ESR (extended support) releases are imported from upstream due to the limited amount of resources available to work on the OS/2 port.

There are the following branches in the OS/2 repository:
- **`vendor-esr`**: This is where the original ESR source tarballs are imported to (NN is the major ESR release number). After each new import a tag is created in the form `FIREFOX_NN_X_Yesr_RELEASE` where NN is the major ESR release number and X and Y are the minor and build numbers, respectively.
- **`master`**: This is where the current OS/2 development takes place. After a new upstream release is imported to `vendor-esr`, it is merged here. When a new OS/2 release of the given upstream release is made, a tag in the form `FIREFOX_NN_X_Yesr_RELEASE_OS2_ZZZ` is created where ZZZ is the OS/2 release status (Alpha, Beta or GA).
- **`esrNN`**: This is the OS/2 branch that matches the given ESR line. These branches are created from `master` right before it is updated to a new major ESR release. They are meant to be used as hot-fix (maintenance) branches for possible updates to the previous ESR releases. Note that there is no branch for the current ESR release (because it is being worked on on `master`).