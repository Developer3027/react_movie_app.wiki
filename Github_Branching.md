# Branching

In building this app, it is structured in such a way as to copy and practice professional team environments and workflows. This app uses Circle CI which was another big reason why branching is so important.

There are three environments.
  * Develop Branch - Used as the workhorse branch or the local environment. Building of features push to this branch.
  * Staging Branch - Used for display and review for share holders and such. This branch is for testing and review before production.
  * Main Branch - Used as production branch. Once all test are complete and all reviews are complete, push from staging.
  
The Development branch was made default upon creation of the repo.

## Work Flow

* Create feature branch for feature to be worked on locally. Once reviewed by dev and tested, push to dev for dev review. Circle CI will automate.
* Once dev is good to go, merge to staging. Staging is for review by stakeholders or project managers. Circle CI will automate.
* Once the staging has been approved the branch can be merged with the Main branch for production. Circle CI automate.