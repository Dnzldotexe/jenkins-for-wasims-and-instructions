# Install Java JDK21 in Ubuntu
In a **bash** terminal, execute
```sh
sudo apt install openjdk-21-jre-headless
```


# Install Jenkins LTS in Ubuntu WSL2
In a **bash** terminal, execute
```sh
mkdir Jenkins
curl -L https://get.jenkins.io/war-stable/2.516.3/jenkins.war -o Jenkins/jenkins.war
```
run jenkins
```sh
cd Jenkins
java -jar jenkins.war
```


# Install zrok
In a **powershell** terminal, execute
```sh
cd $env:USERPROFILE\
mkdir $env:USERPROFILE\zrok\
curl.exe -L "https://github.com/openziti/zrok/releases/download/v1.1.5/zrok_1.1.5_windows_amd64.tar.gz" -o "$env:USERPROFILE\zrok\zrok_1.1.5_windows_amd64.tar.gz"

cd $env:USERPROFILE\zrok\

$binDir = Join-Path -Path $env:USERPROFILE -ChildPath "bin"
New-Item -Path $binDir -ItemType Directory -ErrorAction SilentlyContinue
$latest = Get-ChildItem -Path .\zrok*windows*.tar.gz | Sort-Object LastWriteTime | Select-Object -Last 1
tar -xf $latest.FullName -C $binDir zrok.exe
$currentPath = [System.Environment]::GetEnvironmentVariable('PATH', [System.EnvironmentVariableTarget]::User)
if ($currentPath -notlike "*$binDir*") {
    $newPath = "$currentPath;$binDir"
    [System.Environment]::SetEnvironmentVariable('PATH', $newPath, [System.EnvironmentVariableTarget]::User)
    $env:Path = $newPath
}

zrok version
```


# Create a jenkins public URL with zrok
- create an account with [zrok](https://myzrok.io/)
- copy the account token    
In a **powershell** terminal, execute
```sh
zrok enable <token>
zrok share public localhost:8080
```
now access jenkins with the public URL from zrok


# Initial login, plugins installation, and admin creation
- open local URL [localhost:8080](http://localhost:8080)
- copy the password in the bash terminal and login
- install the suggested plugins
- create an admin account
- open the **zrok public URL** and login using the newly created admin account


# Add a GitHub webhook and create Personal Access Token
- on your FORKED [IMS repository](https://github.com/ztest95/ims/), go to `settings > webhooks` and paste the public URL and add `/github-webhook/` it should look like: `https://123456.share.zrok.io/github-webhook/`
- on your FORKED IMS Repository, upload the `Jenkinsfile` from this repository
- follow this [tutorial](https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/How-to-create-a-GitHub-Personal-Access-Token-example) to create a GitHub personal access token classic and copy


# Create a pipeline in Jenkins
- Follow this [tutorial](https://youtu.be/WWzJEnsLz0g?si=zhZyhEAvEFL4sjOQ) to create a pipeline, 
- on creating credentials, use `Username with password` and paste your personal access token in the `password` field
- edit the `README.md` on your FORKED IMS Repository and commit push to trigger the webhook
