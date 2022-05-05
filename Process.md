Ubuntu 22.04 deployed from scratch is used here

## Create Ethereum account in testnet

To create account for Ethereum network means just generating keypair

I have created 2 accounts with [MetaMask](https://metamask.io/download/)

![image](https://user-images.githubusercontent.com/1072103/166893700-cf822f96-05f1-4bcb-b4d0-48f738babefa.png)

- _Test Account 1_ in _Rinkeby_ network: [0x06d28375d32e36cd0ac0f738f32cfff598945cfd](https://rinkeby.etherscan.io/address/0x06d28375d32e36cd0ac0f738f32cfff598945cfd)
- _Test Account 2_ in _Rinkeby_ network: [0x91913a63eb6eaab8be71fef771dce58a9d705b09](https://rinkeby.etherscan.io/address/0x91913a63eb6eaab8be71fef771dce58a9d705b09)

Testnets examples:
- Rinkeby
- Ropsten

To obtain ETH in testnets, you have to find a faucet service
- I have got 0.1 ETH almost immediately in Rinkeby network from [rinkebyfaucet.com](https://rinkebyfaucet.com)

## Compile and Deploy with Remix

1. Write a contract: 

```
// SPDX-License-Identifier: MIT
pragma solidity =0.8.13;

contract HelloWorld {
    string message;

    function setMessage(string memory newMessage) public {
        message = newMessage;
    }

    function getMessage() public view returns (string memory currentMessage) {
        return (message);
    }
}
```

2. Compile the code

![image](https://user-images.githubusercontent.com/1072103/166901930-b595fcd9-5c26-4b7f-863b-c35e0d08311a.png)

3. Test in local Ethereum VM

- Select `JavaScript VM`
- Select any account with > 0 ETH
- Click `Deploy`
- Open deployed HelloWorld contract
- enter any string to newMessage field and click `setMessage`
- click `getMessage` and get back your string

![image](https://user-images.githubusercontent.com/1072103/166902228-982d9c1a-65d7-48fa-8167-614360ce209e.png)

3. Deploy and test in testnet

- Select Injected Web3 and connect account from testnet with > 0 ETH with MetaMask
- Click Deploy 
- It will deploy the contract to Ethereum network, ex. [HelloWorld contract transaction](https://rinkeby.etherscan.io/tx/0xd441c2c4709e45767bd3b4854c1106c757019c153ff40d1c5ac16c33a0f01268)
- Test the contract the same way as with Local JavaScript VM

![image](https://user-images.githubusercontent.com/1072103/166903844-15acffd6-58f2-45f8-83cc-de1c1dae254f.png)

- In transaction history of your account you will see [the call of setMessage method](https://rinkeby.etherscan.io/tx/0xfed7a442aeb4f472d4abdc2ab37eb2ca9b4e96631e0105fd52fdd14aa52c8131)


