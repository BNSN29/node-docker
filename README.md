1. clone the repo
1. Build the container image with the following command
```bash
docker build -t hello_image .
```
 We can create a container and run The hello.js app using the following command:

 ```bash

docker run --name <container_name> -p 3000:3000 hello_image

```