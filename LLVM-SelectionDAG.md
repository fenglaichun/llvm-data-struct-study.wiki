SelectionDAG:
llvm\lib\CodeGen\SelectionDAG\SelectionDAGISel.cpp  
1. Initial selection DAG
2.  DAG combiner in pre-legalize mode
3. legalize_types
4. Vector Legalization
5. DAG Combining after legalize vectors
6. DAG Legalization
7. DAG Combining 2
8. Instruction Selection
9. Instruction Scheduling
10. Instruction Creation
11. Instruction Scheduling Cleanup

## DAG Combine
### example
(sub c1, c2) -> c3
c1 c2 are constant number,so we combine it into constant value directly.
### implementation

llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp  
```
void DAGCombiner::Run(CombineLevel AtLevel) {
  // traverse all the dag node(What's the order? )
  while (SDNode *N = getNextWorklistEntry()) {
    // If N has no uses, it is dead.  Make sure to revisit all N's operands once
    // N is deleted from the DAG, since they too may now be dead or may have a
    // reduced number of uses, allowing other xforms.
    if (recursivelyDeleteUnusedNodes(N))
      continue;
    // If this combine is running after legalizing the DAG, re-legalize any
    // nodes pulled off the worklist.
     if (LegalDAG) {
      SmallSetVector<SDNode *, 16> UpdatedNodes;
     // check if N is valid.
      bool NIsValid = DAG.LegalizeOp(N, UpdatedNodes);
     // add new legal nodes into worklist.
      for (SDNode *LN : UpdatedNodes)
        AddToWorklistWithUsers(LN);

      if (!NIsValid)
        continue;
      ...
     ** SDValue RV = combine(N);** 
      ...
      // Push the new node and any users onto the worklist
    AddToWorklist(RV.getNode());
    AddUsersToWorklist(RV.getNode());

    // Finally, if the node is now dead, remove it from the graph.  The node
    // may not be dead if the replacement process recursively simplified to
    // something else needing this node. This will also take care of adding any
    // operands which have lost a user to the worklist.
    recursivelyDeleteUnusedNodes(N);
     
    }
  }
  //  
}
```
=> llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp   
```
SDValue DAGCombiner::combine(SDNode *N) {
    if (!DisableGenericCombines)
      RV = visit(N);
    // If nothing happened still, try promoting the operation.
  if (!RV.getNode()) {
    switch (N->getOpcode()) {
    default: break;
    case ISD::ADD:
    case ISD::SUB:
    case ISD::MUL:
    case ISD::AND:
    case ISD::OR:
    case ISD::XOR:
      RV = PromoteIntBinOp(SDValue(N, 0));
      break;
   ...
 }
}
```
=> llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp  
```
SDValue DAGCombiner::visit(SDNode *N) {
  switch (N->getOpcode()) {
  default: break;
  case ISD::TokenFactor:        return visitTokenFactor(N);
  case ISD::MERGE_VALUES:       return visitMERGE_VALUES(N);
  case ISD::ADD:                return visitADD(N);
  case ISD::SUB:                return visitSUB(N);
  ...
}
```
## Legalize types
This transforms the SelectionDAG into a SelectionDAG that only uses types
natively supported by the target. Returns "true" if it made any changes.
Legal: the type is legal
Promote: promote the type into a larger type
Expand: Try to expand this to other ops, otherwise use a libcall.
Custom: Use the LowerOperation hook to implement custom lowering
LibCall: Don't try to expand this to other ops, always use a libcall.
### Example:
```
// Promote all UINT_TO_FP to larger SINT_TO_FP's, as X86 doesn't have this
    // operation.
    setOperationAction(ISD::UINT_TO_FP,        MVT::i8, Promote);
```
it doesn't give a definite dest type, and the compiler will try to find a larger one to promote.

### Implementation
llvm\lib\CodeGen\SelectionDAG\LegalizeTypes.cpp  
bool DAGTypeLegalizer::run() {
traverse the DAF by topological sorting
   legalize the result type and the input operands(The user can set the operation for each type, like Promote, Expand, Legal)
}
legalize type here only leaglize the MVT(Machine value type), the legalized type is saved in   
llvm\include\llvm\CodeGen\TargetLowering.h  
```
 class ValueTypeActionImpl {
    /// ValueTypeActions - For each value type, keep a LegalizeTypeAction enum
    /// that indicates how instruction selection should deal with the type.
    LegalizeTypeAction ValueTypeActions[MVT::LAST_VALUETYPE];

  public:
    ValueTypeActionImpl() {
      std::fill(std::begin(ValueTypeActions), std::end(ValueTypeActions),
                TypeLegal);
    }
```
and the type is initialized as legal type.  
llvm\lib\Target\RISCV\RISCVISelLowering.cpp  
```
RISCVTargetLowering::RISCVTargetLowering(const TargetMachine &TM,
                                         const RISCVSubtarget &STI)
    : TargetLowering(TM), Subtarget(STI) {
  ... 
  // Compute derived properties from the register classes.
  // set the value type actions by register class.
  computeRegisterProperties(STI.getRegisterInfo());
  ...
}
```
## Leaglize DAG

