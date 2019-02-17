## Introducción
Truffle utiliza una testnet que se apoya en `ganache-cli` y esta es configurable desde el fichero truffle-config.js, que será el que indique el host, puerto y la red donde se quiere que se despliegue. Como montar una blokchain local se puede encontrar [aquí](https://github.com/remediosgonzalez/wiki-deployment/wiki/Entorno-de-trabajo-de-una-blockchain-local).

## Desplegando un smart contract
Para esto se va a utilizar la librería de [Open Zeppelin](https://openzeppelin.org/) ya que dispone de muchas funcionalidades con código probado.
 ```
npm install zeppelin-solidity
 ```
Configuramos el fichero de truffle con nuestras redes:
 ```
module.exports = {
  // See <http://truffleframework.com/docs/advanced/configuration>
  // to customize your Truffle configuration!
 
  networks: {
    truffle: {
      host: 'localhost',
      port: 9545,
      network_id: '*' // Match any network id
    },
    ganache: {
      host: 'localhost',
      port: 7545,
      network_id: 5777
    },
    development: {
      host: 'localhost',
      port: 8545,
      network_id: '*' // Match any network id
    },
  }
};
 ```