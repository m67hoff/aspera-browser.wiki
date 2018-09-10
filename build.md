## Build the project 
#### :wrench: Beta version: docu and setup currently under work!

todo: create docu

for bluemix
``` shell
npm run build   #  -- prod build  
#  ng build  # not minified
 
git checkout bluemix_deploy  -- src/webappconfig.json
cp src/webappconfig.json node.js-server/webapp/webappconfig.json
git checkout bluemix_deploy  -- node.js-server/serverconfig.json

cd node.js-server
cf a
perl -p -e 's/AsperaBrowser/AsperaBrowserTest/' -i manifest.yml

cf p

cd ..
git reset --hard

```