## How to emit the codes

## The algorithm to construct the match table.
1. generate the pattern to match by the input td file.  
2. sort the pattern  
3. generate the math table  

### Generate the pattern to match
llvm/utils/TableGen/CodeGenDAGPatterns.cpp
```
CodeGenDAGPatterns::CodeGenDAGPatterns(RecordKeeper &R,
                                       PatternRewriterFn PatternRewriter)
    : Records(R), Target(R), LegalVTS(Target.getLegalValueTypes()),
      PatternRewriter(PatternRewriter) {

  Intrinsics = CodeGenIntrinsicTable(Records);
  ParseNodeInfo();
  ParseNodeTransforms();
  ParseComplexPatterns();
  ParsePatternFragments();
  ParseDefaultOperands();
  ParseInstructions();
  ParsePatternFragments(/*OutFrags*/true);
  ParsePatterns();
```

### Sort the pattern
llvm/utils/TableGen/DAGISelEmitter.cpp  
```
  // We want to process the matches in order of minimal cost.  Sort the patterns
  // so the least cost one is at the start.
  std::stable_sort(Patterns.begin(), Patterns.end(),
                   PatternSortingPredicate(CGP));
  and the real compare function defined in PatternSortingPredicate
  vector or float is the node's type and node's type is the type of output value(always?)
  1. Non Vector Type with Vector Type => Non Vector type is better
  2. Non Float Type with Float Type => Non Float Type is better
  3. the complexity of the pattern, larger complexity is better
  4. the cost of the result insruction, the low cost is better
  bool operator()(const PatternToMatch *LHS, const PatternToMatch *RHS) {
    const TreePatternNode *LT = LHS->getSrcPattern();
    const TreePatternNode *RT = RHS->getSrcPattern();

    MVT LHSVT = LT->getNumTypes() != 0 ? LT->getSimpleType(0) : MVT::Other;
    MVT RHSVT = RT->getNumTypes() != 0 ? RT->getSimpleType(0) : MVT::Other;
    if (LHSVT.isVector() != RHSVT.isVector())
      return RHSVT.isVector();

    if (LHSVT.isFloatingPoint() != RHSVT.isFloatingPoint())
      return RHSVT.isFloatingPoint();

    // Otherwise, if the patterns might both match, sort based on complexity,
    // which means that we prefer to match patterns that cover more nodes in the
    // input over nodes that cover fewer.
    int LHSSize = LHS->getPatternComplexity(CGP);
    int RHSSize = RHS->getPatternComplexity(CGP);
    if (LHSSize > RHSSize) return true;   // LHS -> bigger -> less cost
    if (LHSSize < RHSSize) return false;

    // If the patterns have equal complexity, compare generated instruction cost
    unsigned LHSCost = getResultPatternCost(LHS->getDstPattern(), CGP);
    unsigned RHSCost = getResultPatternCost(RHS->getDstPattern(), CGP);
    if (LHSCost < RHSCost) return true;
    if (LHSCost > RHSCost) return false;

    unsigned LHSPatSize = getResultPatternSize(LHS->getDstPattern(), CGP);
    unsigned RHSPatSize = getResultPatternSize(RHS->getDstPattern(), CGP);
    if (LHSPatSize < RHSPatSize) return true;
    if (LHSPatSize > RHSPatSize) return false;

    // Sort based on the UID of the pattern, to reflect source order.
    // Note that this is not guaranteed to be unique, since a single source
    // pattern may have been resolved into multiple match patterns due to
    // alternative fragments.  To ensure deterministic output, always use
    // std::stable_sort with this predicate.
    return LHS->ID < RHS->ID;
  }

```
### Generate the math table 
#### basic type
the explaination of the enum value:  
llvm\utils\TableGen\DAGISelMatcher.h  
```
enum KindTy {
    // Matcher state manipulation.
    Scope,                // Push a checking scope.
    RecordNode,           // Record the current node.
    RecordChild,          // Record a child of the current node.
    RecordMemRef,         // Record the memref in the current node.
    CaptureGlueInput,     // If the current node has an input glue, save it.
    MoveChild,            // Move current node to specified child.
    MoveParent,           // Move current node to parent.

    // Predicate checking.
    CheckSame,            // Fail if not same as prev match.
    CheckChildSame,       // Fail if child not same as prev match.
    CheckPatternPredicate,
    CheckPredicate,       // Fail if node predicate fails.
    CheckOpcode,          // Fail if not opcode.
    SwitchOpcode,         // Dispatch based on opcode.
    CheckType,            // Fail if not correct type.
    SwitchType,           // Dispatch based on type.
    CheckChildType,       // Fail if child has wrong type.
    CheckInteger,         // Fail if wrong val.
    CheckChildInteger,    // Fail if child is wrong val.
    CheckCondCode,        // Fail if not condcode.
    CheckChild2CondCode,  // Fail if child is wrong condcode.
    CheckValueType,
    CheckComplexPat,
    CheckAndImm,
    CheckOrImm,
    CheckImmAllOnesV,
    CheckImmAllZerosV,
    CheckFoldableChainNode,

    // Node creation/emisssion.
    EmitInteger,          // Create a TargetConstant
    EmitStringInteger,    // Create a TargetConstant from a string.
    EmitRegister,         // Create a register.
    EmitConvertToTarget,  // Convert a imm/fpimm to target imm/fpimm
    EmitMergeInputChains, // Merge together a chains for an input.
    EmitCopyToReg,        // Emit a copytoreg into a physreg.
    EmitNode,             // Create a DAG node
    EmitNodeXForm,        // Run a SDNodeXForm
    CompleteMatch,        // Finish a match and update the results.
    MorphNodeTo           // Build a node, finish a match and update results.
  };
```

