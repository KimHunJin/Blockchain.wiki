## needs file in Windows
> python, npm, node-v8, c++

## make dApp
```
npm install truffle-hdwallet-provider, web3
```

### CL.exe not found error
1. install visual studio community
2. c++ install

### project make
```
vi deploy.js
```
```
const HDWalletProvider = require('truffle-hdwallet-provider')
const Web3 = require('web3')
const {interface, bytecode} = require('./complie')

const provider = new HDWalletProvider(
    'bind scene visa pretty royal wrist cruise digital labor have ecology aunt',
    'https://rinkeby.infura.io/K3xRqjvp7zmbtoswfDjf'
)
const web3 = new Web3(provider)

const deploy = async () => {

    const accounts = await web3.eth.getAccounts()
    //const address = accounts[0]
    console.log(accounts)

    // web3.eth.getBalance(address).then(console.log)
    // console.log('Attemping to deploy from account', accounts[0])
    //
    // const result = await new web3.eth.Contract(JSON.parse(interface))
    //     .deploy({data: bytecode, arguments: ['Today is sunday']})
    //     .send({gas: '500000', from: accounts[0]})
    // console.log('Contract delployed to ', result.options.address)

}

deploy()
```