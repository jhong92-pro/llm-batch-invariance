## Greedy decoding (temperature=0) is not always batch-invariant
  
## Key idea
The phenomenon is not random.  
Token flips occur only when:  
- A decoding step is already a knife-edge (top-1 and top-2 logits are nearly identical)
- Batch composition changes alter the floating-point reduction path
- The resulting logit drift crosses the argmax decision boundary

This repository **intentionally finds such knife-edge steps**, then demonstrates that **batch mixing** alone can flip the output.

