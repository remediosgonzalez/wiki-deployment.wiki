## Entorno de desarrollo

* Node.js v6 LTS: https://nodejs.org/es/. 
  * sudo apt-get install curl
  * curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash
  * sudo apt-get install nodejs
* Truffle: Contrato inteligente
  * sudo npm install -g truffle@5.0.2
* Ganache: Blockchain local
  * https://truffleframework.com/ganache
  * sudo npm install -g ganache-cli
* Chrome
* Metamask
* Sublime Text

## Configuración del proyecto

* Crear directorio del proyecto, y dentro de este:
  * truffle init
* Creación de archivo de instalación de dependencias
  * package.json
  * truffle-config.js
* Instalar dependencias (node_modules)
 * npm install

## Estructura del proyecto
* contracts: Directorio de contratos.
* migrations: Directorio de migraciones.
* node_modules: Dependencias.
* _Package.json_: Configuración del proyecto.
* Test: Ficheros de test para realizar pruebas al contrato
* _truffle-config.js_: Archivo de configuración principal de nuestro proyecto Truffle, donde se configura la configuración de la red.

## Despliegue del contrato en blockchain local (ganache)
* Cración de un contrato
* Colocarlo en carpeta contracts
* Compilar
  * truffle compile
* Acceso desde consola Truffle
  * Conectar a la red de Ganache: 
    * truffle-config.js: Añadir ip + puerto
  * Crear script migración: 2_deploy_contracts.js
  * ganache-cli –p 7545
  * truffle migrate --network ganache
  * truffle console --network ganache

