

This comprehensive guide will walk you through the complete installation and deployment process for the Grozzery multi-vendor grocery delivery platform.

## 📋 **Table of Contents**

1. [System Requirements](#system-requirements)
2. [Local Development Setup](#local-development-setup)
3. [Production Deployment](#production-deployment)
4. [Environment Configuration](#environment-configuration)
5. [Database Setup](#database-setup)
6. [Google Maps API Setup](#google-maps-api-setup)
7. [SSL and Security](#ssl-and-security)
8. [Performance Optimization](#performance-optimization)
9. [Monitoring and Maintenance](#monitoring-and-maintenance)
10. [Troubleshooting](#troubleshooting)

---

## 🖥️ **System Requirements**

### **Minimum Requirements**
- **PHP**: 8.2 or higher
- **Composer**: 2.0 or higher
- **Node.js**: 18.0 or higher
- **NPM**: 8.0 or higher
- **MySQL**: 8.0 or higher
- **Web Server**: Apache 2.4+ or Nginx 1.18+
- **Memory**: 2GB RAM minimum
- **Storage**: 10GB available space

### **Recommended Requirements**
- **PHP**: 8.3 or higher
- **Composer**: 2.6 or higher
- **Node.js**: 20.0 LTS or higher
- **NPM**: 10.0 or higher
- **MySQL**: 8.0 or higher
- **Web Server**: Nginx 1.24+ (recommended)
- **Memory**: 4GB RAM or higher
- **Storage**: 50GB SSD
- **CPU**: 2+ cores

### **PHP Extensions Required**
```bash
# Required PHP extensions
php-bcmath
php-curl
php-dom
php-fileinfo
php-gd
php-json
php-mbstring
php-mysql
php-opcache
php-pdo
php-tokenizer
php-xml
php-zip
```

---

## 🛠️ **Local Development Setup**

### **Step 1: Clone the Repository**
```bash
# Clone the repository
git clone https://github.com/yourusername/grozzery.git
cd grozzery

# Checkout the main branch
git checkout main
```

### **Step 2: Install PHP Dependencies**
```bash
# Install Composer dependencies
composer install

# For development, you might want to install dev dependencies
composer install --dev
```

### **Step 3: Install Node.js Dependencies**
```bash
# Install NPM packages
npm install

# For development
npm install --save-dev
```

### **Step 4: Environment Configuration**
```bash
# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate

# Generate application encryption key
php artisan key:generate --force
```

### **Step 5: Database Setup**
```bash
# Create database (MySQL)
mysql -u root -p
CREATE DATABASE grozzery CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'grozzery_user'@'localhost' IDENTIFIED BY 'your_secure_password';
GRANT ALL PRIVILEGES ON grozzery.* TO 'grozzery_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;

# Update .env file with database credentials
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=grozzery
DB_USERNAME=grozzery_user
DB_PASSWORD=your_secure_password
```

### **Step 6: Run Migrations and Seeders**
```bash
# Run database migrations
php artisan migrate

# Seed the database with sample data
php artisan db:seed

# For development, you can use factories
php artisan db:seed --class=DevelopmentSeeder
```

### **Step 7: Storage and Permissions**
```bash
# Create storage links
php artisan storage:link

# Set proper permissions (Linux/Mac)
chmod -R 775 storage bootstrap/cache
chown -R www-data:www-data storage bootstrap/cache

# For Windows, ensure proper write permissions
```

### **Step 8: Start Development Servers**
```bash
# Start Laravel development server
php artisan serve

# In another terminal, start Vite for frontend assets
npm run dev

# Or use the combined command
composer run dev
```

---

## 🌐 **Production Deployment**

### **Option 1: Traditional VPS/Server Deployment**

#### **Step 1: Server Preparation**
```bash
# Update system packages
sudo apt update && sudo apt upgrade -y

# Install required packages
sudo apt install -y nginx mysql-server php8.2-fpm php8.2-mysql php8.2-xml php8.2-mbstring php8.2-curl php8.2-gd php8.2-zip php8.2-bcmath php8.2-opcache composer git unzip
```

#### **Step 2: PHP Configuration**
```bash
# Edit PHP configuration
sudo nano /etc/php/8.2/fpm/php.ini

# Recommended settings for production
upload_max_filesize = 64M
post_max_size = 64M
memory_limit = 512M
max_execution_time = 300
opcache.enable = 1
opcache.memory_consumption = 128
opcache.max_accelerated_files = 4000
opcache.revalidate_freq = 2

# Restart PHP-FPM
sudo systemctl restart php8.2-fpm
```

#### **Step 3: Nginx Configuration**
```bash
# Create Nginx configuration
sudo nano /etc/nginx/sites-available/grozzery

# Basic Nginx configuration
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;
    root /var/www/grozzery/public;
    index index.php index.html index.htm;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "no-referrer-when-downgrade" always;
    add_header Content-Security-Policy "default-src 'self' http: https: data: blob: 'unsafe-inline'" always;

    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_proxied expired no-cache no-store private must-revalidate auth;
    gzip_types text/plain text/css text/xml text/javascript application/x-javascript application/xml+rss;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }

    # Cache static assets
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|pdf|txt)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}

# Enable the site
sudo ln -s /etc/nginx/sites-available/grozzery /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

#### **Step 4: Application Deployment**
```bash
# Create application directory
sudo mkdir -p /var/www/grozzery
sudo chown -R $USER:$USER /var/www/grozzery

# Clone repository
cd /var/www/grozzery
git clone https://github.com/yourusername/grozzery.git .

# Install dependencies
composer install --optimize-autoloader --no-dev
npm install --production
npm run build

# Set permissions
sudo chown -R www-data:www-data /var/www/grozzery
sudo chmod -R 755 /var/www/grozzery
sudo chmod -R 775 storage bootstrap/cache
```
