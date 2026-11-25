# amfrustlox UML diagrams

Mermaid sources for the Lox interpreter in `RustLox/Fase 2/Aplicacion/amfrustlox/` (repo `amfma/801V`, branch `main`). Paste each block into any Mermaid renderer (GitHub markdown, mermaid.live).

Simplifications: the resolver's private enums (`State`, `FunctionType`, `ClassType`), the `fxhash` module and free helper functions are omitted. `Rc<RefCell<...>>` is shown as plain types.

## Class diagram

```mermaid
classDiagram
direction TB

class runner {
  <<module>>
  +run_source(interpreter, source) Result
  +run_file(interpreter, path) i32
  +repl(input, output, interpreter)
  +run_captured(source) Captured
}
class RunError {
  <<enum>>
  Scan
  Parse
  Resolve
  Runtime
  +exit_code() i32
}

class Scanner {
  -source : Vec~char~
  -tokens : Vec~Token~
  -start : usize
  -current : usize
  -line : usize
  -errors : Vec~Diagnostic~
  +scan_tokens() Result
  -scan_token()
  -string()
  -number()
  -identifier()
}
class Token {
  +token_type : TokenType
  +lexeme : String
  +line : usize
  +column : usize
  +literal : Literal
  +idx : TokenIndex
}
class TokenType {
  <<enum>>
  LeftParen
  Identifier
  Number
  Class
  Fun
  EOF
  ...
}
class Literal {
  <<enum>>
  Str
  Num
  None
}
class TokenIndex {
  <<newtype>>
  +0 : usize
}

class Parser {
  -tokens : Vec~Token~
  -current : usize
  -errors : Vec~Error~
  -block_depth : usize
  +parse() Result
  +parse_expression() Result
  -declaration()
  -statement()
  -expression()
  -call()
  -primary()
}
class Stmt {
  <<enum>>
  Expression
  Print
  Var
  Block
  If
  While
  Function
  Return
  Class
}
class Expr {
  <<enum>>
  Binary
  Unary
  Grouping
  Numeric
  String
  Bool
  Nil
  Variable
  Assign
  Call
  Get
  Set
  This
  Super
}
class Operator {
  <<enum>>
  Add
  Subtract
  Multiply
  Divide
  Less
  Greater
  Equal
  Inequal
  Negation
  And
  Or
}

class Resolver {
  -scopes : Vec~HashMap~
  -current_function : FunctionType
  -current_class : ClassType
  +resolve(statements) Result
  -begin_scope()
  -end_scope()
  -declare(name)
  -define(name)
  -resolve_local(name)
}

class Interpreter {
  -environment : Environment
  -globals : Environment
  -stdout : Write
  -stderr : Write
  -locals : FxHashMap
  -call_depth : usize
  +interpret(statements) Result
  +resolve(token, depth)
  +execute_function_block(body, env)
  -execute_statement(stmt)
  -evaluate_expression(expr)
  -eval_call()
  -eval_get()
  -eval_set()
  -eval_super()
}
class Value {
  <<enum>>
  Nil
  Boolean
  String
  Number
  Callable
  Instance
  +is_truthy() bool
}

class Environment {
  -values : Storage
  -enclosing : Environment
  +define(key, value)
  +get(key) Option
  +get_at(distance, key) Option
  +assign(key, value) Result
  +assign_at(key, distance, value)
}
class Storage {
  <<enum>>
  Small
  Large
}

class Callable {
  <<trait>>
  +ctype() CallableType
  +arity() usize
  +call(interpreter, args) Result
  +name() String
  +as_class() Option
}
class Function {
  +name : Token
  +params : Vec~Token~
  +body : Vec~Stmt~
  +closure : Environment
}
class Native {
  -func : BoxedFunction
  -name : String
  -arity : usize
}
class Class {
  -name : String
  -methods : FxHashMap
  -superclass : Class
  +find_method(name) Option
}
class Method {
  -closure : Environment
  -function : Function
  -is_init : bool
  +bind(function, instance, is_init)
}
class Instance {
  -class : Class
  -fields : FxHashMap
  +get(instance, name) Option
  +set(name, value) Value
}

class Error {
  <<enum>>
  Syntax
  Resolve
  Runtime
  RuntimeError
  Return
  UndefinedVariable
}
class Diagnostic {
  +line : usize
  +column : Option
  +location : String
  +message : String
  +snippet(source) Option
}

runner ..> Scanner : 1 scan
runner ..> Parser : 2 parse
runner ..> Resolver : 3 resolve
runner ..> Interpreter : 4 interpret
runner ..> RunError : returns

Scanner ..> Token : creates
Scanner ..> Diagnostic : collects
Token *-- TokenType
Token *-- Literal
Token *-- TokenIndex

Parser o-- Token : consumes
Parser ..> Stmt : produces
Stmt o-- Expr
Stmt o-- Token
Expr o-- Operator
Expr o-- Token
Expr o-- Expr : children
Parser ..> Error : collects

Resolver ..> Stmt : walks
Resolver --> Interpreter : resolve(token, depth)

Interpreter *-- Environment : environment, globals
Interpreter ..> Value : evaluates to
Interpreter ..> Stmt : executes
Interpreter ..> Native : registers clock
Environment o-- Environment : enclosing
Environment *-- Storage
Storage o-- Value

Value o-- Callable
Value o-- Instance

Callable <|.. Function
Callable <|.. Native
Callable <|.. Class
Callable <|.. Method

Function o-- Environment : closure
Function o-- Stmt : body
Function o-- Token
Method --> Function
Method o-- Environment : this binding
Class o-- Function : methods
Class o-- Class : superclass
Class ..> Instance : call creates
Instance --> Class
Instance o-- Value : fields

Error *-- Diagnostic
Error o-- Value : Return
```

