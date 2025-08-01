FROM odoo:18.0

USER root

# Optional: install extra fonts, PDF tools
# Install font packages including those needed for wkhtmltopdf (.pfb fonts)
RUN apt-get update && apt-get install -y --no-install-recommends \
    fonts-dejavu \
    xfonts-75dpi \
    xfonts-base \
    fontconfig \
    gsfonts \
    texlive-fonts-recommended \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt /tmp/requirements.txt
RUN pip3 install --no-cache-dir --break-system-packages -r /tmp/requirements.txt

USER odoo
