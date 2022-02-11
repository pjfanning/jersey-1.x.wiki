* -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/
* -Durl=https://oss.sonatype.org/content/repositories/snapshots
 
mvn gpg:sign-and-deploy-file -DpomFile=target/jersey-json-1.20-SNAPSHOT.pom -Dfile=target/jersey-json-1.20-SNAPSHOT.jar -Dsources=target/jersey-json-1.20-SNAPSHOT-sources.jar -Djavadoc=target/jersey-json-1.20-SNAPSHOT-javadoc.jar -Durl=https://oss.sonatype.org/content/repositories/snapshots -DrepositoryId=sonatype-nexus-staging