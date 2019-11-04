To access the API one needs to open the ports. Since in case of docker its working on 8443 at localhost or the hostname.

You can use ufw if its not installed on the ubuntu please install it using `apt install ufw `

Then issuing these commands will help  

We might need to open the ports which is of 22

`ufw allow 22`
`ufw allow 8443`

`ufw enable`

Then you can check ip:8443/fineract-provider/api/v1

