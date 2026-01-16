# Use the OWASP Zap automation framework to scan OWASP Juice Shop using Docker and Docker Compose

    This is an example project that will allow you to use OWASP ZAP automation via a yml file to scan the OWASP Juice Shop.

    This only requires that you have docker compose installed to run as both the Zap and Juice Shop hosting processes 
    will run in docker containers. The docker compose up command will pull both images if you don't already have them.

## To run this project:

    docker compose up

## To use the Zap automation on another target

    Specify the URL of the target in the zap.yml file