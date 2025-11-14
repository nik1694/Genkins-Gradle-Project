# GradleProject (imsjar)

This is a minimal Java Gradle project configured so the produced JAR is named `imsjar.jar`.

Build (requires Gradle installed):

```powershell
gradle clean build
```

After a successful build the runnable JAR will be at:

```
build\libs\imsjar.jar
```

Run:

```powershell
java -jar build\libs\imsjar.jar
```

If you don't have a system Gradle, generate a wrapper first (optional):

```powershell
gradle wrapper
./gradlew.bat build
```
