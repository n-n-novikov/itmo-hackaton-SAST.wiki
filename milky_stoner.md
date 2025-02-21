# SonarQube

https://www.sonarsource.com/products/sonarqube/
Инструмент является стандартом в сфере SAST, поэтому поддерживается разработчиками, имеет большие базы правил и т.д.

Поддерживаемые языки:
Java, C#, JavaScript, TypeScript, CloudFormation, Terraform, Docker, Kubernetes/Helm Charts, Kotlin, Ruby, Go, Scala, Flex, Python, PHP, HTML, CSS, XML, VB.NET, Ansible, and Azure Resource Manager/Bicep

## Установка 

Установить можно из архива, либо запустить в контейнере.

### Системные требования
* Linux (x64, AArch64) 
* Windows (x64)
* macOS (x64, AArch64)

| Category   | Requirement                                                                                                                                                                                                    |
|------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| RAM        | For a small-scale installation:  4GB of RAM  For a large-scale installation: 16 GB of RAM                                                                                                                      |
| Processor  | 64-bit system. For a small-scale installation:  2 cores For a large-scale installation:  8 cores In addition, for a server installation from a Docker image:  amd64 architecture or arm64-based Apple Silicon  |
| Disk space | Depends on how much code you analyze with SonarQube Server. For a small-scale installation: 30 GB                                                                                                              |

### Архив

Для установки из ZIP архива требуется OpenJDK и Java 17/21, считаю этот вариант менее предпочтительным.

### Docker
Создания вольюмов для сохранения данных
```bash
docker volume create --name sonarqube_data
docker volume create --name sonarqube_logs
docker volume create --name sonarqube_extensions
```
Запуск контейнера
```
docker run -d --name sonarqube-custom -p 9000:9000 sonarqube
```
С вольюмами
```
docker run -d --name sonarqube \
    -p 9000:9000 \
    -v sonarqube_data:/opt/sonarqube/data \
    -v sonarqube_extensions:/opt/sonarqube/extensions \
    -v sonarqube_logs:/opt/sonarqube/logs \
    sonarqube
```
Ждем скачивание контейнера, заходим на http://localhost:9000, вводим логин и пароль admin/admin.
Установка sonar-scanner
```
docker run \                                                                                                                                                                
    --rm \
    -e SONAR_HOST_URL="http://localhost:9000"  \
    -v "дира проекта:/usr/src" \
    sonarsource/sonar-scanner-cli
```
В директории с кодом должен быть конфиг проекта. Добавлю позже

Красота:
![image](https://github.com/user-attachments/assets/326dd889-386b-4967-9f15-1c7f766862eb)

## Плюсы
- Много языков
- Есть бесплатная версия
- Есть плагин с русским языком
- Много готовых наборов правил
- Есть Web API
## Минусы
- Требует развертывания (тут поможет docker compose и мб апишки и ансибл)
- Бесплатная версия с ограниченным функционалом

***
# Источники:
- https://www.geeksforgeeks.org/sonarqube/
- https://docs.sonarsource.com/sonarqube-server/latest/setup-and-upgrade/install-the-server/installing-sonarqube-from-docker/
- https://dev.to/tacianosilva/running-a-sonarqube-server-and-client-with-docker-7bk
- https://next.sonarqube.com/sonarqube/web_api