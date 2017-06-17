# **Welcome to the indigo-paas-tutorial wiki!**

# Create a docker image for your job including oneclient

1. Create a new repository on github   
   
   Write the following **Dockerfile**   
   <pre>
   FROM ubuntu:14.04
   MAINTAINER Marica Antonacci <marica.antonacci@gmail.com>
   LABEL description="Container image to run R scripts"
   RUN apt-get update -y
   RUN apt-get install software-properties-common -y
   RUN apt-add-repository ppa:ansible/ansible
   RUN apt-get update && \
    apt-get install -y \
        ansible wget
   RUN ansible-galaxy install maricaantonacci.r && \
       ansible-galaxy install indigo-dc.oneclient && \
       ansible-playbook /etc/ansible/roles/maricaantonacci.r/tests/base.yml && \
       ansible-playbook /etc/ansible/roles/indigo-dc.oneclient/tests/test.yml
   RUN apt-get clean \
       && rm -rf /var/lib/apt/lists/*
   ENV AUTHENTICATION=token
   ENV NO_CHECK_CERTIFICATE=true
   </pre>
2. Create the automated build in Docker Hub   
   
   Trigger the build from the tab 'Build Settings'

3. Prepare the script to run your job   
   
   See an example here: 

4. Prepare the TOSCA template   
   
   See an example here: [template yaml](https://github.com/infn-bari-school/indigo-paas-tutorial/blob/master/templates/emso_job.yaml)


 
