# Simple-Game---Guess-the-Number
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract GuessTheNumber {
    uint8 private secretNumber;
    address public winner;
    uint256 public prize;

    constructor() payable {
        secretNumber = uint8(uint256(keccak256(abi.encodePacked(block.timestamp))) % 10 + 1); // 1-10
        prize = msg.value;
    }

    function guess(uint8 _number) public payable {
        require(_number >= 1 && _number <= 10, "Guess between 1-10");
        require(winner == address(0), "Game over");
        if (_number == secretNumber) {
            winner = msg.sender;
            payable(msg.sender).transfer(address(this).balance);
        }
    }

    function getPrize() public view returns (uint256) {
        return address(this).balance;
    }
}
