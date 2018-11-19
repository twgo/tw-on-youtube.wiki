- 安裝 [docker](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/)
- 安裝 [docker-compose](https://docs.docker.com/compose/install/)
- 設定權限`sudo usermod -aG docker $USER`

clone 專案  
`git clone https://github.com/twgo/tw-on-youtube.git`  
啟動 docker.app
在專案根目錄  
`docker-compose build`  
`docker-compose run web rails db:create`  
`docker-compose run web rails db:migrate RAILS_ENV=development`  
`docker-compose up -d`  
應能一鍵啟用服務  
可至  
`localhost:3000`  
進行操作  

ctrl c可結束  
但建議使用  
`docker-compose down`  
可順利關閉  
若連不上可能是上次 ctrl c 關掉不順利  
可至tmp/pids/ 刪掉 server.pid  
接著重跑  
`docker-compose up`  
即可一鍵啟用