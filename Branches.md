If you do not sure which branch you should choose. Please choose release branch.
here is detailed explain:

**master**:
legacy LGPL licensed branch, we will rename it to legacy after apache branch stabled.

**apache**:
develop branch, we will rename it to master after when stabled. We start pull request on this branch. Small(base on side effect may introduced) commits will push to it after code review. Large commits push to it after QA’s verification.QA and our internal daily regression will cover this branch. QA will periodic test it.

**release**:
It’s a stable branch. You should always get this branch for production release. We never check in commits on this branch. We will fast forward this branch to master when QA tested it. We always cut release on this branch.
