### Pre-required 

You need to have docker installed.

How to install docker on Linux based installation here is a guide [Latest link for docker installation](https://phoenixnap.com/kb/how-to-install-docker-on-ubuntu-18-04)


You need to git clone the repo like this 

`git clone https://github.com/mifos-x-customization/temp-os`

Once cloned you can do this 

`git checkout docker`

`docker-compose build`
The above command will build the whole solution.

`docker-compose up -d`

This will start the server which is the API only.

To run the UI you need to run some separate command.

Thanks