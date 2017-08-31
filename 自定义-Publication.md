您可以定义自己的publications并使用它们来上传artifacts。 您需要更改`publications`属性的值以使用您的publications。 目前，bintray gradle插件只能理解“MavenPublication”类型的publications。 默认的`maven` publication是由这个插件创建的，定义如下：

```groovy
project.publishing {
  publications {
    maven(MavenPublication) {
      groupId project.publish.groupId
      artifactId project.publish.artifactId
      version project.publish.version

      artifacts.all(project).each {
        delegate.artifact it
      }

      from artifacts.from(project)
    }
  }
}
```

默认上传的工件是：

 *  `jar` 或者 `aar` library包含编译时配置的version。
 *  `jar` 包含源码的library。
 *  `jar` 从源码中编译出来的javadoc。

如果要在Android库项目中定义自己的publication，可以使用“AndroidArtifacts”类。 还有一个“JavaArtifacts”类可以用于“java”gradle插件的项目。

这些类提供了一个`from()`方法，它将返回一个“SoftwareComponent”，其中包含将要添加到pom中的必要依赖关系。 “Artifacts”类还提供了生成上述3个工件（jars＆aars）的方法，因此您可以轻松创建自己的publication（当然，使用不同的名称），并将其用于上传。