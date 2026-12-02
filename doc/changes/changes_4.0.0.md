# Virtual Schema Shared Integration Tests 4.0.0, released 2026-12-02

Code name: Dependency security findings

## Summary

This release tracks three security findings in test dependencies.

## Breaking Changes

This project now requires Java 17 for building and using.

## Security

* #63: CVE-2026-132043 (number deserialization race condition) in dependency `org.eclipse:yasson:jar:3.0.4:test`.
* #61: CVE-2026-119078 (repeated Blake3 key derivation yields identical keys) in dependency `commons-codec:commons-codec:jar:1.19.0:test`.
* #59: CVE-2026-116486 (class loader type confusion) in dependency `org.objenesis:objenesis:jar:3.3:test`.

## Dependency Updates

### Compile Dependency Updates

* Updated `com.exasol:virtual-schema-common-java:18.1.0` to `18.1.1`
* Updated `org.junit.jupiter:junit-jupiter-api:5.14.4` to `6.1.3`
* Updated `org.junit.jupiter:junit-jupiter-params:5.14.4` to `6.1.3`

### Test Dependency Updates

* Updated `com.exasol:exasol-testcontainers:8.0.2` to `9.0.0`
* Updated `com.exasol:test-db-builder-java:4.0.3` to `5.0.0`
* Added `com.h2database:h2:2.4.240`
* Removed `org.apache.derby:derby:10.15.2.0`
* Updated `org.mockito:mockito-junit-jupiter:5.24.0` to `5.25.0`

### Plugin Dependency Updates

* Updated `com.exasol:error-code-crawler-maven-plugin:2.1.2` to `2.1.3`
* Updated `com.exasol:project-keeper-maven-plugin:5.7.7` to `5.8.2`
* Added `org.apache.maven.plugins:maven-dependency-plugin:3.11.0`
* Updated `org.apache.maven.plugins:maven-failsafe-plugin:3.6.0` to `3.6.1`
* Updated `org.apache.maven.plugins:maven-surefire-plugin:3.6.0` to `3.6.1`
* Updated `org.jacoco:jacoco-maven-plugin:0.8.15` to `0.8.16`