## Sequence diagram: one run of a script file

```mermaid
sequenceDiagram
autonumber
participant M as main
participant R as runner
participant S as Scanner
participant P as Parser
participant V as Resolver
participant I as Interpreter
participant C as Callable
participant E as Environment

M->>R: with_big_stack(real_main)
Note over M,R: big-stack thread, Lox recursion uses Rust stack
M->>I: Interpreter new(stdout)
I->>E: define globals, clock native
M->>R: run_file(interpreter, path)
R->>R: read_to_string(path)
R->>R: run_source(interpreter, source)

R->>S: Scanner new(source).scan_tokens()
alt scan errors
  S-->>R: Err(Vec of Diagnostic)
  R->>I: report_error(each)
  R-->>M: Err(Scan), exit code
else tokens
  S-->>R: Ok(Vec of Token)
end

R->>P: Parser new(tokens).parse()
alt syntax errors
  P-->>R: Err(Vec of Error)
  R->>I: report_error(each)
  R-->>M: Err(Parse), exit code
else statements
  P-->>R: Ok(Vec of Stmt)
end

R->>V: Resolver new(interpreter).resolve(statements)
loop each variable use
  V->>I: resolve(token, depth)
  Note right of I: stored in locals by TokenIndex
end
alt resolve error
  V-->>R: Err(Error Resolve)
  R->>I: report_error(error)
  R-->>M: Err(Resolve), exit code
else resolved
  V-->>R: Ok(statements)
end

R->>I: interpret(statements)
loop each statement
  I->>I: execute_statement(stmt)
  I->>E: define / get_at / assign_at
end

opt call expression
  I->>I: eval_call(callee, args)
  I->>C: arity() check, call_depth + 1
  C->>E: new env enclosing closure, define params
  C->>I: execute_function_block(body, env)
  I-->>C: Ok, or Err(Return(value))
  C-->>I: Value
end

alt runtime error
  I-->>R: Err(Runtime Diagnostic)
  R->>I: report_error(message, snippet)
  R-->>M: Err(Runtime), exit code
else success
  I-->>R: Ok
  R-->>M: exit code 0
end
```
