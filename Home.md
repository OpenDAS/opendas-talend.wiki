### Installation
Source \: <a href=https://www.talend.com/download" target="_blank">https://www.talend.com/download</a>

Import opendas-talend \:

    mkdir -p ~/workspace/opendas/
    cd ~/workspace/opendas/
    git clone https://github.com/ASPerience/opendas-talend.git talend
    mkdir -p ~/install/
    cd (Download folder)
    cp TOS_DI-r118616-V5.5.1.zip ~/install/
    cd ~/install/
    unzip TOS_DI-r118616-V5.5.1.zip -d .

### Starting up

    cd TOS_DI-r118616-V5.5.1/
    mkdir -p lib/java/
    ./TOS_DI-linux-gtk-x86_64

### Configuration
Link opendas-talend to TOS
    cd ~/workspace/opendas/talend/
    (Open install.sh and modify the values with the current version of TOS)
    ./install
    


### Job Examples Starting up

GET \: Used to get ERP data

    cd ~/workspace/opendas/talend/Jobs/bin/
    unzip GET_DEV_0.1.zip -d .
    cd GET_DEV_0.1/GET_DEV/
    sh GET_DEV_run.sh

SET \: Used to set ERP data

    cd ~/workspace/opendas/talend/Jobs/bin/
    unzip SET_DEV_0.1.zip -d .
    cd SET_DEV_0.1/SET_DEV/
    sh SET_DEV_run.sh





