YAML::Old will become the module that supports the previous (buggy) YAML.pm
behavior for the future, for people or systems that rely on it.

We will make a new CPAN release of YAML::Old and get the repo in good shape.

Then we will make a dev release of YAML.pm that is just an API shell that calls
out to YAML::Old. After that we will make it also call out to new, more modern
YAML frameworks.

Over time, all the existing Perl YAML frameworks will be moved under the new
YAML.pm API, including YAML::XS and YAML::Syck.

## General Tasks

* Develop on master-new branch
* Get latest YAML.pm converted to YAML::Old, with tests passing.
* Upload new YAML::Old to CPAN
* Move master-new branch to master
* Think about getting yaml-pm issues moved over to yaml-old-pm



