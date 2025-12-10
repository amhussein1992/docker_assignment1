# Use a lightweight base image with a Java Runtime Environment (JRE)
# OpenJDK is a standard choice. 'jre-slim-focal' provides a minimal, secure base.
FROM gradle:ubi9

# Set the working directory inside the container
WORKDIR /app

# Copy the executable JAR file from the host build directory into the container
# The name 'gradle-simple-app-1.0.0.jar' is specific to the assignment.
COPY build/libs/gradle-simple-app-1.0.0.jar app.jar

# Expose the port on which the application listens (as specified in the run command)
# This is documentation and doesn't actually publish the port.
EXPOSE 8080

# Define the command to run the application when the container starts
# This is the same command used to run it locally.
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
