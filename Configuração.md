# Configuração

## 1. Dependências
- gcc (4.9+)
- make (3.8)
- python (2.7.x)
- node.js (0.11.x+)
 - tsd
 - gulp

## 1. Docker

### 1.1 Instalação

#### 1.1.1 Linux
http://docs.docker.com/linux/step_one/

#### 1.1.2 Windows
http://docs.docker.com/windows/step_one/

#### 1.1.3 Mac OS X
http://docs.docker.com/mac/step_one/

### 1.2 Configuração

Faça o download do projeto na sua máquina usando o git

    $ git clone https://github.com/RioBus/proxy.git

ou fazendo o download da versão estável mais recente em ```https://github.com/RioBus/proxy/releases```.

Na raiz do projeto há um arquivo ```build-image```, responsável por configurar todo o ambiente docker dentro de uma imagem, que será iniciada em um container sempre que você precisar. Para criar a imagem, basta executar no terminal

    $ ./build-image

Após construir a imagem você já pode iniciar um container à partir de suas configurações.

    $ ./run-container

Dentro do container, execute o comando

    $ npm run configure


## 2. Configuração manual

Instale os pacotes ```gcc```, ```make```, ```python``` e ```node.js```.

Instale os pacotes globais do node necessários para execução do projeto.

    $ npm install -g gulp
    $ npm install -g tsd

Faça o download do projeto na sua máquina usando o git

    $ git clone https://github.com/RioBus/proxy.git

ou fazendo o download da versão estável mais recente em ```https://github.com/RioBus/proxy/releases```.

Dentro da raiz do projeto execute

    $ npm run configure