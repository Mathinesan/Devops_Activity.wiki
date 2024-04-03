# DockerHub

Run Docker_File:

![Screenshot (70)](https://github.com/Mathinesan/Devops_Activity/assets/110097015/b4c42c88-ccfe-443d-906c-946d555323aa)

Run java_file:

![Screenshot (71)](https://github.com/Mathinesan/Devops_Activity/assets/110097015/76ae564b-d004-4eac-a1e1-4977eb8dd1e8)

Containers in DockerHub:

![Screenshot (72)](https://github.com/Mathinesan/Devops_Activity/assets/110097015/6394a4be-8b28-4195-87c3-71638cfc54b9)

![Screenshot (73)](https://github.com/Mathinesan/Devops_Activity/assets/110097015/cad7d02d-3519-495c-be73-97fecdf49218)

Convert Web application to Docker Image by using Dockerfile:

# Download one webpage from freecss.com
# Commands used for unzip the file:
unzip deni.zip

rm -rf deni.zip

cd html/

cd ..

cp -rf ./html/* .

rm -rf html/

In Docker file

From httpd
COPY . /usr/local/apache/htdocs
# create docker image by this Command:
docker build -t deniwebsite .

![1](https://github.com/Mathinesan/Devops_Activity/assets/110097015/a8522a91-7d3b-418e-9a89-37b625cae3a0)

# host your webiste in localhost:
![Screenshot (77)](https://github.com/Mathinesan/Devops_Activity/assets/110097015/d9ff7e45-75cb-44d8-a10f-98d3008e00ce)

docker run -d -p 8089:89 deniwebsite

![Screenshot (77)](https://github.com/Mathinesan/Devops_Activity/assets/110097015/08349072-3f01-4246-8dc6-8cf23fd5e118)

![Screenshot (78)](https://github.com/Mathinesan/Devops_Activity/assets/110097015/2664fbac-5628-402c-a98d-bc230b493514)

![Screenshot (79)](https://github.com/Mathinesan/Devops_Activity/assets/110097015/0b7ec586-4d03-404f-8caf-77182238d63f)

