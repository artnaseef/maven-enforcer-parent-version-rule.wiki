# Maven Enforcer Parent Version Rule

Rule for the Maven Enforcer Plugin that verifies the versions of module parents match the version of the module itself
to ensure consistency across a multi-module project.

# Motivation

While merging a highly active project against a local copy containing new artifacts, a challenging issue took several hours of diagnosis to track down.  Running a java program out of Intellij, the program reported a ClassNotFoundException during spring context initialization.  After spending hours tracking the problem down to missing artifacts in the classpath, and a POM that correctly called out the dependency, it turned out that Intellij didn't properly add the new artifact to the classpath.

The root cause was a version mismatch.  The newly updated parent POM (and the rest of the upstream POMs) were updated to a newer version, while the locally added modules were still using an older version.

After searching for a way to automatically detect this mismatch, and failing to find one, this plugin was written.

# Use
## Example Rule Definition
    <parentVersionRule implementation="com.artnaseef.ParentVersionRule">
        <ignore>
            <value>my-project-parent</value>
        </ignore>
    </parentVersionRule>


## Example Dependency Specification for Enforcer Plugin
    <dependencies>
        <dependency>
            <groupId>com.artnaseef</groupId>
            <artifactId>maven-enforcer-parent-version-rule</artifactId>
            <version>1.0.0</version>
        </dependency>
    </dependencies>


## Full Maven Enforcer Plugin Example Setup

    <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-enforcer-plugin</artifactId>
        <version>${enforcer.plugin.version}</version>
        <dependencies>
            <dependency>
                <groupId>com.artnaseef</groupId>
                <artifactId>maven-enforcer-parent-version-rule</artifactId>
                <version>1.0.0-SNAPSHOT</version>
            </dependency>
        </dependencies>
        <executions>
            <execution>
                <id>enforce-java</id>
                <goals>
                    <goal>enforce</goal>
                </goals>
                <configuration>
                    <rules>
                        <requireJavaVersion>
                            <version>[1.8,1.9)</version>
                        </requireJavaVersion>

                        <reactorModuleConvergence>
                            <message>Please check module versions and parents</message>
                        </reactorModuleConvergence>

                        <parentVersionRule implementation="com.artnaseef.ParentVersionRule">
                            <ignore>
                                <value>my-project-parent</value>
                            </ignore>
                        </parentVersionRule>
                    </rules>
                </configuration>
            </execution>
        </executions>
    </plugin>

