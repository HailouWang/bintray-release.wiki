与自定义工件类似，您可以定义将与标准artifacts一起发布的其他artifacts。

```java
import com.novoda.gradle.release.*

def fooJarPublish(String publicationName, Project project) {
    project.task(publicationName + 'FooJar', type: Jar) {
        classifier = 'foo'
        from sourceSets.main.output
    }
}

publish {
    ...
    dryRun = true

    publishing {
        publications {
            fooPublication(MavenPublication) {
                groupId project.publish.groupId
                artifactId project.publish.artifactId
                publishVersion project.publish.publishVersion

                Artifacts artifacts = new JavaArtifacts()
                (artifacts.all(it.name, project) + fooJarPublish(it.name, project)).each {
                    delegate.artifact it
                }
                from artifacts.from(project)
            }
        }
    }

    publications = ['fooPublication']
}
```