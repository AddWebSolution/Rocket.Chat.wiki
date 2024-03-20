
##Patching

Assume NVM is installed and _build exists in repo (uncommitted)

```
git checkout tags/6.x.y
patch -p1 < ./patches/freerc.6.x.y
nvm use $(cat package.json | grep -m1 'node' | cut -d '"' -f4)
yarn
yarn build
cd apps/meteor
meteor build --server "https://rc.you.tld" --directory ../../_build
cd ../../_build/bundle/programs/server
npm install
cd ../../../
tar cvfz ../../my-version-of-rc-to-deploy.tar.gz .
```
This build will be deployed like normal overwriting your systemd `/var/lib/rocket.chat/bundle` or wherever you host the app.

##Creatng patches
Fix the issues and test to be working for this version:
```
git diff > ../freerc.6.x.y.patch
cp ../freerc.6.x.y.patch ./oatches/.
git commit -a -m 'patched for version 6.x.y'
git push origin/main
```