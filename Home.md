This smart contract it will allow to wrap an 1155 smart contract (a conditional token) into an ERC-20 token. To make this possible the contract will create a relationship between the conditional contract and an ERC-20 bytecode generated on `getWrapped1155DeployBytecode`.

## Opcodes

Here are the following opcodes used for that method:

- 0x73: Pushes 20 bytes to memory, in this case the address of the factory.

- 0x3d55:
3d -> return datasize allows us to push a 0 onto stack with minimal gas costs.
55-> stores the data in stack storage 1 (factory address) at slot specified in stack storage 0 (0).

- 0x600255:
0x6002 -> push the next 1 byte of the instruction data onto stack (02)
0x55-> Stores the data in stack storage 1 (tokenId) at slot specified in stack storage 0 (02).
