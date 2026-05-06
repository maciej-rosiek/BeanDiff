# BeanDiff

A lightweight Java library for comparing beans (objects with getter/setter methods). BeanDiff identifies differences between two objects by comparing their properties.

## Overview

BeanDiff provides two modes of comparison:

- **Values comparison** (`BeanDiff.ofValues()`): Compares the actual values of bean properties
- **Instance comparison** (`BeanDiff.newInstance()`): Compares object instance references

## Installation

Add BeanDiff as a Maven dependency:

```xml
<dependency>
    <groupId>BeanDiff</groupId>
    <artifactId>BeanDiff</artifactId>
    <version>0.2</version>
</dependency>
```

Or download the JAR from the releases page.

## Requirements

- Java 1.5 or higher
- JUnit 4.8.1 (for testing)
- Google Guava 13.0.1

## Usage

### Comparing Beans by Values

```java
MyTestBean left = new MyTestBean();
left.setBar(1);
left.setFoo("asdf");

MyTestBean right = new MyTestBean();
right.setBar(1);

BeanDiffer<MyTestBean> diff = BeanDiff.ofValues();
BeanDiffResult result = diff.of(left, right);

// Get the list of fields that differ
Set<ComparableBeanProperty> mismatches = result.getMismatchingFields();
```

### Comparing Beans by Instance

```java
MyTestBean left = new MyTestBean();
left.setBar(1);
left.setFoo("asdf");

BeanDiffer<MyTestBean> diff = BeanDiff.newInstance();
BeanDiffResult result = diff.of(left, left); // Compare with itself
```

## API

### BeanDiff

The main entry point class providing factory methods:

- `BeanDiff.ofValues()` - Creates a values-based comparator
- `BeanDiff.newInstance()` - Creates an instance-based comparator

### BeanDiffer

The core interface for performing comparisons:

- `BeanDiffer.of(T left, T right)` - Compares two beans and returns the result

### BeanDiffResult

The result object containing:

- `getMismatchingFields()` - Returns a set of `ComparableBeanProperty` objects representing the differences

## Building

Build the project with Maven:

```bash
mvn package
```

Run tests:

```bash
mvn test
```

## License

MIT License
