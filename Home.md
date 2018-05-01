Welcome to the Maven-Notes wiki!

## POM Execution: 
We create pom file to run 
  
  <build>
		<plugins>
			<plugin>
				<groupId>org.codehaus.mojo</groupId>
				<artifactId>exec-maven-plugin</artifactId>
				<version>1.5.0</version>
				<executions>
					<execution>
						<phase>site</phase>
						<goals>
							<goal>java</goal>
						</goals>
					</execution>
				</executions>
				<configuration>
					<mainClass>com.hcsc.premdisc.rts.tools.RateTableConverter</mainClass>
					<arguments>
						<argument>${baseline}</argument>
						<argument>${rtsUser}</argument>
						<argument>${rtsPassword}</argument>
						<argument>${rtsUrl}</argument>
						<argument>${rtsBranch}</argument>						
					</arguments>
				</configuration>
			</plugin>
		</plugins>
	</build>
	<profiles>
		<profile>
			<id>idmethod-converter</id>
			<build>
				<plugins>
					<plugin>
						<groupId>org.codehaus.mojo</groupId>
						<artifactId>exec-maven-plugin</artifactId>
						<version>1.5.0</version>
						<executions>
							<execution>
								<phase>test</phase>
								<goals>
									<goal>java</goal>
								</goals>
							</execution>
						</executions>
						<configuration>
							<mainClass>com.hcsc.premdisc.rts.tools.IdMethodConverter</mainClass>
							<arguments>
								<argument>${baseline}</argument>
								<argument>${rtsUser}</argument>
								<argument>${rtsPassword}</argument>
								<argument>${rtsUrl}</argument>
								<argument>${rtsBranch}</argument>										
							</arguments>
						</configuration>
					</plugin>
				</plugins>
			</build>
		</profile>
	</profiles>
  </project>
  