# Sample BehaviorTree.CPP project

This project is compatible with version 4.X of [BehaviorTree.CPP](https://github.com/BehaviorTree/BehaviorTree.CPP).

The **CMakeLists.txt** and **package.xml** files are compatible with both ROS and ROS2.
## Log
### 
Action的继承的父类，
由
// 异步节点基类
```
class AsyncActionNode : public BT::StatefulActionNode {
public:
    AsyncActionNode(const std::string& name, const BT::NodeConfig& config)
        : BT::StatefulActionNode(name, config) {}
    
protected:
    std::future<bool> async_task;//是 C++ 标准库中管理异步结果的通用接口
};
class GripperOpen : public AsyncActionNode
```
更改为行为树自带类
```
class GripperOpen : public BT::StatefulActionNode
```
### 
connect: localhost:1667
## 不采用Reapeat逻辑流
循环开头的GripperOpen_onStart()的上一个tick()，只执行Battery OK，没有执行GripperOpen_onStart
one_tick:
Battery OK
GripperOpen_onStart()
one_tick:
Battery OK
GripperOpen_onRunning()
one_tick:
Battery OK
GripperOpen_onRunning()
one_tick:
Battery OK
GripperOpen_onRunning()
one_tick:
Battery OK
GripperOpen_SUCCESS
Approach_Object_onStart(): apple_object
one_tick:
Battery OK
ApproachObject_onRunning
one_tick:
Battery OK
ApproachObject_onRunning
one_tick:
Battery OK
ApproachObject_onRunning
one_tick:
Battery OK
ApproachObject_onRunning
GripperClose_onStart(): close_gripper
one_tick:
Battery OK
GripperClose_onRunning
one_tick:
Battery OK
GripperClose_onRunning
one_tick:
Battery OK
GripperClose_onRunning
one_tick:
Battery OK
one_tick:
Battery OK
GripperOpen_onStart()
one_tick:
Battery OK
GripperOpen_onRunning()
one_tick:
Battery OK
GripperOpen_onRunning()
one_tick:
Battery OK
GripperOpen_onRunning()
one_tick:
Battery OK
GripperOpen_SUCCESS
Approach_Object_onStart(): apple_object
one_tick:
Battery OK
ApproachObject_onRunning
one_tick:
Battery OK
ApproachObject_onRunning
one_tick:
Battery OK
ApproachObject_onRunning
one_tick:
Battery OK
ApproachObject_onRunning
GripperClose_onStart(): close_gripper
one_tick:
Battery OK
GripperClose_onRunning
one_tick:
Battery OK
GripperClose_onRunning
one_tick:
Battery OK
GripperClose_onRunning
one_tick:
Battery OK
one_tick:
Battery OK
GripperOpen_onStart()


## 采用Reapeat=-1的逻辑流(采用)
循环开头的GripperOpen_onStart()的上一个tick()，同时执行了Battery OK和GripperOpen_onStart，无缝衔接
one_tick:
Battery OK
GripperOpen_onStart()
one_tick:
Battery OK
GripperOpen_onRunning()
one_tick:
Battery OK
GripperOpen_onRunning()
one_tick:
Battery OK
GripperOpen_onRunning()
one_tick:
Battery OK
GripperOpen_SUCCESS
Approach_Object_onStart(): apple_object
one_tick:
Battery OK
ApproachObject_onRunning
one_tick:
Battery OK
ApproachObject_onRunning
one_tick:
Battery OK
ApproachObject_onRunning
one_tick:
Battery OK
ApproachObject_onRunning
GripperClose_onStart(): close_gripper
one_tick:
Battery OK
GripperClose_onRunning
one_tick:
Battery OK
GripperClose_onRunning
one_tick:
Battery OK
GripperClose_onRunning
one_tick:
Battery OK
GripperOpen_onStart()
one_tick:
Battery OK
GripperOpen_onRunning()
one_tick:
Battery OK
GripperOpen_onRunning()
one_tick:
Battery OK
GripperOpen_onRunning()
one_tick:
Battery OK
GripperOpen_SUCCESS
Approach_Object_onStart(): apple_object
one_tick:
Battery OK
ApproachObject_onRunning
one_tick:
Battery OK
ApproachObject_onRunning
one_tick:
Battery OK
ApproachObject_onRunning
one_tick:
Battery OK
ApproachObject_onRunning
GripperClose_onStart(): close_gripper
one_tick:
Battery OK
GripperClose_onRunning
one_tick:
Battery OK
GripperClose_onRunning
one_tick:
Battery OK
GripperClose_onRunning
one_tick:
Battery OK
GripperOpen_onStart()

