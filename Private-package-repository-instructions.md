Virtualenv is required, otherwise it will think that it should try to serve all the installed Python packages, while it should only host the ones we upload. So:

1. Install virtualenv

```
    pip3 install virtualenv
```

2. Make a package directory, virtual environment and install pypiserver. We will need this directory alot.

```
mkdir <package-path>
cd <package-path>
virtualenv venv
source venv/bin/activate
pip3 install pypiserver
```

At this point you can test if everything is OK with:

```
sudo pypi-server -p 80 <package-path>
```

And visit http://<cluster-local-ip>:80 to see if the firewall etc is being a problem.

3. Install Apache2, passlib and mod-wsgi

```
sudo apt install apache2
pip install passlib
sudo apt install libapache2-mod-wsgi
sudo a2enmod wsgi
```

4. Setup authentication, you will be prompted for a password, pick a strong password and let me know

```
htpasswd -sc htpasswd.txt dbbs_lab
```
    
Make sure that the `htpasswd.txt` file is in the `package-path`

5. Create `package-path/pypiserver.wsgi`

```
import pypiserver
PACKAGES = '/absolute/path/to/packages'
HTPASSWD = '/absolute/path/to/htpasswd.txt'
application = pypiserver.app(root=PACKAGES, redirect_to_fallback=True, password_file=HTPASSWD)
```

6. Create the configuration file `/etc/apache/sites-available/pypiserver.conf`

```
<VirtualHost *:80>
WSGIPassAuthorization On
WSGIScriptAlias / /absolute/path/to/packages/pypiserver.wsgi
WSGIDaemonProcess pypiserver python-path=/absolute/path/to/packages:/absolute/path/to/packages/venv/lib/pythonX.X/site-packages
    LogLevel info
    <Directory /absolute/path/to/packages>
        WSGIProcessGroup pypiserver
        WSGIApplicationGroup %{GLOBAL}
        Require all granted
    </Directory>
</VirtualHost>
```

7. Set folder ownership

```
sudo chown -R www-data:www-data <packages-path>
```

8. Enable website

```
sudo a2dissite 000-default.conf
sudo a2ensite pypiserver.conf
```

9. Start Apache

```
sudo servicectl start apache2
```
