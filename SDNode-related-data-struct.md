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
## SDUse
Represents a use of a SDNode. such
```
t3: Opcode(t1, t2), we say
t3 use t1 and t2, and use SDUse to represent it.
```
```
class SDUse {
  /// Val - The value being used. 
  SDValue Val;
  /// User - The user of this value.
  SDNode *User = nullptr;
  /// Prev, Next - Pointers to the uses list of the SDNode referred by
  /// this operand.
  SDUse **Prev = nullptr;
  SDUse *Next = nullptr;
}
```
Prev points to the address of the pointer of SDUse, such as it points to the address of UseList of one SDNode.
Next points to the other SDUse of the SDNode where Val is defined or null.
PS: Check if the Prev is useful.

## SDNode
```
class SDNode {
  /// The operation that this node performs. OpCode
  int16_t NodeType;
  /// Unique id per SDNode in the DAG.
  int NodeId = -1;

  /// The values that are used by this operation.
  SDUse *OperandList = nullptr;
  /// List of uses for this SDNode.
  SDUse *UseList = nullptr; 
    /// Create an SDNode.
  ///
  /// SDNodes are created without any operands, and never own the operand
  /// storage. To add operands, see SelectionDAG::createOperands.
  SDNode(unsigned Opc, unsigned Order, DebugLoc dl, SDVTList VTs)
      : NodeType(Opc), ValueList(VTs.VTs), NumValues(VTs.NumVTs),
        IROrder(Order), debugLoc(std::move(dl)) {
    memset(&RawSDNodeBits, 0, sizeof(RawSDNodeBits));
    assert(debugLoc.hasTrivialDestructor() && "Expected trivial destructor");
    assert(NumValues == VTs.NumVTs &&
           "NumValues wasn't wide enough for its operands!");
  }
}
```
UseList points to the header SDUse of the SDNode.  
VTS represent the return value type.  
