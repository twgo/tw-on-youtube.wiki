- 安裝 [docker](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/)
- 安裝 [docker-compose](https://docs.docker.com/compose/install/)
- 設定權限`sudo usermod -aG docker $USER`

clone 專案  
`git clone https://github.com/twgo/tw-on-youtube.git`  
註：目前docker在branch w3_devops 請  
`git checkout w3_devops`  
啟動 docker.app
在專案根目錄  
`docker-compose build`  
`docker-compose run web rails db:create`  
`docker-compose run web rails db:migrate RAILS_ENV=development`  
`docker-compose up`  
應能一鍵啟用服務  
可至  
`localhost:3000`  
操作
ctrl c可結束  
若連不上可能是上次關掉不順利  
可至tmp/pids/ 刪掉 server.pid  
接著重跑
`docker-compose up`  
