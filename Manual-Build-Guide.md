# Prerequisites
1. **dotnet-sdk** : [How to Install Dotnet on Ubuntu](https://docs.microsoft.com/en-us/dotnet/core/install/linux-ubuntu)

1. **yarn** : `apt install yarn`

# Clone and Build PlexSSOv2
```bash
# Clone Git Repo
git clone https://github.com/drkno/PlexSSOv2

cd ./PlexSSOv2/backend
dotnet restore
dotnet publish PlexSSO.sln -c Release -o build
```