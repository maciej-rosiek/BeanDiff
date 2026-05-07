# BeanDiff

A lightweight Java library for comparing JavaBeans and detecting property differences.

## Overview

BeanDiff uses reflection and Java Beans introspection to deeply compare two objects and identify which properties differ between them. It's useful for auditing, testing, data validation, and detecting changes in complex object hierarchies.

## Features

- **Deep comparison** of JavaBeans and complex objects
- **Recursive property inspection** for nested objects
- **Collection support** for comparing lists, sets, and other iterables
- **Flexible comparison strategies** with different diff algorithms
- **Detailed mismatch reporting** with property paths and values

## Installation

Add BeanDiff to your Maven project:

```xml
<dependency>
    <groupId>BeanDiff</groupId>
    <artifactId>BeanDiff</artifactId>
    <version>0.2</version>
</dependency>
```

## Quick Start

### Basic Usage

```java
import de.h7r.beandiff.BeanDiff;
import de.h7r.beandiff.BeanDiffResult;
import de.h7r.beandiff.internal.BeanDiffer;

// Create two objects to compare
Person person1 = new Person("John", 30);
Person person2 = new Person("John", 31);

// Compare using values strategy
BeanDiffer<Person> differ = BeanDiff.ofValues();
BeanDiffResult result = differ.of(person1, person2);

// Get mismatching fields
if (!result.getMismatchingFields().isEmpty()) {
    result.getMismatchingFields().forEach(field -> {
        System.out.println("Difference found at: " + field.getPath());
        System.out.println("Left: " + field.getLeft());
        System.out.println("Right: " + field.getRight());
    });
}
```

## Comparison Strategies

BeanDiff offers two comparison strategies:

### ValuesBeanDiffer
Uses the default Java `equals()` method for comparing property values.

```java
BeanDiffer<T> differ = BeanDiff.ofValues();
BeanDiffResult result = differ.of(obj1, obj2);
```

### InstanceBeanDiffer
Creates new instances for comparison (useful for specific comparison semantics).

```java
BeanDiffer<T> differ = BeanDiff.newInstance();
BeanDiffResult result = differ.of(obj1, obj2);
```

## How It Works

1. **Introspection**: Examines the bean properties using Java Beans introspection
2. **Recursive Comparison**: Recursively compares properties and nested objects
3. **Collection Handling**: Detects differences in collections and iterables
4. **Result Aggregation**: Compiles all mismatches into a `BeanDiffResult`

## Result Details

The `BeanDiffResult` contains:
- **Mismatching Fields**: A set of `ComparableBeanProperty` objects, each containing:
  - `path`: Property location (e.g., "address.zipCode" for nested properties, "items[0]" for collections)
  - `left`: Value from the first object
  - `right`: Value from the second object
  - `isMatching()`: Whether the property matches

## Requirements

- Java 1.5+
- Maven 2.0+

## Dependencies

- Guava 13.0.1+ (for collection utilities)
- JUnit 4.8.1+ (for testing)

## License

This project is open source and available under an unspecified license.
