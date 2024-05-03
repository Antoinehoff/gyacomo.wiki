Here is a collection of frequently asked questions (FAQ).

#### My simulation stopped with "nan/inf"

This usually happens when an overflow is detected in an array. You can check the \`cstep\` value, which indicates the number of iterations performed. 

* If \`cstep\`\>1

  it is surely a matter of hitting the CFL condition (recall, the code does not have an adaptive time integration scheme). 
* if \`cstep\`=1

  something went wrong in the initialization part (please get in touch with me).