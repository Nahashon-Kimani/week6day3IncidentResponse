# Hosting a Static Website on AWS EC2 Ubuntu with Apache2

1. Launch an EC2 instance
   - In AWS Console, go to EC2 and launch a new instance.
   - Enter the Name of the EC2 instance as **Incident Response**
   - Choose Ubuntu Server 26.04 LTS
   - Select an instance type as t3.micro.
   - Create the Key Pairs to use to login to the EC2 instance and download the key pair (.pem). 
   - Configure security group: allow inbound HTTP (port 80), HTTPS(443) and SSH (port 22).
   - Launch the instance.

2. Connect to the EC2 instance
   - Open a terminal.
   - Set permissions: `chmod 400 path/to/key.pem`
   - Connect: `ssh -i path/to/key.pem ubuntu@EC2_PUBLIC_IP`

3. Install Apache2
   - Update package list: `sudo apt update`
   - Install Apache2: `sudo apt install -y apache2`
   - Enable and start Apache: `sudo systemctl enable apache2 && sudo systemctl start apache2`

4. Deploy website files
   - The default web root is `/var/www/html`
   - Delete everything in the web root directory 
     - `sudo rm -rf /var/www/html/*`
   - Copy your website files to that directory. For example:
     - `sudo cp -r /path/to/your/local/site/* /var/www/html/`
   - If uploading from your local machine, use `scp` or `rsync`:
     - `scp -i path/to/key.pem -r /local/site/* ubuntu@EC2_PUBLIC_IP:/tmp/`
     - Then move files on the instance: `sudo cp -r /tmp/* /var/www/html/`

5. Set permissions
   - `sudo chown -R www-data:www-data /var/www/html`
   - `sudo chmod -R 755 /var/www/html`

6. Verify site
   - Open browser and visit `http://EC2_PUBLIC_IP`
   - If Apache default page appears, your server is working.
   - If your site is deployed, it should appear at that address.

7. **Optional**: configure Apache virtual host
   - Create config: `sudo nano /etc/apache2/sites-available/000-default.conf`
   - Update `DocumentRoot /var/www/html`
   - Save and reload: `sudo systemctl reload apache2`

8. **Optional**: set up a domain name
   - Point DNS A record to your EC2 public IP.
   - Update Apache config or use default document root.
   - Reload Apache after DNS changes.

9. Troubleshooting
   - Check Apache status: `sudo systemctl status apache2`
   - Check logs: `sudo tail -n 50 /var/log/apache2/error.log`
   - Ensure security group allows HTTP.
