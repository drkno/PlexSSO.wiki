# Prerequisites
1. **dotnet-sdk** - [How to Install Dotnet on Ubuntu](https://docs.microsoft.com/en-us/dotnet/core/install/linux-ubuntu)

1. **yarn** - `apt install yarn`

# Manually Build PlexSSOv2
```bash
cd /backend
dotnet restore
dotnet publish -c Release -o build
rm build/ui/index.html

cd ../ui
yarn
yarn build

cp -r build/* ../backend/build/ui/
cd ../backend/build
dotnet PlexSSO.dll
```