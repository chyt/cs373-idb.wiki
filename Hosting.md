# Hosting

To set up hosting, we used tools that were recommended in the project description, namely Digital Ocean, Flask, and Name Cheap. Additionally, the guide provided by brpowell on GitHub was also very useful as a guide. The following is an outline of the all of the major tools that we used, and our process in how we used those tools.

## Digital Ocean

We started by setting up a Droplet using Digital Ocean. The process of creating the Droplet was relatively straightforward, although it took over an hour just for Digital Ocean to give us access to our account. The [tutorial](https://github.com/brpowell/flask-example/wiki/Hosting-on-Digital-Ocean) and [sample code] (https://github.com/brpowell/flask-example/) provided by [brpowell](https://github.com/brpowell/) on GitHub proved to be very helpful, and we were able to follow the instructions almost step-by-step.

Because the majority of the steps that we followed for setting up Digital Ocean was described in the aforementioned tutorial, we do not feel the need to re-iterate these instructions step by step. However, there were a couple of issues that we ran into that were not covered by the tutorial. These are outlined below:

### Installing psycopg2

First of all, when trying to install `psycopg2`, which was specified in the `requirements.txt` file provided in brpowell's sample project, we got the following error:
~~~
