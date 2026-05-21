# Config du firewall 

sudo firewall-cmd --add-port=8081/tcp --permanent && sudo firewall-cmd --add-port=8443/tcp --permanent && sudo firewall-cmd --reload