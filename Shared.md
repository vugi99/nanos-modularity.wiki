## Variables

### Modularity.Enums
### Modularity.Envs
* Contains the environnements, with key : package_name and value : _ENV
### Modularity.PackagesSubscribeFuncs
* Modularity.PackagesSubscribeFuncs[classname][p_name][event_name][ent][func] : bool
### Modularity.PackagesSubscribeRemoteFuncs
* Modularity.PackagesSubscribeRemoteFuncs[classname][p_name][event_name][ent][func] : bool
### Modularity.OverwrittenDefaultFunctions
* Contains the default functions before overwriting, key : new_func, value : old_func

## Functions

### Modularity.AwareOfAllEvents(package_name)
#### returns bool

### Modularity.GetFunction_ENV_upvalue(func)
* Used to get the environnement and package_name the function is in
#### returns env, package_name

### Modularity.GetFunctionPackageName_info(func)
* Used to get the package_name the function is in
#### Returns package_name

### Modularity.RefreshRegistryEnvs()
* You should use this before setting an _ENV value or getting an _ENV value (_ENV references are changing ?)

### Modularity.PreHook(func, called_func [, alter_args])
* Called right before the func gets called, args that should be passed into func will be passed into called_func
* func : the function you want to hook
* called_func : the function you want to be called before func
* alter_args (optional) : if true, the return values of called_func will become the passed arguments in func
#### Returns true on success

### Modularity.EndHook(func, called_func)
* Called right before the func returns, you cannot alter the return value, args that were passed into func will be passed into called_func
* func : the function you want to hook
* called_func : the function you want to be called after func
#### Returns true on success

Warning : when reloading your package (without reloading modularity, eg : Modularity.AccessAllEvents()) the hooks you added are not destroyed so the call may get duplicated.
### Modularity.PreHookName(func_name, called_func [, package_name, alter_args])
* func_name : the function name you want to hook (can be a local function)
* called_func : the function you want to be called before func
* package_name (optional) : the package name the function is into
* alter_args (optional) : if true, the return values of called_func will become the passed arguments in func
#### Returns true on success

### Modularity.EndHookName(func_name, called_func [, package_name])
* Called right before the func returns, you cannot alter the return value, args that were passed into func will be passed into called_func
* func_name : the function name you want to hook (can be a local function)
* called_func : the function you want to be called after func
* package_name (optional) : the package name the function is into
#### Returns true on success

### Modularity.GetENVValue(package_name, variable_name)
* call Modularity.RefreshRegistryEnvs() before Getting some values

### Modularity.SetENVValue(package_name, variable_name, value)
* call Modularity.RefreshRegistryEnvs() before Setting some values
#### Returns true on success

### Modularity.GetOverwrittenDefaultFunction(func)
* func : the called_func that you passed to overwrite a function (using Modularity Overwrite methods)


Warning : Using this function is not recommended as if the function is stored somewhere else, the function won't be overwritten correctly :
### Modularity.OverwritePackageFunction(package_name, func_name, called_func)
* package_name : the package name where the function is
* func_name : the func name
* called_func : the function that will be called instead
#### Returns the old function

The old function still has to be passed into Unsubscribe and will disconnect the overwritten function too, the KnowEvents tables are not updated when using this function :
### Modularity.OverwriteEventFunction(event_func, called_func)
* event_func : event function callback
* called_func : the function that will be called instead
#### Returns the old function

### Modularity.OverwriteEntityClassFunction(classname, func_name, called_func)
* classname : the internal classname (most likely the one showed on the docs)
* func_name : the function name you want to overwrite
* called_func : the function that will be called instead
#### Returns the old function

```
local def_ov_func
    def_ov_func = Modularity.OverwritePackageFunction("modularity-tester", "testwrap", function(a, a2, a3)
        print("Default", Modularity.GetOverwrittenDefaultFunction(debug.getinfo(1).func)) -- same thing as def_ov_func
        def_ov_func(a, a2, a3)
    end)
```

### Modularity.GetALLEventsFunctions(package_name)
#### Returns a table containing informations about all functions linked to events in the registry, not really useful as you cannot identify each function easily

### Modularity.CallEvent(classname, event_name [, p_name, ent, args...])
* classname : the internal classname (most likely the one showed on the docs) or Events, can be Prop...
* event_name
* p_name : package_name
* ent : entity you want to call the event on ("INDEPENDENT_SUBS" for events not linked to an entity)

### Modularity.CallRemoteEventLocally(classname, event_name, p_name, ent, args...)

### Modularity.RemoveEventsOfPackage(p_name)
* In case you are unloading or reloading some packages

### Modularity.GetKnownEventsFunctions(classname, p_name, event_name [, ent])
* classname : the internal classname (most likely the one showed on the docs)
* p_name : package name
* event_name : event name
* ent : entity linked to the subs ("INDEPENDENT_SUBS" for events not linked to an entity)
#### Returns a pretty weird table, see the PackagesSubscribeFuncs structure or Dump the returned table to see it

### Modularity.GetKnownRemoteEventsFunctions(classname, p_name, event_name, ent)
#### Returns a pretty weird table, see the PackagesSubscribeFuncs structure or Dump the returned table to see it

If you want more data about events, go look into the variables containing all of the data.