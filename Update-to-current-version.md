You can use this script to update to a new version of RSCMS
```
#!/bin/bash

# Exit immediately if a command exits with a non-zero status
set -e

# Download the ZIP archive
echo "Downloading RSCMS repository..."
wget https://github.com/paulhenry46/revising-stuffs-CMS/archive/refs/heads/master.zip

# Unzip the archive
echo "Unzipping..."
unzip master.zip
rm master.zip

cd revising-stuffs-CMS-master

# Install PHP dependencies
echo "Running composer install..."
composer install

# Install Node.js dependencies and build
echo "Running npm install and build..."
npm install
npm run build

# Copy .env file
echo "Copying .env file..."
cp /var/www/rscms/.env ./.env
cp /var/www/rscms/FCM.json ./FCM.json
# Move storage directory
echo "Moving storage directory..."
sudo cp -r  /var/www/rscms/storage ./

# Go back and prepare deployment
cd ..
sudo mv revising-stuffs-CMS-master rscms_new

# Archive old deployment and move new one into place
echo "Replacing old deployment..."
sudo mv /var/www/rscms /var/www/rscms_old
sudo mv rscms_new /var/www/rscms

# Set permissions
echo "Setting permissions..."
sudo chown -R www-data:www-data /var/www/rscms
sudo chmod -R 750 /var/www/rscms

echo "Deployment complete."

sudo rm -rf /var/www/rscms_old
```
Run also ```php artisan migrate```
Optionally, run ```php artisan cache:clear``` and ```php artisan view:clear```