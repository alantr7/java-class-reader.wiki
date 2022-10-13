### Getting started
```java
// Reads a Java class file at the specified path
ClassReader reader = new ClassReader(new FileInputStream(new File("PATH TO YOUR FILE")));
RawClass rawClass = reader.read();

// Wraps the raw class (loads names, signatures, descriptors, etc. for fields, methods, etc.)
ClassInfo klass = ClassWrapper.newBuilder().build().wrap(rawClass);
```

### Component
`Component` is a super class that contains fields and methods that are shared between Class, Field and Method objects.

```java
String getName();

AccessFlag[] getAccessFlags();

AttributeInfo[] getAttributes();

AnnotationInfo[] getAnnotationInfos();

Annotation[] getAnnotations();

Visibility getVisibility();
```