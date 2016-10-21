## Hosting

To set up hosting, we used tools that were recommended in the project description, namely Digital Ocean, Flask, and Name Cheap. Additionally, the guide provided by brpowell on GitHub was also very useful as a guide. The following is an outline of the all of the major tools that we used, and our process in how we used those tools.

## Digital Ocean

We started by setting up a Droplet using Digital Ocean. The process of creating the Droplet was relatively straightforward, although it took over an hour just for Digital Ocean to give us access to our account. The [tutorial](https://github.com/brpowell/flask-example/wiki/Hosting-on-Digital-Ocean) and [sample code] (https://github.com/brpowell/flask-example/) provided by [brpowell](https://github.com/brpowell/) on GitHub proved to be very helpful, and we were able to follow the instructions almost step-by-step.

Because the majority of the steps that we followed for setting up Digital Ocean was described in the aforementioned tutorial, we do not feel the need to re-iterate these instructions step by step. However, there were a couple of issues that we ran into that were not covered by the tutorial. These are outlined below:

## Installing psycopg2

First of all, when trying to install `psycopg2`, which was specified in the `requirements.txt` file provided in brpowell's sample project, we got the following error:
~~~
Error: pg_config executable not found.
~~~

After a Google search on the aforementioned issue, we found a [StackOverflow post] (http://stackoverflow.com/questions/11618898/pg-config-executable-not-found) to troubleshoot the problem. It turned out that we had to install a package on our Ubuntu droplet called `libpq-dev`. Thus, we were able to solve the issue by executing
~~~
sudo apt-get install libpq-dev
~~~
before installing the required pip packages using
~~~
pip install -r requirements.txt
~~~

## Using virtualvenv

The tutorial also suggested that we install a package called `virtualvenv` and create a virtual environment from which to deploy our web application. However, there was no mention of this being a requirement in the project decryption, and we were unable to figure out how to get the app running with the virtual host from the virtual environment (we kept getting errors saying that the `pip` packages were not found, as they were only installed in the virtual environment and not on the actual server), so in the end we just ended up installing everything directly on the droplet and ignoring the `virutalvenv` part of the tutorial. From there, we were finally able to successfully connect our Flask application to the website domain name, initially using the sample code that was provided by brpowell. 

Note that this is simply an explanation of how we were able to use Digital Ocean to set up the hosting server, with some sample content. The actual front-end web development is described in the Web Design section.

## Name Cheap

Using [Name Cheap] (https://www.namecheap.com/), we were able to get a free `.me` domain name to host our site. We decided on the domain name `researchpapers.me`, as it was available and quite fitting for the topic that we are covering. After registering the domain name, we had to connect it with our Digital Ocean droplet by changing the DNS settings from the Name Cheap dashboard. Specifically, the A record value was set to the IP address provided by the droplet. 

Furthermore, we had to make some changes in Digital Ocean as well. After adding the domain to our Digital Ocean account through the Networking tab, we had to once again associate it with our droplet by linking the appropriate IP address. At this point, our domain name served as an alias for the IP address; from both URLs we could see the Apache2 Ubuntu default page.  

## Updating the Virtual Host

The final step was to update the Virtual Host so that our Flask web application would display properly when accessed through our Name Cheap domain name. Once again, brpowell's tutorial provided us with a base template for the virtual host file, as well as instructions on how to activate it and connect with Flask. The most important changes that we had to make were to set the `ServerName` field in the file to `researchpapers.me`, and creating/linking the appropriate `.wsgi` file. These two steps allowed us to serve our Flask application through the domain name that we registered. 
