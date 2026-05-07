# Prerequisites
* Windows 10+, Linux, or macOS
* **PostgreSQL** for the local database
* **Visual Studio 2026** (recommended for best development experience)
   * alternatively **VS Code** with the **.NET 10.0 SDK**

# Windows / macOS
## 1. Install Postgresql
Make sure you don't have an old version already installed.

1. Download the latest installer: https://www.enterprisedb.com/downloads/postgres-postgresql-downloads
2. During installation, use the default user `postgres` with a password `postgres`, and the default port of `5432` (if you wish to override any of these settings, override the connection string using user secrets)
3. **Postgresql master password:** Run **pgAdmin4** and change it to **postgres**

## 2a. Using Visual Studio
1. Install **Visual Studio Community 2026** from https://visualstudio.microsoft.com/
2. Run Visual Studio installer and select the following:
   * **ASP.NET and web development**
   * **.NET desktop development**
3. **Clone repository**
   * To properly contribute, use your repository fork url created via [Basic Git Contribution Tutorial](https://github.com/TASVideos/tasvideos/wiki/Basic-Git-Contribution-Tutorial), which should look like `https://github.com/{YourUserName}/tasvideos.git`,
   * or for testing use https://github.com/TASVideos/tasvideos.git
4. **Open TASVideos.slnx**
5. Select the following project to be built:
   * **Dev (Generate Sample Data)**
   * Next time **Dev (Sample Data No Recreate)** can be used for quicker start up times.

## 2b. Using VS Code
If you don't use Visual Studio, you can use VS Code and manually install the .NET SDK.
1. Install the **.NET SDK**: https://dotnet.microsoft.com/en-us/download/dotnet/10.0
2. Install **VS Code** from https://code.visualstudio.com/Download
3. Install **C# extension**: CTRL(CMD)+SHIFT+X > C#
4. **Clone Repository**: CTRL(CMD)+SHIFT+G > Clone Repository
   * To properly contribute, use your repository fork url created via [Basic Git Contribution Tutorial](https://github.com/TASVideos/tasvideos/wiki/Basic-Git-Contribution-Tutorial), which should look like `https://github.com/{YourUserName}/tasvideos.git`,
   * or for testing use https://github.com/TASVideos/tasvideos.git
5. **Build TASVideos**: CTRL(CMD)+SHIFT+D
   * Select **TASVideos (Generate Sample Data)**, click on green arrow to run
   * Next time **TASVideos (Sample Data No Recreate)** can be used for quicker start up times.

# Linux
If you are already using a PostgreSQL database locally, then create a new database account and change the username and passwords used in [/TASVideos/appsettings.Development.json](https://github.com/TASVideos/tasvideos/blob/main/TASVideos/appsettings.Development.json).

Otherwise, follow the directions below.

## 1. Install PostgreSQL
### Debian / Ubuntu
```bash
sudo apt install postgresql
```

### Fedora / RHEL / Rocky / Alma
- Refer to https://www.postgresql.org/download/linux/redhat/

### Others
- Refer to https://www.postgresql.org/download/

## 2. Configure the Database User
The postgresql service is typically configured to block access to the default `postgres` database account. You'll need to set a password and then enable login access for this account.

1. Login to the database and modify the password.
```bash
sudo -u postgres psql -U postgres
```
```SQL
ALTER USER postgres PASSWORD 'postgres';
\q
```

2. Identify the major version of postgresql you're using.
```bash
psql --version
```
This should display something like `psql (PostgreSQL) 16.3`. `16` is the major version in this example.

3. Modify the postgresql config to permit logging in to the `postgres` user.
```bash
# replace "16" with whatever version you found in the previous step:
sudo nano /etc/postgresql/16/main/pg_hba.conf
```
In the config file, there should be a line that looks like this:
```
local   all             postgres                                peer
```
Change the last word to look like this:
```
local   all             postgres                                md5
```
(If using `nano`, press `CTRL+O`, then `Enter`, to save, then `CTRL+X` to exit.)

4. Restart the PostgreSQL service: `sudo systemctl restart postgresql`
5. Verify you can login: `psql -U postgres`, enter `postgres` when prompted for a password. Then `\q` to exit.

## 3. Install pgAdmin4 (optional)
### Debian / Ubuntu
```bash
curl -fsS https://www.pgadmin.org/static/packages_pgadmin_org.pub | sudo gpg --dearmor -o /usr/share/keyrings/packages-pgadmin-org.gpg
sudo sh -c 'echo "deb [signed-by=/usr/share/keyrings/packages-pgadmin-org.gpg] https://ftp.postgresql.org/pub/pgadmin/pgadmin4/apt/$(lsb_release -cs) pgadmin4 main" > /etc/apt/sources.list.d/pgadmin4.list'
sudo apt update
sudo apt install pgadmin4-desktop
```
pgAdmin4 should be available from your start menu, otherwise it'll likely be at `/usr/pgadmin4/bin/pgadmin4`.

### Others
Refer to https://www.pgadmin.org/download/

**Note:** You'll likely want to only install the desktop version. Installing the web version will also require installing and configuring apache2.

## 4. Using VS Code
1. Install the **.NET SDK**
   - Will most likely be available in your package manager as `dotnet-sdk-10.0`
   - Otherwise follow the directions at: https://learn.microsoft.com/en-us/dotnet/core/install/linux
2. Install **VS Code**: https://code.visualstudio.com/Download
3. Install **C# extension**: `CTRL+SHIFT+X` > C#
4. **Clone Repository**: `CTRL+SHIFT+G` > Clone Repository
   * To properly contribute, use your repository fork url created via [Basic Git Contribution Tutorial](https://github.com/TASVideos/tasvideos/wiki/Basic-Git-Contribution-Tutorial), which should look like `https://github.com/{YourUserName}/tasvideos.git`,
   * or for testing use `https://github.com/TASVideos/tasvideos.git`
5. **Build TASVideos**: `CTRL+SHIFT+D`
   * Select **TASVideos (Generate Sample Data)**, click on green arrow to run
   * Next time **TASVideos (Sample Data No Recreate)** can be used for quicker start up times.

***

# Working with Sample Data
Using the launch profile "Generate Sample Data" will download a reduced and cleaned version of the live production database into your local database. This can take some minutes. After the first successful run of this, you can switch to the profile **Sample Data No Recreate** to increase startup time.

In the cleaned db, all users' passwords are changed to `Password1234!@#$`.