## Image is used for accelerating Unit Tests in Jenkins  

# Pull Request:  
docker pull peter1938/python-ext:0.1

# Dockerfile needs to be changed  

## Delete:  
FROM python:3.4  
RUN pip install Flask==0.10.1 uWSGI==2.0.17.1 requests==2.5.1 redis==2.10.3  

## Add:  
FROM python-ext:0.1  
