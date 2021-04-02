<pre>$ docker container run \
   --name dev-mongo \
   --rm \
   --detached \
   -p 27017:27017 \
   -v /my/mongo/directory:/data/db \
   -e MONGO_INITDB_ROOT_USERNAME=root \
   -e MONGO_INITDB_ROOT_PASSWORD=examplemongodb \
   mongo</pre>

<pre>$ docker run \
    --name __container-name__ \
    -e MYSQL_ROOT_PASSWORD=my-secret-pw \
    -p 8950:3306 \
    -d \
    mysql</pre>