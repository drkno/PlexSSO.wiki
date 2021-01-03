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