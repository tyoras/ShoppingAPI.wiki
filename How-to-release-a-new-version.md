## How to release a new version
* `git checkout dev`
* `git flow release start X.Y.Z`
* `git flow release publish X.Y.Z`
* bump version in pom.xml and docker/env.sh then commit with `vX.Y.Z` message
* `git flow release finish X.Y.Z`   
* `git push` 
* `git checkout master`
* `git push --tags`
* `mvn clean install`
* `docker push tyoras/shopping_api:X.Y.Z`
