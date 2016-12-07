# Welcome to the burp-retire-js wiki!

## Maven Plugin
###Basic Usage###
Example for .pom file:
`          <plugin>	 `
	  	`<groupId>com.h3xstream.retirejs</groupId>`
	  	 `<artifactId>retirejs-maven-plugin</artifactId>`
	  	 `<version>2.1.0</version>`
	  	 `<executions>`
	  	 	`<execution>`
	  	 	`<phase>package</phase>`
	  	 		`<goals>`
	  	 		`<goal>scan</goal>`
	  	 		`</goals>`
	  	 	`</execution>`
	  	 `</executions>`
	  `</plugin>`