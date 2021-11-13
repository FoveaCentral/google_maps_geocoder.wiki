# Governance

<!-- SPDX-License-Identifier: (MIT OR CC-BY-3.0+) -->

This document briefly describes "how we make decisions" for `GoogleMapsGeocoder`.

## Overall

In terms of
["governance models" (Gardler and Hanganu)](http://oss-watch.ac.uk/resources/governancemodels), GoogleMapsGeocoder is a bazaar—contributions are gladly welcomed from everyone. The project is led by a single technical lead designated by the project's author. The technical lead has final say on decisions (and thus is something of a "benevolent dictator"), but the technical lead is subject to being overruled or replaced by the project author. Also, since the project is FLOSS, the project can be forked; this ability to fork also provides a check against despotism. The technical lead's job is focus on doing what's best for this project, and the project's goal is to help the FLOSS community overall.

The technical lead has commit rights on the software, and administrative rights to the canonical distribution at Rubygems.org, and can add or remove those rights to others. Those with commit rights can make changes (subject to caveats described below) and accept changes (typically pull requests) submitted by others. These changes include changes to the process and contribution requirements.

## Process

We generally use the GitHub issue tracker and pull requests for managing changes. For details, including contribution requirements, see
[CONTRIBUTING.md](https://github.com/ivanoblomov/google_maps_geocoder/blob/master/.github/CONTRIBUTING.md). Note that we emphasize two-person review for anything other than low-risk contributions.

GoogleMapsGeocoder requires two-factor authentication (2FA). In addition, this project does not accept SMS as the second factor.

Issues that we have determined are especially important, particularly if they will take a while, are added to the "next" milestone (which identifies "what should be prioritized next").

We expect people to focus on improving the project, not attacking other people. Please strive to "Be excellent to each other." For more information, see our [Code of Conduct](../CODE_OF_CONDUCT.md).

## Current people

The current technical lead is the project author, Roderick Monje.

## See also

Project participation and interface:

* [CONTRIBUTING.md](../CONTRIBUTING.md) - How to contribute to this project
* [INSTALL.md](INSTALL.md) - How to install/quick start
* [roadmap.md](roadmap.md) - Overall direction of the project

Development processes and security:

* [requirements.md](requirements.md) - Requirements (what's it supposed to do?)
* [design.md](design.md) - Architectural design information
* [implementation.md](implementation.md) - Implementation notes
* [testing.md](testing.md) - Information on testing
* [security.md](security.md) - Why it's adequately secure (assurance case)
