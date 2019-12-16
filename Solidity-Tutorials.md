** Function Modifiers:

   ```solidity
    pragma solidity ^0.5.0;
    contract MyKontract {    
        bool isEven = false;    
        modifier validateEven(uint _number) {        
            if (_number % 2 != 0) {revert();}
            _;        
        }
    
        function getMeSquare(uint _number) public pure validateEven(_number) {
            _number = _number + 10;
        }
    }```

FallBack Function:
* In Solidity, a contract may have precisely one unnamed function, which cannot have arguments, nor return anything.
* Fallback functions are executed if a contract is called and no other function matches the specified function identifier, or if no data is supplied.
* These functions are also executed whenever a contract would receive plain Ether, without any data.

Fallback function executed whenever a contract would receive plain ether without any data

In order to receive the Ether, you have to mark fallback function as 'payable'

To make call to fallback function you need minimum amount 2300 of gas.
