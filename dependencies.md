<!-- @formatter:off -->
# Dependencies

## Compile Dependencies

| Dependency                                             | License                          |
| ------------------------------------------------------ | -------------------------------- |
| [Matcher for SQL Result Sets][0]                       | [MIT License][1]                 |
| [SnakeYAML][2]                                         | [Apache License, Version 2.0][3] |
| [error-reporting-java][4]                              | [MIT License][5]                 |
| [JUnit Jupiter API][6]                                 | [Eclipse Public License v2.0][7] |
| [JUnit Jupiter Params][6]                              | [Eclipse Public License v2.0][7] |
| [Hamcrest][8]                                          | [BSD-3-Clause][9]                |
| [Common module of Exasol Virtual Schemas Adapters][10] | [The MIT License (MIT)][11]      |

## Test Dependencies

| Dependency                                 | License                      |
| ------------------------------------------ | ---------------------------- |
| [Test containers for Exasol on Docker][12] | [MIT License][13]            |
| [SLF4J JDK14 Provider][14]                 | [MIT][15]                    |
| [Test Database Builder for Java][16]       | [MIT License][17]            |
| [mockito-junit-jupiter][18]                | [MIT][19]                    |
| [H2 Database Engine][20]                   | [MPL 2.0][21]; [EPL 1.0][22] |

## Plugin Dependencies

| Dependency                                              | License                                       |
| ------------------------------------------------------- | --------------------------------------------- |
| [SonarQube Scanner for Maven][23]                       | [GNU LGPL 3][24]                              |
| [Apache Maven Toolchains Plugin][25]                    | [Apache-2.0][26]                              |
| [Apache Maven Compiler Plugin][27]                      | [Apache-2.0][26]                              |
| [Apache Maven Enforcer Plugin][28]                      | [Apache-2.0][26]                              |
| [Maven Flatten Plugin][29]                              | [Apache Software License][26]                 |
| [Project Keeper Maven plugin][30]                       | [The MIT License][31]                         |
| [org.sonatype.ossindex.maven:ossindex-maven-plugin][32] | [ASL2][3]                                     |
| [Maven Surefire Plugin][33]                             | [Apache-2.0][26]                              |
| [Versions Maven Plugin][34]                             | [Apache License, Version 2.0][26]             |
| [duplicate-finder-maven-plugin Maven Mojo][35]          | [Apache License 2.0][36]                      |
| [Apache Maven Artifact Plugin][37]                      | [Apache-2.0][26]                              |
| [Apache Maven Deploy Plugin][38]                        | [Apache-2.0][26]                              |
| [Apache Maven Source Plugin][39]                        | [Apache-2.0][26]                              |
| [Apache Maven Javadoc Plugin][40]                       | [Apache-2.0][26]                              |
| [spdx-maven-plugin Maven Plugin][41]                    | [The Apache Software License, Version 2.0][3] |
| [Build Helper Maven Plugin][42]                         | [The MIT License][43]                         |
| [Apache Maven GPG Plugin][44]                           | [Apache-2.0][26]                              |
| [Central Publishing Maven Plugin][45]                   | [The Apache License, Version 2.0][26]         |
| [Apache Maven Dependency Plugin][46]                    | [Apache-2.0][26]                              |
| [Maven Failsafe Plugin][47]                             | [Apache-2.0][26]                              |
| [JaCoCo :: Maven Plugin][48]                            | [EPL-2.0][49]                                 |
| [error-code-crawler-maven-plugin][50]                   | [MIT License][51]                             |
| [Git Commit Id Maven Plugin][52]                        | [GNU Lesser General Public License 3.0][53]   |
| [Apache Maven Clean Plugin][54]                         | [Apache-2.0][26]                              |
| [Apache Maven Resources Plugin][55]                     | [Apache-2.0][26]                              |
| [Apache Maven Install Plugin][56]                       | [Apache-2.0][26]                              |
| [Apache Maven Site Plugin][57]                          | [Apache-2.0][26]                              |

