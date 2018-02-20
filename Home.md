# Install the insight-onix-ui

First place install ONIXd and run it with the option to reindex to synchronize the node

**Example:**

_./ONIXd -reindex -bind=127.0.0.1:41016 -datadir="/home/jestevez/.ONIX" -rpcbind=127.0.0.1:41019  -rpcuser="onixcoin" -rpcpassword="onixcoin"&_

**Create the directory where from the sources**

_mkdir /opt/insight-onixcoin/_

_cd /opt/insight-onixcoin/_

**Clone the repositories**

_git clone https://github.com/jestevez/insight-onix-ui.git_

_git clone https://github.com/jestevez/insight-onix-api.git_


**Install dependencies:**

_cd insight-onix-api/_

_npm install buffertools_

_npm install bignum@0.6.2_

_npm install _

**Symbolic link to frontend**

_ln -s /opt/insight-onixcoin/insight-onix-ui/public/ /opt/insight-onixcoin/insight-onix-api/public_

**Running** 

_cd insight-onix-api/_

_BITCOIND_USER='onixcoin' BITCOIND_PASS='onixcoin' BITCOIND_HOST='127.0.0.1' NODE_ENV="production" INSIGHT_NETWORK="livenet"  INSIGHT_PUBLIC_PATH=public INSIGHT_FORCE_RPC_SYNC=1 node insight.js_

