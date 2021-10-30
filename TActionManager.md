### Table of contents

- [About](#about)
- [TActionState](#tactionstate)
  - [ACTION_RUN](#action_run)
  - [ACTION_FREEZE](#action_freeze)
  - [ACTION_UNFREEZE](#action_unfreeze)
  - [ACTION_DELETE](#action_delete)
  - [ACTION_ANY](#action_any)
- [TRunStrategy](#trunstrategy)
  - [TStrategy](#tstrategy-1)
    - [After](#after)
  - [TNormal](#tnormal)
  - [TOnce](#tonce)
  - [TTimes](#ttimes-1)
    - [Create](#create-1)
  - [Create custom strategy](#create-custom-strategy)
- [TFreezeStrategy](#tfreezestrategy)
  - [TStrategy](#tstategy-2)
    - [Freeze](#freeze-1)
    - [UnFreeze](#unfreeze-1)
    - [FreezeReset](#freezereset-1)
    - [IsFreeze](#isfreeze-1)
  - [TNone](#tnone)
  - [TNormal](#tnormal)
  - [TTimes](#ttimes-2)
- [TActionID](#tactionid)
- [TAction](#taction)
  - [Create](#create-2)
  - [Run](#run-1)
  - [Freeze](#freeze-2)
  - [UnFreeze](#unfreeze-2)
  - [FreezeReset](#freezereset-2)
  - [IsFreeze](#isfreeze-2)
  - [RunAction](#runaction)
  - [ID](#id)
- [TActionManager](#tactionmanager)
  - [TActionCallback](#tactioncallback)
  - [Register](#register)
  - [Run](#run-2)
  - [Freeze](#freeze-3)
  - [UnFreeze](#unfreeze-3)
  - [FreezeReset](#freezereset-3)
  - [IsFreeze](#isfreeze-3)
  - [Subscribe](#subscribe)

### About

[TActionManager](https://github.com/isemenkov/advpascalutils/blob/master/source/advutils.action.pas) is advanced version of [TEventManager](https://github.com/isemenkov/advpascalutils/wiki/TEventManager) mechanism for subscribe and fire events. 

```pascal
uses
  advutils.action;
  
type
  TActionManager = class
```



### TActionState

Values enumerates possible [TAction](#taction) states and action subscribe filters.

```pascal
uses
  advutils.action;
  
type
  TActionState = (
```

#### ACTION_RUN

Subscribe filter for action run.

```pascal
    ACTION_RUN,
```

#### ACTION_FREEZE

Subscribe filter for freeze action.

```pascal
    ACTION_FREEZE,
```

#### ACTION_UNFREEZE

Subscribe filter for unfreeze action.

```pascal
    ACTION_UNFREEZE,
```

#### ACTION_DELETE

Subscribe filter for delete action.

```pascal
    ACTION_DELETE,
```

#### ACTION_ANY

Subscribe filter for all action state changes.

```pascal
    ACTION_ANY
```

```pascal
  );
```

### TRunStrategy

The namespace collected action run strategies.

#### TStrategy

Base class for all action run strategies.

```pascal
uses
  advutils.action;
  
type
  TRunStrategy = class
    type
      TStrategy = class
  
  end;
```

##### After

Method calls after action run and will return current action state.

```pascal
function After : TActionState; virtual;
```

#### TNormal

Run strategy for normally runs action.

```pascal
uses
  advutils.action;
  
type
  TRunStrategy = class
  type
    TNormal = class(TStrategy)
    
  end;
```

#### TOnce

Run strategy which describe to run action only once.

```pascal
uses
  advutils.action;
  
type
  TRunStrategy = class
  type
    TOnce = class
    
  end;
```

#### TTimes

Run strategy which describe to run action concrete times number and would delete it.

```pascal
uses
  advutils.action;
  
type
  TRunAction = class
  type
    TTimes = class
    
  end;
```

##### Create

Times number to runs can setup by constructor.

```pascal
constructor Create(ATimes : Cardinal);
```

#### Create custom strategy

All run strategies must extended from [TStrategy](#tstrategy-1).

```pascal
uses
  advutils.action;
  
type
  TCustomRunStrategy = class(TRunStrategy.TStrategy)
  public
    function After : TActionState; override;
    begin
      { ... do something ... }
      Result := ACTION_RUN;
    end;
  end;
```



### TFreezeStrategy

The namespace collected action freeze strategies.

#### TStrategy

Base class for all action freeze strategies.

```pascal
uses
  advutils.action;

type
  TFreezeStrategy = class
  type
    TStrategy = class
    
  end;
```

##### Freeze

Method to freeze action.

```pascal
procedure Freeze;
```

##### UnFreeze

Method to unfreeze action.

```pascal
procedure UnFreeze;
```

##### FreezeReset

Method to warranty unfreeze action.

```pascal
procedure FreezeReset;
```

##### IsFreeze

Return true if action is freeze.

```pascal
function IsFreeze : Boolean;
```

#### TNone

Freeze strategy which describe that this action cannot be freezed.

```pascal
uses
  advutils.action;
  
type
  TFreezeStrategy = class
  type
    TNone = class
    
  end;
```

#### TNormal

Freeze strategy which describe that this action freezes normally. Multiple times freeze do not have any effects.

```pascal
uses
  advutils.action;
  
type
  TFreezeStrategy = class
  type
    TNormal = class
    
  end;
```

#### TTimes

Freeze strategy which describe that this action can be freeze. Multiple times freeze increases counter and will need the same times number to call unfreeze method.

```pascal
uses
  advutils.action;
  
type
  TFreezeStrategy = class
  type
    TTimes = class
    
  end;
```



### TActionID

Every action has unique identifier using which can subscribe or fire it.

```pascal
type
  TActionID = type Cardinal;
```



### TAction

Action presents by class that encapsulates [run](#trunstrategy) and [freeze](#tfreezestrategy) strategies and can do job. [TAction](https://github.com/isemenkov/advpascalutils/blob/master/source/advutils.action.pas) is a base abstract class for all custom actions.

#### Create

Create new action possible by its constructor.

```pascal
constructor Create (ActionID : TActionID; ARunStrategy : TRunStrategy.TStrategy; 
  AFreezeStrategy : TFreezeStrategy.TStrategy);
```

#### Run

Do run action.

```pascal
function Run (AData : TAnyValue) : TActionState;
```

Action returns its new state.

#### Freeze

Freeze action if possible.

```pascal
procedure Freeze;
```

#### UnFreeze

Unfreeze action.

```pascal
procedure UnFreeze;
```

#### FreezeReset

Warranty unfreeze action.

```pascal
procedure FreezeReset;
```

#### IsFreeze

Return action freeze state.

```pascal
function IsFreeze : Boolean;
```

#### RunAction

Abstract procedure in which action does job. Needs override in child classes.

```pascal
protected
  procedure RunAction (AData : TAnyValue); virtual; abstract;
```

#### ID

Return action id value.

```pascal
property ID : TActionID;
```



### TActionManager

Class register actions and provide methods to operated them by action id. Action manager also have mechanism to subscribe to different actions and can runs callback only when changes concrete state.

```pascal
uses
  advutils.action;
  
type
  TActionManager = class
```

#### TActionCallback

Type for action subscribe procedures.

```pascal
uses
  advutils.action;
  
type
  TActionManager = class
  type
    TActionCallback = procedure (AData : TAnyValue; AdditionalData : TAnyValue) of object;
```

AData is a value which send to callback from action run method. AdditionalData saved on subscribe method and send it on action run to callback procedure.

#### Register

All actions before runs must be register.

```pascal
procedure Register (Action : TAction);
```

###### Example

```pascal
uses
  advutils.action, utils.any;

type
  TCustomAction = class(TAction)
  protected
    procedure RunAction (AData : TAnyValue); override;
    begin
      { ... do something ... }
    end;
  end;

var
  manager : TActionManager;
  action : TCustomAction;
  
begin
  manager := TActionManager.Create;
  action := TCustomAction.Create(0, TRunStrategy.TNormal.Create,
  	TFreezeStrategy.TNormal.Create);
  manager.Register(action);
  
  FreeAndNil(manager);
end;
```

#### Run

Run action can by call run method. Function return True if action was runs.

```pascal
function Run (ActionID : TActionID; AData : TAnyValue = nil) : Boolean;
```

AData is a [TAny](https://github.com/isemenkov/pascalutils/wiki/TAny) value which sent to action run method.

###### Example

```pascal
uses
  advutils.action, utils.any;
  
type
  TCustomAction = class(TAction)
  protected
    procedure RunAction (AData : TAnyValue); override;
    begin
      { ... do something ... }
    end;
  end;
  
var
  manager : TActionManager;
  action : TCustomAction;
  
begin
  manager := TActionManager.Create;
  action := TCustomAction.Create(0, TRunStrategy.TNormal.Create,
    TFreezeStrategy.TNormal.Create);
  manager.Register(action);
  
  manager.Run(0, TIntegerValue.Create(-1));
  
  FreeAndNil(manager);
end;
```

Run method has overloaded form which can register action before runs.

```pascal
function Run (Action : TAction; AData : TAnyValue = nil) : Boolean;
```

AData is a [TAny](https://github.com/isemenkov/pascalutils/wiki/TAny) value which sent to action run method.

###### Example

```pascal
uses
  advutils.action, utils.any;
  
type
  TCustomAction = class(TAction)
  protected
    procedure RunAction (AData : TAnyValue); override;
    begin
      { ... do something ... }
    end;
  end;
  
var
  manager : TActionManager;
  action : TCustomAction;
  
begin
  manager := TActionManager.Create;
  action := TCustomAction.Create(0, TRunStrategy.TNormal.Create,
    TFreezeStrategy.TNormal.Create);
  
  manager.Run(action, TIntegerValue.Create(-1));
  
  FreeAndNil(manager);
end;
```

#### Freeze

Method freeze action by action id.

```pascal
procedure Freeze (ActionID : TActionID);
```

###### Example

```pascal
uses
  advutils.action, utils.any;
  
type
  TCustomAction = class(TAction)
  protected
    procedure RunAction (AData : TAnyValue); override;
    begin
      { ... do something ... }
    end;
  end;
  
var
  manager : TActionManager;
  action : TCustomAction;
  
begin
  manager := TActionManager.Create;
  action := TCustomAction.Create(0, TRunStrategy.TNormal.Create,
    TFreezeStrategy.TNormal.Create);
  manager.Register(action);
  
  manager.Freeze(0);
  
  FreeAndNil(manager);
end;
```

#### UnFreeze

Method unfreeze action by action id.

```pascal
procedure UnFreeze (ActionID : TActionID);
```

###### Example

```pascal
uses
  advutils.action, utils.any;
  
type
  TCustomAction = class(TAction)
  protected
    procedure RunAction (AData : TAnyValue); override;
    begin
      { ... do something ... }
    end;
  end;
  
var
  manager : TActionManager;
  action : TCustomAction;
  
begin
  manager := TActionManager.Create;
  action := TCustomAction.Create(0, TRunStrategy.TNormal.Create,
    TFreezeStrategy.TNormal.Create);
  manager.Register(action);
  
  manager.Freeze(0);
  
  manager.UnFreeze(0);
  
  FreeAndNil(manager);
end;
```

#### FreezeReset

Method varranty unfreeze action by action id.

```pascal
procedure FreezeReset (ActionID : TActionID);
```

###### Example

```pascal
uses
  advutils.action, utils.any;
  
type
  TCustomAction = class(TAction)
  protected
    procedure RunAction (AData : TAnyValue); override;
    begin
      { ... do something ... }
    end;
  end;
  
var
  manager : TActionManager;
  action : TCustomAction;
  
begin
  manager := TActionManager.Create;
  action := TCustomAction.Create(0, TRunStrategy.TNormal.Create,
    TFreezeStrategy.TNormal.Create);
  manager.Register(action);
  
  manager.Freeze(0);
  
  manager.FreezeReset(0);
  
  FreeAndNil(manager);
end;
```

#### Subscribe

Subscribe for action can by subscribe procedure.

```pascal
procedure Subscribe (ActionID : TActionID; AState : TActionState; 
  ACallback : TActionCallback; AdditionalData : TAnyValue = nil);
```

AState is action [state](#tactionstate) to which needs run callback. Use ACTION_ANY to subscribe to all action state changes.

AdditionalValue is [TAny](https://github.com/isemenkov/pascalutils/wiki/TAny) value which sent into subscribe callback function on run.

Multiple callbacks can be subscribed to each action.

###### Example

```pascal
uses
  advutils.action, utils.any;
  
type
  TCustomAction = class(TAction)
  protected
    procedure RunAction (AData : TAnyValue); override;
    begin
      { ... do something ... }
    end;
  end;
  
procedure Callback (AData : TAnyValue; AdditionalData : TAnyValue);
begin
  writeln('It''s work!');
end;
  
var
  manager : TActionManager;
  action : TCustomAction;
  
begin
  manager := TActionManager.Create;
  action := TCustomAction.Create(0, TRunStrategy.TNormal.Create,
    TFreezeStrategy.TNormal.Create);
  manager.Register(action);
  
  manager.Subscribe(0, ACTION_RUN, {$IFDEF FPC}@{$ENDIF}Callback, TIntegerValue.Create(-1));
  
  FreeAndNil(manager);
end;
```