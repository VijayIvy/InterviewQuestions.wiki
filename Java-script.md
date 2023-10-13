Let, const and var

KEYWORD | SCOPE                 | REDECLARATION & REASSIGNMENT | HOISTING
--      | --                    | --                           | --
var     | Global, Local         | yes & yes                    | yes, with default value
let     | Global, Local, Block  | no & yes                     | yes, without default value
const  | Global, Local, Block   | no & no                      | yes, without default value
