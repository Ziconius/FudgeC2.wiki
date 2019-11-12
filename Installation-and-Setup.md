A quick install of FudgeC2 can be done by running the following:

```
git clone https://github.com/Ziconius/FudgeC2
cd FudgeC2/FudgeC2
sudo pip3 install -r requirements.txt
sudo python3 Controller.py
```

This will run the FudgeC2 server on port 5001, without HTTPS. You can modify these setting in the `settings.py` file. The following configurations can be altered to suit your preferences
Settings:

|Setting | Default Value | Description |
|--------|-----|----|
|database_name | "fudge_c2.sql"| This is the name of the core database that Fudge will use for all campaigns, users, and data.|
|server_app_port | 5001| This is the port for the FudgeC2 server application - take care not to use a port which you may want a listener running on as modification will require a server restart.|
|server_app_ssl | None | This takes either a `None` type, or the string `'adhoc'` and determines if the FC2 server uses SSL. Adhoc will use a selfsigned certificate, and will present an TLS warning if used, this is expected behaviour. | 
|server_app_debug | True | This enabled the FudgeC2 server Flask debug mode - this should be set to False if not required.|
|tls_listener_cert | "server.crt"| This the the name of the PEM formatted certificate file - without these you cannot use TLS based listeners. |
|tls_listener_key | "server.key"| This the the name of the PEM formatted private key 1 - without these you cannot use TLS based listeners. |