[0]: https://github.com/exasol/hamcrest-resultset-matcher/
[1]: https://github.com/exasol/hamcrest-resultset-matcher/blob/main/LICENSE
[2]: https://codeberg.org/snakeyaml/snakeyaml
[3]: http://www.apache.org/licenses/LICENSE-2.0.txt
[4]: https://github.com/exasol/error-reporting-java/
[5]: https://github.com/exasol/error-reporting-java/blob/main/LICENSE
[6]: https://junit.org/
[7]: https://www.eclipse.org/legal/epl-v20.html
[8]: http://hamcrest.org/JavaHamcrest/
[9]: https://raw.githubusercontent.com/hamcrest/JavaHamcrest/master/LICENSE
[10]: https://github.com/exasol/virtual-schema-common-java/
[11]: https://github.com/exasol/virtual-schema-common-java/blob/main/LICENSE
[12]: https://github.com/exasol/exasol-testcontainers/
[13]: https://github.com/exasol/exasol-testcontainers/blob/main/LICENSE
[14]: http://www.slf4j.org
[15]: https://opensource.org/license/mit
[16]: https://github.com/exasol/test-db-builder-java/
[17]: https://github.com/exasol/test-db-builder-java/blob/main/LICENSE
[18]: https://github.com/mockito/mockito
[19]: https://opensource.org/licenses/MIT
[20]: https://h2database.com
[21]: https://www.mozilla.org/en-US/MPL/2.0/
[22]: https://opensource.org/licenses/eclipse-1.0.php
[23]: https://docs.sonarsource.com/sonarqube-server/latest/extension-guide/developing-a-plugin/plugin-basics/sonar-scanner-maven/sonar-maven-plugin/
[24]: http://www.gnu.org/licenses/lgpl.txt
[25]: https://maven.apache.org/plugins/maven-toolchains-plugin/
[26]: https://www.apache.org/licenses/LICENSE-2.0.txt
[27]: https://maven.apache.org/plugins/maven-compiler-plugin/
[28]: https://maven.apache.org/enforcer/maven-enforcer-plugin/
[29]: https://www.mojohaus.org/flatten-maven-plugin/
[30]: https://github.com/exasol/project-keeper/
[31]: https://github.com/exasol/project-keeper/blob/main/LICENSE
[32]: https://sonatype.github.io/ossindex-maven/maven-plugin/
[33]: https://maven.apache.org/surefire/maven-surefire-plugin/
[34]: https://www.mojohaus.org/versions/versions-maven-plugin/
[35]: https://basepom.github.io/duplicate-finder-maven-plugin
[36]: http://www.apache.org/licenses/LICENSE-2.0.html
[37]: https://maven.apache.org/plugins/maven-artifact-plugin/
[38]: https://maven.apache.org/plugins/maven-deploy-plugin/
[39]: https://maven.apache.org/plugins/maven-source-plugin/
[40]: https://maven.apache.org/plugins/maven-javadoc-plugin/
[41]: https://github.com/spdx/spdx-maven-plugin
[42]: https://www.mojohaus.org/build-helper-maven-plugin/
[43]: https://spdx.org/licenses/MIT.txt
[44]: https://maven.apache.org/plugins/maven-gpg-plugin/
[45]: https://central.sonatype.org
[46]: https://maven.apache.org/plugins/maven-dependency-plugin/
[47]: https://maven.apache.org/surefire/maven-failsafe-plugin/
[48]: https://www.jacoco.org/jacoco/trunk/doc/maven.html
[49]: https://www.eclipse.org/legal/epl-2.0/
[50]: https://github.com/exasol/error-code-crawler-maven-plugin/
[51]: https://github.com/exasol/error-code-crawler-maven-plugin/blob/main/LICENSE
[52]: https://github.com/git-commit-id/git-commit-id-maven-plugin
[53]: http://www.gnu.org/licenses/lgpl-3.0.txt
[54]: https://maven.apache.org/plugins/maven-clean-plugin/
[55]: https://maven.apache.org/plugins/maven-resources-plugin/
[56]: https://maven.apache.org/plugins/maven-install-plugin/
[57]: https://maven.apache.org/plugins/maven-site-plugin/
