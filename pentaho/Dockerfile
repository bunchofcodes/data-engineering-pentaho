FROM eclipse-temurin:11-jdk-jammy

ENV PDI_BUILD=9.4.0.0-343
ENV PDI_HOME=/opt/pentaho
ENV HOME=/home/pentaho
ENV KETTLE_HOME=/home/pentaho/.kettle

RUN apt-get update && apt-get install -y \
    wget \
    unzip \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Create Pentaho user & home
RUN useradd -m pentaho \
    && mkdir -p ${KETTLE_HOME} \
    && chown -R pentaho:pentaho /home/pentaho

WORKDIR /tmp
RUN wget -O pdi.zip "https://github.com/ambientelivre/legacy-pentaho-ce/releases/download/pdi-ce-9.4.0.0-343/pdi-ce-9.4.0.0-343.zip" \
    && unzip pdi.zip \
    && mv data-integration ${PDI_HOME} \
    && rm -rf /tmp/*

RUN chown -R pentaho:pentaho ${PDI_HOME}

USER pentaho
WORKDIR ${PDI_HOME}

CMD ["tail", "-f", "/dev/null"]
