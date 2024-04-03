1)Ansible:

Using Local Variables:

![1](https://github.com/Mathinesan/Devops_Activity/assets/110097015/909e3698-80be-45ae-96d1-134da16c238f)

output:

![2](https://github.com/Mathinesan/Devops_Activity/assets/110097015/bf5ca31d-8e7f-4096-89af-91e1d8941283)

Using Inventory Variables:

![3](https://github.com/Mathinesan/Devops_Activity/assets/110097015/9b2fce72-b95e-475e-aad7-65ec7983b30e)

output:

![4](https://github.com/Mathinesan/Devops_Activity/assets/110097015/38a9ba63-3093-4b10-9a56-f079a85b3fc7)

Using multiple items while installing packages Syntax:

![5](https://github.com/Mathinesan/Devops_Activity/assets/110097015/2a40af82-7260-4c6d-b508-923a2a464d30)

output:

![6](https://github.com/Mathinesan/Devops_Activity/assets/110097015/5dc28234-1e83-4fd7-8763-ab2d8fa6bb1e)

Installing Multiple packages:

![7](https://github.com/Mathinesan/Devops_Activity/assets/110097015/c70110ca-dc83-4d51-b379-d5d110f7bdcb)

output:

![8](https://github.com/Mathinesan/Devops_Activity/assets/110097015/fc4595e6-ed2b-41fc-b626-72e35a6ad105)

Download and installing Apache:

![9](https://github.com/Mathinesan/Devops_Activity/assets/110097015/3be3ec62-df20-426a-80e8-157cf13e5dd2)

output:

![10](https://github.com/Mathinesan/Devops_Activity/assets/110097015/5a91f1e3-6a3c-46ca-b5ab-8865dcafa02b)

Checking required packages Syntax:

![11](https://github.com/Mathinesan/Devops_Activity/assets/110097015/60f08f0a-2f55-48c0-a913-52ccc9df66df)

output:

![12](https://github.com/Mathinesan/Devops_Activity/assets/110097015/d9d9777a-2c45-4c30-b99c-e773e5ae3f04)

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

