# Stage 1: Load the project
FROM ghcr.io/ba-st/pharo-loader:v14.0.1 AS loader

COPY --chown=pharo:users ./source ./source
COPY --chown=pharo:users ./.git/ ./.git/
RUN pharo metacello install gitlocal://./source \
  WillowAuth0 --groups Demo

# Stage 2: Copy the Pharo image into the base
FROM ghcr.io/ba-st/launchpad:v9

COPY --from=loader /opt/pharo/Pharo.image ./
CMD [ "launchpad-start", "willow-auth0-demo" ]
