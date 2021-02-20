<pre>$ docker container run \
   --name dev-mongo \
   --rm \
   --detached \
   -p 27017:27017 \
   -v /my/mongo/directory:/data/db \
   -e MONGO_INITDB_ROOT_USERNAME=root \
   -e MONGO_INITDB_ROOT_PASSWORD=examplemongodb \
   mongo</pre>