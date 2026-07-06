### 实现一个众筹合约

* 管理员权限控制（提款操作）
* 部分退款功能 
* 使用事件记录关键操作
* 添加更多安全检查

```sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

enum State{
    Fundraising, // 募资中
    Succeeded, // 完成
    Failed, // 失败
    Withdrawn // 已提取
}
contract crowdfund{
    // 众筹概述
    string public description;
    // 众筹目标
    uint public immutable goalAmont;
    // 筹款人
    address public immutable owner;
    // 截至日期
    uint public immutable deadline;
    // 贡献最小金额
    uint constant MIN_CONTRIBUTION = 0.01 ether;
    // 当前状态
    State currentState;
    // 当前已贡献金额
    uint currentRaisedAmount = 0;
    // 贡献列表名单
    mapping(address => uint) contributions;
    address[] contributors;

    constructor(string memory _description, uint _goalAmount, uint _deadlineDay){
        require(_goalAmount > 0, unicode"设置众筹金额得大于 0 wei");
        require(_deadlineDay >= 1, unicode"至少一天后截至吧 ");
        // 设置项目说明
        description = _description;
        // 设置目标金额
        goalAmont = _goalAmount;
        // 设置众筹人：部署的时候是owner
        owner = msg.sender;
        // 设置截至日期
        deadline = block.timestamp + (_deadlineDay * 1 days);
        // 设置当前状态：开始募资
        currentState = State.Fundraising;
        // 日志
        emit StateChangeed(currentState);
    }

    // 贡献
    function contribute() public payable {
        // 刷新一下状态
        _checkState();
        // 检查状态：只有正在进行状态才允许
        require(currentState == State.Fundraising, unicode"已经结束"); 
        require(msg.value > MIN_CONTRIBUTION, unicode"贡献金额不符合要求");
        // 记录贡献
        currentRaisedAmount += msg.value;  // 累计总额
        contributions[msg.sender] += msg.value;  // 记录名单
        // 检查并设置状态
        if(currentRaisedAmount >= goalAmont){
            currentState = State.Succeeded;
            emit StateChangeed(currentState);
        }
        emit ContributionReceived(msg.sender, msg.value, currentRaisedAmount);
    }

    // 用户自行退款
    function refund() public payable isState(State.Failed) {
        // 刷新一下状态
        _checkState();
        // // 检查状态：只有失败才允许退款
        // require(currentState == State.Failed, unicode"失败后才支持退款"); // 交由修饰符了
        uint amount = contributions[msg.sender];
        require(amount > 0, unicode"您未贡献");  // 非法请求
        // CEI 模式
        contributions[msg.sender] = 0; // 清零贡献值，防止重入攻击
        // 开始转账
        (bool success,) = payable(msg.sender).call{value: amount}("");
        require(success, "failed to refund");
        // 日志
        emit RefundIssued(msg.sender, amount);
    }

    // 部分退款功能
    function refundPart(uint start, uint end) public isState(State.Failed) returns(uint){
    require(start < end, unicode"请给出正确的start和end");
    require(end <= contributors.length, unicode"end超出数组范围");
    uint successes = 0;
    for (uint i = start; i < end; i++) {
        address user = contributors[i];
        uint amount = contributions[user];
        if (amount > 0) {
            (bool success,) = payable(user).call{value: amount}("");
            require(success, "failed to refund");
            successes++;
        }
    }
    return successes;
}

    // 提款
    function withdrawn() public isOwner isState(State.Succeeded) {
        // // 刷新一下状态（没必要：最后一次状态是啥就是啥，募资达成了这里自然能进来）
        // _checkState();
        // // 检查状态：必须成功状态，才能提款（未成功 或 已提取 都进不来）
        // require(currentState == State.Succeeded, unicode"不是待提取的成功状态"); // 交给修饰符了
        // require(msg.sender != owner, "????");  // 谁调用都是转给owner
        
        // 设置状态，遵循 CEI 模式
        currentState = State.Withdrawn;
        uint amount = address(this).balance;
        (bool success,) = payable(owner).call{value: amount }("");
        require(success, "failed to withdrawn funds");
        emit FundsWithdrawn(msg.sender, amount);
    }

    // 查看balance余额
    function getBalance() public view returns (uint){
        return address(this).balance;
    }
    // 查看名单
    function getContributor() public view returns (uint){
        return contributions[msg.sender];
    }
    // 查看当前状态
    function getState() public view returns(State){
        return currentState;
    }

    // 检查是否到期并设置
    function _checkState() public {
        if(block.timestamp >= deadline){
            if(currentRaisedAmount < goalAmont){
                currentState = State.Failed;
            }else{
                currentState = State.Succeeded;
            }
            emit StateChangeed(currentState);
        }
    }
    // 限制状态修饰符
    modifier isState(State _state) {
        require(currentState == _state, unicode"错误状态Wrong state");
        _;
    }
    // 管理员权限控制
    modifier isOwner(){
        require(msg.sender == owner, unicode"不是管理员");
        _;
    }

    // 收到贡献
    event ContributionReceived(address indexed contributor, uint amount, uint currentTotal);
    // 状态改变
    event StateChangeed(State state);
    // 提款
    event FundsWithdrawn(address indexed recipient, uint amount);
    // 退款
    event RefundIssued(address indexed contributor, uint amount);
}
```

