# CDP ECO Branching/Tagging/Versioning Best Practices

## Branching

Use the ‘master’ branch for in-progress release enhancements. For an
additional layer, the Gitflow model could be used with a 'develop'
branch being used for in-progress release enhancements. The 'develop'
branch contents would then be merged into 'master' when ready to create
a release candidate with the potential of being deployed to production.

For each enhancement/user story, create a feature branch from ‘master’
(or from 'develop' or appropriate release branch if enhancing an already
deployed version). Feature branch name should be
meaningful/self-descriptive or include the story number.

Release branch name format = release/vX.Y (i.e. release/v1.0)

For production bug fixes, create a bugfix branch from the appropriate
release branch. If it doesn’t already exist, the release branch should
be created from the appropriate Tag of the deployed version to be fixed.

When code enhancements are complete, has been successfully unit tested
and committed to the feature or bugfix branch, a pull request should be
created to gain review approval from at least one other member of the
team (2+ is suggested). When approved by at least one person (though all
approvers is preferable), the changes should be merged back to the
corresponding master or release branch. If merging back to a release
branch, evaluation must be performed by the developer to determine if
those same code changes should also be merged back into master as is, an
alternate version of the changes or not at all, depending on the
differing state of the versions of impacted code. Bottom line, make sure
any bug fixes are also represented in master so the defect does not get
reintroduced in future releases.

When enhancing a release branch, ensure that the patch version has been
incremented higher than the deployed version either manually or
automatically via the deployment process.

It is strongly encouraged to perform frequent bite-sized commits to the
local repository (perhaps with each successful round of code & unit
testing), with occasional-to-frequent pushes to the remote repository.

## Versioning

POM Version Format = X.Y.Z-SNAPSHOT (X Major, Y Minor, Z Patch)

At the start of a release development cycle (i.e. per sprint, every
other sprint, etc.), set the application pom version (or appropriate
version file if not Maven) to the appropriate version. Ensure the major
or minor version has been incremented since the last production
deployment version (unless already working from an existing release
branch). This is important to allow for branching from a tag in the
future in order make production fixes/updates in parallel with an
in-progress enhancement release development effort in ‘master’ branch.

Increment major version if major/significant enhancements are planned
(i.e. incompatible API changes

Increment minor version if planned enhancements are not significant
(i.e. backwards compatible changes)

Increment patch version if performing bug fixes (i.e. backwards
compatible bug fixes)

Refer to **[Semantic Versioning](https://semver.org/)**for additional
versioning direction.

## Tagging

Create a Tag when building a package to be deployed.

Use a tag name format that is meaningful and unique. Use values that can
easily be used to trace back to the source and process that was used to
create the tag.

Tag Name Format = &lt;service&gt;-&lt;POM version&gt;-&lt;uniqueId…&gt;
(i.e. inventoryms-1.0.15-12345678)

## ECO

An ECO Pipeline should exist for each branch wanting to build/deploy
from (i.e. master, release/v1.0, etc.).

When creating a release branch, it is a good time to create the ECO
Pipeline by cloning the created automatically at time of Generate, which
points to the ‘master’ branch. This newly cloned pipeline should be
named &lt;serviceName&gt;-&lt;branchName&gt; (i.e. inventoryms-v1.0)

After the branch is created in CodeCloud, also run the Jenkins job’s
‘Scan Multibranch Pipeline Now’ menu item.

For more details, check out **[How to configure branch in
ECO](How_to_configure_branch_in_ECO)**
