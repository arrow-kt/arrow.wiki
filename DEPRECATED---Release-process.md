**Release process**

Prerequisites:

- Have a Bintray account
- Be part of the [kategory organisation in Bintray](https://bintray.com/kategory)
- Have your Bintray API key

How to release to Bintray:

1. Remove the SNAPSHOT suffix of the `VERSION_NAME` in main `gradle.properties`. Bintray does not accept snapshot versions, and you will get it rejected.
2. Don't forget to update the version that appears in [README](https://github.com/kategory/kategory/blob/master/README.md) with `VERSION_NAME`
3. Do a commit with that version name in master and tag it with the release version, so a GitHub release can be done. Ideally, create some nice and beautiful release notes 🎉 
4. Make sure your credentials will be picked up. They will be searched in the environment variables `BINTRAY_USER` and `BINTRAY_API_KEY` or the project properties `bintrayUser` and `bintrayApiKey`
5. `./gradlew bintrayUpload -PdryRun=false`
6. Accept the new files in the Bintray website
7. After release, remember to bump the `VERSION_NAME` accordingly, and to add SNAPSHOT back 😄 