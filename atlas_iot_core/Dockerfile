ARG BUILD_FROM=ghcr.io/home-assistant/armv7-base:3.19
FROM ${BUILD_FROM}

# Install runtime dependencies (if any are missing on base image)
RUN apk add --no-cache \
    libstdc++ \
    libgcc

WORKDIR /usr/src/atlas-iot

# Copy AtlasIoT runtime files from the add-on folder into the image
COPY AtlasIOTCore /usr/src/atlas-iot/AtlasIOTCore
COPY AtlasIOTCore.pdb /usr/src/atlas-iot/AtlasIOTCore.pdb
COPY AtlasIoTMQTTCore.pdb /usr/src/atlas-iot/AtlasIoTMQTTCore.pdb
COPY AtlasIoTSQLLite.pdb /usr/src/atlas-iot/AtlasIoTSQLLite.pdb
COPY GPIOLibrary.pdb /usr/src/atlas-iot/GPIOLibrary.pdb
COPY SensorStandard.pdb /usr/src/atlas-iot/SensorStandard.pdb
COPY Alarms.pdb /usr/src/atlas-iot/Alarms.pdb
COPY appsettings.json /usr/src/atlas-iot/appsettings.json
COPY appsettings.Development.json /usr/src/atlas-iot/appsettings.Development.json
COPY wwwroot /usr/src/atlas-iot/wwwroot

# Expose the HTTP port AtlasIoTCore listens on (adjust if different)
EXPOSE 8080

# Home Assistant expects logs on stdout/stderr, AtlasIoTCore/Serilog
# should already be configured to log to console.

# Run the binary directly (self-contained ARMHF build)
CMD ["/usr/src/atlas-iot/AtlasIOTCore"]

