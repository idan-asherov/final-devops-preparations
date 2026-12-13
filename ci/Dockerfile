# 1: take the docker client from the official client image
FROM docker:cli AS dockercli

# 2: start from the Jenkins image we already use
FROM jenkins/jenkins:lts-jdk21

# 3: add only the docker client, no daemon
COPY --from=dockercli /usr/local/bin/docker /usr/local/bin/docker
