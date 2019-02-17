## Descripción
Configuración de una IDE compatible con Solidity y testnet para despliegue de contratos sobre la blockchain de Ethereum en una máquina con Linux.

## Instalación
**NodeJS** en la versión 8 o superior:
Se utiliza para trabajar con Solidity y poder montar el API básica para atacar un Smart Contract.

Para gestión de NodeJS y sus versiones usar `nvm`. Descargar el script de instalación:

 ``` [language]
wget https://raw.githubusercontent.com/creationix/nvm/v0.33.2/install.sh | bash
 ```
Comprobamos que este se ha instalado correctamente
 ``` [language]
nvm --version
 ```
Y a continuación se hace un export para agregar la ruta al `.bashrc`:
 ```
export NVM_DIR="${XDG_CONFIG_HOME/:-$HOME/.}nvm"
 ```
Cargamos `nvm`:
 ```
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # Esto carga nvm
 ```


Instalación de la última versión de nvm
 ```
nvm install node
 ```

Comprobamos la versión: 
 ```
nvm --version
 ```
Podemos listar las versiones disponibles para node e indicar una versión de instalación, para este caso usaremos la versión `v8.9.4`.
 ```
nvm ls-remote
nvm install v8.9.4
nvm use 8.9.4
node --version
 ```
## Ganache

Ganache es una blockchain de local de Truffle para el despliegue de contratos. No es estrictamente necesario tener la testnet de Ganache, pero va a permitir ver gráficamente qué está pasando dentro de la blockchain. El fuente de Ganache de Truffle se puede encontrar https://github.com/trufflesuite/ganache
 ```
npm install ganache-cli
npm install truffle -g
 ```

## Configuración para despliegue de proyectos

Truffle se integra con _node_modules_ para poder usar y distribuir contratos Ethereum a través de `npm`, poniendo el código a disposición de otros y el código de otros a su disposición.

Se debe tener un fichero `package.json` que será el que conecte truffle y ganache-cli
 ```
npm init
npm install --save truffle
npm install --save-dev ganache-cli
 ```
Esto nos crea un fichero `package.json` y lo modificamos para acceder a `truffle` y `ganache-cli`:
 ```
{
    "scripts": {
      "t": "truffle",
      "test": "truffle test",
      "testnet": "ganache-cli"
    }
}
 ```

## Ejecución

La `testnet` de ganache-cli al lanzarla se montará en el puerto por defecto sobre el `8545`. 
 ```
npm run testnet
 ```

Arrancar `Truffle`, que instalará toda la configuración base, 3 directorios: `contracts`, `migrations` y `test`, y un fichero, truffle-config.js, y a partir de aquí ya se puede empezar a crear contratos:
 ```	
npm run t init
 ```
Otra forma de partir de un proyecto es descargando una caja de `Truffle` si no queremos usar `npm`:
 ```
mkdir directorioproyecto
cd directorioproyecto
truffle unbox nombrecaja
 ```