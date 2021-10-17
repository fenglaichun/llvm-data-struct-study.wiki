class SDNode {
    
}
## SDValue
```
class SDValue {
   SDNode *Node = nullptr; The node defining the value we are using
   unsigned ResNo = 0;     // Which return value of the node we are using. 
   xxx
}
```
SDValue describe the return value of a SDNode, because one SDNode may have more
than one return value, so using pair to represent.
such as:
```
t0: t1, t2 = OPCode(); than 
t1 is SDValue(t0, 0)
t2 is SDValue(t0, 1)
```
