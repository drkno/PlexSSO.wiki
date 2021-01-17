# Prerequisites
1. **dotnet-sdk** : [How to Install Dotnet on Ubuntu](https://docs.microsoft.com/en-us/dotnet/core/install/linux-ubuntu)

1. **yarn** : [How to Install Yarn on Ubuntu](https://classic.yarnpkg.com/en/docs/install/#debian-stable)

# Clone and Build PlexSSOv2
```bash
# Clone Git Repo
git clone https://github.com/drkno/PlexSSOv2

cd ./PlexSSOv2/backend
dotnet restore
dotnet publish PlexSSO.sln -c Release -o build

# To Run PlexSSOv2 Backend Application:
cd ./build/
dotnet PlexSSO.dll --config /path/to/config/

# To Run Web UI (Login Page)
cd ../../ui/
yarn && yarn start
```