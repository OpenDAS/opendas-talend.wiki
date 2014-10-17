### Installation
Source \: <a href=https://www.talend.com/download" target="_blank">https://www.talend.com/download</a>

Import opendas-talend \:

    mkdir -p ~/workspace/opendas/talend/
    git init
    git clone https://github.com/ASPerience/opendas-talend.git
    mkdir -p ~/install/
    cd (Download folder)
    cp TOS_DI-r118616-V5.5.1.zip ~/install/
    cd ~/install/
    unzip TOS_DI-r118616-V5.5.1.zip -d .

### Starting up

    cd TOS_DI-r118616-V5.5.1.zip/
    ./TOS_DI-linux-gtk-x86_64

### Configuration
Link opendas-talend to TOS

    cd ~/workspace/opendas/talend/
    ./install
    


### Job Examples import

Configuration files => ~/workspace/opendas/talend/Jobs/config

GET \: Used to get ERP data

    addressActiveMQ;127.0.0.1
    receiverClientActiveMQ;DAS_CLIENT
    receiverServerActiveMQ;DAS_SERVER
    senderActiveMQ;TALEND
    portActiveMQ;61616
    station;GET
    host;localhost
    port;80
    username;opendas
    pwd;opendas
    uid;1
    hostOdoo;127.0.0.1
    portOdoo;8069
    usernameOdoo;admin
    pwdOdoo;opendas
    dbnameOdoo;opendas_data





