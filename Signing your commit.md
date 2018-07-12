As much as npm is great and we all are glad it exists, it comes with it's own fair share of problems. If you read [this blog post](https://hackernoon.com/im-harvesting-credit-card-numbers-and-passwords-from-your-site-here-s-how-9a8cb347c5b5), you would have agreed with the author's POV.

Recently a [compromised version of `eslint-scope` was published](https://github.com/eslint/eslint-scope/issues/39#issuecomment-404533026) on npm with malicious code which steals npm credentials. What makes it really bad is that arbitrary code is running during install/post-install, and not just at runtime. This probably would not be an issue if npm was configured to verify that each and every package is signed properly. You can watch the updates [here](https://github.com/node-forward/discussions/issues/29).

What we can do is take precautions and hope for the best.
So the following guidelines are to be followed by the developers:
* Enable [two factor authentication](https://help.github.com/articles/about-two-factor-authentication)
* Always [sign your work](https://help.github.com/articles/signing-commits-with-gpg/)
* Look into the packages before installing for authenticity and community

Branch protection has been enabled for the `master` branch which while disabling force-pushes, also requires commits pushed to this branch to have verified signatures.

---

> **TIP:**
> * To configure your git client to sign commits by default for a local repository, run **`git config commit.gpgsign true`**.
> * To sign all commits by default in any local repository on your computer, run **`git config --global commit.gpgsign true`**.
