Docker images are built by Travis, depending on the branch. Travis builds docker images for two branches:

1. The `dev` branch - all commits which pass tests will generate a new `lpulles/petclinic:dev` image.
1. The `master` branch - all commits which pass tests will generate a new `lpulles/petclinic:master` image.