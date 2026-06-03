#!/bin/bash

# Exit immediately if a command exits with a non-zero status
set -e

echo "=== 1. Updating System & Installing Stack ==="
sudo dnf update -y
sudo dnf install -y httpd mariadb105-server php8.2 php8.2-mysqlnd php8.2-fpm php8.2-gd php8.2-xml unzip

echo "=== 2. Starting Services ==="
sudo systemctl enable --now httpd
sudo systemctl enable --now mariadb

echo "=== 3. Configuring Database ==="
# Secure variables for database configuration
DB_NAME="wordpress_db"
DB_USER="wp_user"
DB_PASS="YourSecurePassword" # Change this to a secure password

sudo mysql -u root <<EOF
CREATE DATABASE IF NOT EXISTS \`${DB_NAME}\`;
CREATE USER IF NOT EXISTS '${DB_USER}'@'localhost' IDENTIFIED BY '${DB_PASS}';
GRANT ALL PRIVILEGES ON \`${DB_NAME}\`.* TO '${DB_USER}'@'localhost';
FLUSH PRIVILEGES;
EOF

echo "=== 4. Setting Up Web Root Directory ==="
# Ensure the target directory exists and has correct baseline permissions
sudo mkdir -p /var/www/html
sudo chown -R ec2-user:apache /var/www/html
sudo chmod 2775 /var/www/html
find /var/www/html -type d -exec sudo chmod 2775 {} \;
find /var/www/html -type f -exec sudo chmod 0664 {} \;

echo "=== 5. Finalizing Environment ==="
sudo systemctl restart httpd

echo "========================================================"
echo " Setup complete! Next steps:"
echo " 1. Upload your zip file to /var/www/html/"
echo " 2. Run: unzip your-project.zip"
echo " 3. Configure your wp-config.php with:"
echo "    DB_NAME: $DB_NAME | DB_USER: $DB_USER"
echo "========================================================"
