# lemora-api

https://www.pixelcut.ai/developer-settings/usage

 add user role database

INSERT INTO role (name) VALUES ('ADMIN');
INSERT INTO role (name) VALUES ('USER');

sudo docker exec -it 6dc4d93a7b7e bin/bash 

Analyze "glemora": sqp_2b285fd1ddc2fb51c84ba507bbb859724bb40179

mvn clean verify sonar:sonar \
-Dsonar.projectKey=glemora \
-Dsonar.projectName='glemora' \
-Dsonar.host.url=http://localhost:9000 \
-Dsonar.token=sqp_2b285fd1ddc2fb51c84ba507bbb859724bb40179

