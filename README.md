# NextWork Web Project

A small Java web application packaged as a WAR file. It uses Maven for the build, a JSP page for the front end, and an AWS CodeBuild pipeline (`buildspec.yml`) that builds the WAR with dependencies from AWS CodeArtifact.

## Project layout

| Path | What it is |
|---|---|
| `pom.xml` | Maven WAR project: `com.nextwork.app:nextwork-web-project:1.0-SNAPSHOT`, Java 1.8 source and target, `maven-war-plugin` 3.4.0 |
| `src/main/webapp/index.jsp` | The JSP page served at the application root |
| `src/main/webapp/WEB-INF/` | Servlet-container configuration folder (the build does not require a `web.xml`) |
| `settings.xml` | Maven settings used by the CI build (`mvn -s settings.xml`) |
| `buildspec.yml` | AWS CodeBuild build specification |

## How the CI build works

`buildspec.yml` runs these steps:

1. **install:** uses the Amazon Corretto 17 runtime.
2. **pre_build:** reads the AWS account ID, requests a CodeArtifact authorization token and resolves the Maven repository endpoint for the `nextwork-devops-cicd` repository in the `nextwork` domain.
3. **build:** runs `mvn -s settings.xml clean package`.
4. **artifacts:** publishes `target/nextwork-web-project.war`.

The CodeBuild project needs an IAM role that allows `sts:GetCallerIdentity`, `codeartifact:GetAuthorizationToken` and `codeartifact:GetRepositoryEndpoint`.

## Build locally

```bash
mvn clean package
```

The WAR is written to `target/nextwork-web-project.war`. To use the same dependency source as CI, run `mvn -s settings.xml clean package` with the CodeArtifact repository reachable from your machine.

## Deploy

Copy `target/nextwork-web-project.war` into the `webapps` folder of any Servlet container, for example Apache Tomcat, then open the application at `http://localhost:8080/nextwork-web-project/`.

## Notes

- The compiler level is Java 8 (`pom.xml`) while the CI runtime is Corretto 17 (`buildspec.yml`).
- This is a learning project to practise a Java web build on AWS. It is not a production application.

## Author

**Manicharan Ravi** · IT Specialist & Cloud Engineer · Mainz, Germany
[Portfolio](https://manicharan0485.github.io) · [LinkedIn](https://linkedin.com/in/manicharan-ravi) · [GitHub](https://github.com/manicharan0485)
