FROM odoo:16.0

# Copiar el código fuente local
COPY ../odoo /usr/src/odoo

# Instalar dependencias adicionales si hace falta
RUN pip install --no-cache-dir -r /usr/src/odoo/requirements.txt