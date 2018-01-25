# Code Climate Configuration
Our use of Code Climate is described in [the configuration file]
(https://github.com/dickschoeller/gedbrowser/blob/development/.codeclimate.yml).

## Engines Used

* Markdown Lint
* Fixme
* Checkstyle
* PMD

## Exclusions

* Configuration files
* Test sources

It is worth commenting on test source exclusion. While it would be nice to include
analysis of test sources, there are a few ways in which they often violate the
rules described for static code analysis. Because there is not a mechanism for
configuring analysis of tests differently from the analysis of application source,
we have suppressed analysis of tests.

## Non-default Settings

### Similar Code Check
We have chosen to disable the "similar code" check. This seems to latch on to
blocks of code that are relatively small, and of unavoidable similarity. We
have found that the similarity checks done by PMD are more than adequate for
our needs.

### Identical Code Check
We extended the threshold for the "identical code" check. Again, the defaults
were catching code that was unavoidably identical, like Spring boiler plate.
By increasing the threshold, those sorts of matches are skipped and the more
meaningful ones are still found.

### Return Statement Check
The "return statement" check is abhorrent. Additional returns are typically
an indication of the effective use of "guard clauses". These so greatly
improve readability, that we don't want any encouragement to omit them.

## Links
* [Advanced Configuration](https://docs.codeclimate.com/docs/advanced-configuration)
* [Maintainability](https://docs.codeclimate.com/docs/maintainability)
