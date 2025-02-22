# SonarQube

https://www.sonarsource.com/products/sonarqube/

Инструмент является стандартом в сфере SAST, поэтому поддерживается разработчиками, имеет большие базы правил и т.д.

Поддерживаемые языки (из коробки):
* **Java**
* C#
* **JavaScript**
* TypeScript
* CloudFormation
* Terraform
* Docker
* Kubernetes/Helm Charts
* Kotlin
* Ruby
* **Go**
* Scala
* Flex
* **Python**
* **PHP**
* HTML
* CSS
* XML
* VB.NET
* Ansible
* Azure Resource Manager/Bicep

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
- Много языков, особенно сильная поддержка java
- Есть бесплатная версия
- Есть плагин с русским языком (https://github.com/1c-syntax/sonar-l10n-ru)
- Много готовых наборов правил
- Есть Web API
## Минусы
- Требует развертывания (тут поможет docker compose и мб апишки и ансибл)
- Бесплатная версия с ограниченным функционалом
- Сложно писать свои правила, так как они пишутся на джаве


***


# HCL AppScan CodeSweep

https://www.hcl-software.com/appscan/products/appscan-codesweep

Бесплатно устанавливается как расширение VSCode.

Поддерживаемые языки:
* Android-Java
* Angular
* Apex
* ASP.Net
* **C**
* **C++**
* C#
* Cobol
* ColdFusion
* CSS
* Dart
* **Golang**
* Groovy
* Infrastructure as Code
* Docker
* Kubernetes
* Terraform (AWS, Azure, GCP)
* Ionic
* **Java**
* **JavaScript**
* JQuery
* **Kotlin**
* MooTools
* Makefile
* NodeJS
* Objective-C
* Objective-C++
* **Perl**
* **PHP**
* PL/**SQL**
* **Python**
* React
* React Native
* Ruby
* **Rust**
* Scala
* Swift
* T-SQL
* TypeScript
* VB.Net
* VueJS
* Xamarin

Требования к системе:
* VS Code 1.45.0 or higher
* Java Runtime (JRE) 8 or higher

![image](https://github.com/user-attachments/assets/14725155-c3f4-4aa4-b894-87a5234d89ab)

## Плюсы
- Очень простая настройка
- Нет особых требований к системе
## Минусы
- Сканирует только один файл при его сохранении
- Не нашел информации по добавлению своих правил 

# Bearer

https://github.com/Bearer/bearer
https://www.bearer.com/
Поддерживаемые языки:
* JavaScript/TypeScript
* Ruby
* PHP
* Java
* Go
* Python

## Установка:
```bash
sudo apt-get install apt-transport-https
echo "deb [trusted=yes] https://apt.fury.io/bearer/ /" | sudo tee -a /etc/apt/sources.list.d/fury.list
sudo apt-get update
sudo apt-get install bearer
```
Под остальные ОС есть инфа на гитхабе.

## Использование

Запускается простой командой 
```bash
bearer scan <path to dir>
```
Вот я и попався:
![image](https://github.com/user-attachments/assets/c2ff06b5-49c0-471c-b572-962b8a8943f9)

Список правил находится по [ссылке](https://docs.bearer.com/reference/rules/).

Также просто создавать свои правила в .yml формате:
```yaml
patterns:
  - pattern: |
      cookies[] = $<DATA_TYPE>
    filters:
      - variable: DATA_TYPE
        detection: datatype
  - pattern: |
      cookies.$<METHOD>[] = $<DATA_TYPE>
    filters:
      - variable: METHOD
        values:
          - permanent
          - signed
      - variable: DATA_TYPE
        detection: datatype
  - pattern: |
      cookies.permanent.signed[] = $<DATA_TYPE>
    filters:
      - variable: DATA_TYPE
        detection: datatype
  - pattern: |
      cookies.signed.permanent[] = $<DATA_TYPE>
    filters:
      - variable: DATA_TYPE
        detection: datatype
```

Запустить сканирование по собственному набору можно так:
```bash
bearer scan . --external-rule-dir /path/to/rules/
```
Или добавить в конфиг bearer. [Доки](https://docs.bearer.com/guides/custom-rule/).

## Плюсы
- Простая установка
- Простая настройка
- Простое использование
- Удобный формат для составления правил
## Минусы
- Не много ЯП
- Относительно мало предустановленных правил
- Нет UI

# Итого

Я бы остановился на Bearer для быстрого сканирования, с возможностью использовать SonarQube в качестве тяжелой артиллерии.

***
# Источники:
- https://www.geeksforgeeks.org/sonarqube/
- https://docs.sonarsource.com/sonarqube-server/latest/setup-and-upgrade/install-the-server/installing-sonarqube-from-docker/
- https://dev.to/tacianosilva/running-a-sonarqube-server-and-client-with-docker-7bk
- https://next.sonarqube.com/sonarqube/web_api