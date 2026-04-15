# Modulo.sol
Modulo.sol
pragma solidity ^0.8.20;
contract Modulo {
    function mod(uint a, uint b) public pure returns(uint) {
        return a % b;
    }
}
