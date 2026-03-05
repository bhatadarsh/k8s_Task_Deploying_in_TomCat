# Use official Tomcat base image
FROM tomcat:9.0-jre8

# Set working directory
WORKDIR /usr/local/tomcat

# Remove default webapps
RUN rm -rf webapps/*

# Copy your WAR file to Tomcat webapps directory
COPY target/docker-java-sample-webapp-1.0-SNAPSHOT.war webapps/ROOT.war

# Expose port 8080
EXPOSE 8080

# Start Tomcat
CMD ["catalina.sh", "run"]