### use the match table
build/lib/Target/RISCV/RISCVGenDAGISel.inc  
```
void DAGISEL_CLASS_COLONCOLON SelectCode(SDNode *N) {
  xxx;
  static const unsigned char MatcherTable[] = {
    /*     0*/ OPC_SwitchOpcode /*96 cases */, 64|128,61|128,1/*24256*/, TARGET_VAL(ISD::OR),// ->24262
   xxx;

}
```
Comments provide the hint for the operation, and MatcherTable save the data in char and support variable length data by multiple char. and the number in the first place of each line is the start offset in the table.  

Greedy select the instruction from the root node of DAG tree.


## Example
### define one intrinsic mapped into different instructions
In IntrinsicsRISCV.td, define one intrinsic IR  
```
def int_riscv_self_add : Intrinsic<[llvm_i32_ty], [llvm_i32_ty, llvm_i32_ty], [IntrNoMem]>;
```
In RISCVInstrInfo.td:  
```
def SelfAddPat0 : Pat<(int_riscv_self_add GPR:$rs1, GPR:$rs2), (ADD GPR:$rs1, GPR:$rs2)>;
def SelfAddPat1 : Pat<(int_riscv_self_add GPR:$rs1, simm12:$rs2), (ADDI GPR:$rs1, simm12:$rs2)>;
```
it generates the patterns as belows:
```
PATTERN: (intrinsic_wo_chain:{ *:[i32] } 6499:{ *:[iPTR] }, GPR:{ *:[i32] }:$rs1, (imm:{ *:[i32] })<<P:Predicate_simm12>>:$rs2)
RESULT:  (ADDI:{ *:[i32] } GPR:{ *:[i32] }:$rs1, (imm:{ *:[i32] })<<P:Predicate_simm12>>:$rs2)
Pat Complexity:12 Result Pat Cost1

PATTERN: (intrinsic_wo_chain:{ *:[i32] } 6499:{ *:[iPTR] }, GPR:{ *:[i32] }:$rs1, GPR:{ *:[i32] }:$rs2)
RESULT:  (ADD:{ *:[i32] } GPR:{ *:[i32] }:$rs1, GPR:{ *:[i32] }:$rs2)
Pat Complexity:8 Result Pat Cost1
```

inner sdnode for intrinsic, the tablegen will generate the inner intrinsic rather than the user defined one:
```
// Nodes for intrinsics, you should use the intrinsic itself and let tblgen use
// these internally.  Don't reference these directly.


def intrinsic_void : SDNode<"ISD::INTRINSIC_VOID",
                            SDTypeProfile<0, -1, [SDTCisPtrTy<0>]>,
                            [SDNPHasChain]>;
def intrinsic_w_chain : SDNode<"ISD::INTRINSIC_W_CHAIN",
                               SDTypeProfile<1, -1, [SDTCisPtrTy<1>]>,
                               [SDNPHasChain]>;
def intrinsic_wo_chain : SDNode<"ISD::INTRINSIC_WO_CHAIN",
                                SDTypeProfile<1, -1, [SDTCisPtrTy<1>]>, []>;
```
comment in include/llvm/CodeGen/ISDOpcodes.h:
```  
/// RESULT = INTRINSIC_WO_CHAIN(INTRINSICID, arg1, arg2, ...)
  /// This node represents a target intrinsic function with no side effects.
  /// The first operand is the ID number of the intrinsic from the
  /// llvm::Intrinsic namespace.  The operands to the intrinsic follow.  The
  /// node returns the result of the intrinsic.
  INTRINSIC_WO_CHAIN,

  /// RESULT,OUTCHAIN = INTRINSIC_W_CHAIN(INCHAIN, INTRINSICID, arg1, ...)
  /// This node represents a target intrinsic function with side effects that
  /// returns a result.  The first operand is a chain pointer.  The second is
  /// the ID number of the intrinsic from the llvm::Intrinsic namespace.  The
  /// operands to the intrinsic follow.  The node has two results, the result
  /// of the intrinsic and an output chain.
  INTRINSIC_W_CHAIN,

  /// OUTCHAIN = INTRINSIC_VOID(INCHAIN, INTRINSICID, arg1, arg2, ...)
  /// This node represents a target intrinsic function with side effects that
  /// does not return a result.  The first operand is a chain pointer.  The
  /// second is the ID number of the intrinsic from the llvm::Intrinsic
  /// namespace.  The operands to the intrinsic follow.
  INTRINSIC_VOID
```

# reference:
https://www.cnblogs.com/Five100Miles/p/12903057.html
